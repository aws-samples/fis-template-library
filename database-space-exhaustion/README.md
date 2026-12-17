# AWS Fault Injection Service Experiment: Database Space Exhaustion

This is an experiment template for use with AWS Fault Injection Service (FIS) and fis-template-library-tooling. This experiment template requires deployment into your AWS account and requires resources in your AWS account to inject faults into.

THIS TEMPLATE WILL INJECT REAL FAULTS! THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## What this experiment does in your account

It launches one EC2 load generator in a subnet and a security group **you create**, fills a configurable amount of storage in the database you name, holds that storage for a configurable time, then drops the tables it created and terminates the instance.

It never creates, changes or deletes a security group. It writes only to tables it creates, named `fis_sp_<execution-id-suffix>_<n>`, and drops only those.

> **Storage autoscaling will consume more than you asked for.** If RDS storage autoscaling is enabled on the target, filling storage triggers an expansion that is typically **larger than `TargetSpaceGB`**, is **not reversible** (RDS cannot shrink allocated storage), and keeps costing money after the run. Read "Storage you may not get back" below before choosing `TargetSpaceGB`.

## Hypothesis

When {service1} database storage consumption grows towards the provisioned limit, users of {workload} should be able to complete the {service1} user journey within the SLA of 2 seconds, and other critical user journeys relating to {workload}; {service2} and {service3} should continue unaffected. A leading alarm on free storage should be raised and the DevOps team notified within {y} minutes, with enough headroom remaining to act before writes are refused.

When {service1} database storage is effectively exhausted, the {workload} write paths should fail fast with a clear error rather than hanging or corrupting data, and read paths should continue to serve traffic. Once the consumed space is released, the database should accept writes again within {z} minutes without manual intervention.

### What does this enable me to verify?

* Observability of database storage is in place - did you detect space running out *before* it ran out?
* Alarms on `FreeStorageSpace`, `FreeLocalStorage` or `VolumeBytesUsed` fire with enough lead time to act
* Storage autoscaling behaves as you expect, and you know what the expansion costs
* Your application degrades gracefully when writes are refused, rather than losing or corrupting data
* Your runbook for reclaiming space works, and recovery is as fast as you assume

## Description

The experiment:

1. **Checks the target** - resolves `DatabaseEndpoint` to exactly one RDS instance or cluster writer endpoint, confirms the engine matches `DatabaseEngine`, confirms the port, and requires the tag `FIS-Ready=True` on the resource or its cluster. Nothing is created until this passes
2. **Launches** one EC2 load generator into your subnet and your load generator security group
3. **Installs** the database client for the engine
4. **Fills** storage: `WorkerThreads` workers each create one table and write incompressible payloads until their share of `TargetSpaceGB` is written or `FillTimeout` expires, then measure the space actually consumed from the engine's own catalogue
5. **Holds** the consumed space for `ExperimentDuration` by leaving the tables in place
6. **Drops** this run's tables and **terminates** the instance - on the normal path, on failure, and on a stop

Supported engines: RDS and Aurora PostgreSQL, RDS and Aurora MySQL, RDS SQL Server, RDS Oracle. See "Tested with" for what was validated.

### Storage you may not get back

Dropping the tables does not reliably return storage to the platform. Behaviour differs by engine:

- **RDS PostgreSQL** - each table has its own files, deleted on `DROP TABLE`, so `FreeStorageSpace` recovers, usually within minutes
- **RDS Oracle** - **`FreeStorageSpace` does not recover.** `DROP TABLE ... PURGE` frees the segments inside the tablespace, so Oracle reuses that space, but the datafile keeps its high-water mark and never shrinks on its own. Returning it to the filesystem needs an explicit datafile shrink, which this template deliberately does not attempt
- **RDS MySQL** - depends on `innodb_file_per_table`. With it ON the tablespace file is deleted and space returns; with it OFF the shared tablespace keeps the high-water mark, like Oracle
- **RDS SQL Server** - the data file keeps its allocated size after the drop, and the transaction log keeps whatever it grew to until a log backup truncates it
- **Aurora** - the cluster volume grows automatically and shrinks on its own afterwards, but not immediately. `VolumeBytesUsed` publishes infrequently, so a flat metric shortly after a run proves nothing either way

On top of this, transaction log and archived redo space is reclaimed on the engine's own backup schedule, not when the tables are dropped, so free space can keep *falling* for a few minutes after the run reports success. **Any autoscaling expansion is never reversed.**

The practical consequence: **budget `TargetSpaceGB` as space you may not get back**, especially on Oracle and MySQL without file-per-table. Repeated runs against the same instance ratchet consumption upward even though every run cleans up after itself.

## Prerequisites

Before running this experiment, ensure that:

1. **VPC Configuration**:
   - You have a VPC with at least one subnet that can reach your database
   - You know the subnet ID, the VPC it is in, and the security group ID attached to your database
   - The subnet's route table and any VPC endpoints/NAT provide the load generator with outbound HTTPS (443) connectivity to:
     - Amazon SSM and SSM Messages endpoints (required for the SSM Agent and Run Command)
     - AWS Secrets Manager (to retrieve the database password)
     - Amazon Linux package repositories (`dnf`) and PyPI (for `pip3` installs)
     - `packages.microsoft.com` (SQL Server engine only - mssql-tools repo)
     - `download.oracle.com` (Oracle engine only - Instant Client RPMs)
   - **VPC interface endpoints alone are not sufficient** - the client installs need an internet route via IGW or NAT

2. **Load generator security group**: create it once, in the subnet's VPC, and use it for every run. If your database's security group is managed by CloudFormation, the CDK or Terraform, add the group and the rule there instead, so a later deploy doesn't remove the rule or report it as drift.
   1. Create the group with the tag that the automation role's IAM policy requires. The command prints the new group's ID:
      ```
      aws ec2 create-security-group \
        --group-name FIS-DatabaseSpace-LoadGenerator \
        --description "Load generator for the FIS database space exhaustion experiment" \
        --vpc-id <VPC ID> \
        --tag-specifications 'ResourceType=security-group,Tags=[{Key=FIS-Experiment,Value=DatabaseSpaceExhaustion}]'
      ```
   2. Allow it into your database's security group on the database port:
      ```
      aws ec2 authorize-security-group-ingress \
        --group-id <database security group ID> \
        --ip-permissions 'IpProtocol=tcp,FromPort=<port>,ToPort=<port>,UserIdGroupPairs=[{GroupId=<load generator security group ID>}]'
      ```
   3. Replace the group's allow-all outbound rule with two rules, the database port to your database's security group and HTTPS (443). Without this step, the load generator can send traffic anywhere:
      ```
      aws ec2 revoke-security-group-egress \
        --group-id <load generator security group ID> \
        --ip-permissions 'IpProtocol=-1,IpRanges=[{CidrIp=0.0.0.0/0}]'
      aws ec2 authorize-security-group-egress \
        --group-id <load generator security group ID> \
        --ip-permissions 'IpProtocol=tcp,FromPort=<port>,ToPort=<port>,UserIdGroupPairs=[{GroupId=<database security group ID>}]'
      aws ec2 authorize-security-group-egress \
        --group-id <load generator security group ID> \
        --ip-permissions 'IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0}]'
      ```
   4. Check the outbound rules: `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<load generator security group ID> --query "SecurityGroupRules[?IsEgress].[SecurityGroupRuleId,IpProtocol,FromPort,CidrIpv4,CidrIpv6,ReferencedGroupInfo.GroupId]"`. It should list only the two rules you added. If it also lists a rule to `::/0`, remove it with `aws ec2 revoke-security-group-egress --group-id <load generator security group ID> --security-group-rule-ids <rule ID>`

   Outside a run the group has no members, so the rule on your database's security group lets nothing in. Use the group only for this experiment: anything else in it can reach the database too.

3. **Database Configuration**:
   - A supported database is running, tagged **`FIS-Ready=True`** on the DB instance or its cluster. `CheckTargets` fails the run without it
   - You know the database endpoint and username, and the password is in a Secrets Manager secret (a JSON secret with a `password` key, or a plain-text secret)
   - The database user can CREATE and DROP tables, and has a tablespace or schema quota of at least `TargetSpaceGB`. Oracle raises ORA-01536 if the user's quota is lower; grant with `ALTER USER <user> QUOTA <n>G ON <tablespace>`
   - `DatabaseEndpoint` must be an RDS instance endpoint or a cluster **writer** endpoint. Reader and custom endpoints are rejected, and an RDS Proxy is not supported

4. **Storage headroom**:
   - You have checked free storage on the target and `TargetSpaceGB` fits with room to spare. **This template does not check free storage for you** - an earlier version did, and it was removed to keep the runbook under Systems Manager's 64 KB limit
   - You have checked whether storage autoscaling is enabled (`MaxAllocatedStorage` on the DB instance) and accepted the irreversible expansion it causes. `aws rds describe-db-instances --db-instance-identifier <id> --query 'DBInstances[0].{Allocated:AllocatedStorage,MaxAutoscale:MaxAllocatedStorage}'` - a `MaxAutoscale` of `null` means autoscaling is off
   - You have budgeted for transaction log growth **on top of** `TargetSpaceGB`

5. **Load generator**:
   - The default AMI is the latest Amazon Linux 2023 image, which includes the SSM Agent, cloud-init, `python3`, `bash` 5, `dnf`, `curl`, `awk`, coreutils `stat` and `timeout`, `flock`, `busctl`, and systemd `shutdown`, all of which the scripts use. Another `LatestAmiId` must provide the same
   - The instance keeps its per-run files in `/var/lib/fis-database-space-exhaustion/<execution-id>`, readable only by root

### Create Required Experiment Resources

1. **Experiment template**: import `database-space-exhaustion-experiment-template.json` via cli or aws cdk. For step by step instructions, [click here](https://github.com/aws-samples/fis-template-library-tooling).

2. **IAM Roles**:
   - FIS execution role (`DatabaseSpaceExhaustion-FIS-Role`) - `database-space-exhaustion-fis-role-iam-policy.json`
   - SSM automation role (`DatabaseSpaceExhaustion-SSM-Automation-Role`) - `database-space-exhaustion-ssm-automation-role-iam-policy.json`. It has **no permission to create, change or delete security groups**
   - EC2 instance role (`SSM-Managed-Instance-Profile-Role`, via instance profile `SSM-Managed-Instance-Profile`) with `AmazonSSMManagedInstanceCore` **and** `database-space-exhaustion-ec2-instance-role-iam-policy.json`
     - **Important**: the load generator reads the password with `boto3.get_secret_value()` inside the `AWS-RunShellScript` command, which runs under this EC2 instance role - not the SSM automation role. Secrets Manager (and KMS, if the secret uses a customer-managed key) permissions belong here, scoped to your secret ARN

3. **SSM Document**: deploy `database-space-exhaustion-automation.yaml` as `DatabaseSpaceExhaustion-Automation`

## How It Works

| Step | Timeout | What it does |
|---|---|---|
| `CheckTargets` | 120 s | Resolves the endpoint against RDS, checks engine, port and `FIS-Ready`, and validates the durations. Nothing is created before this passes |
| `LaunchLoadGenerator` | 300 s | Launches one instance with `ClientToken` set to the execution ID, so cleanup can find it without relying on tags. User data schedules a poweroff 200 minutes after boot as a backstop |
| `WaitForSSMAgent` | 300 s | Waits for the agent to report online |
| `InstallDatabaseClient` | 120 s | Installs the engine's client |
| `FillAndHoldSpace` | 120 s delivery | Starts the load detached under a per-run lock, then fills and holds. Fails the run if less than `MinSpaceAchievedPercentage` of the target was measured as consumed, or if a worker hangs |
| `CleanupTables` | 60 s | Drops this run's tables, with quoted identifiers, and names any it could not drop |
| `CleanupInfrastructure` | 180 s | Terminates this run's instances, sweeping until they are gone, and **fails the run** if it cannot finish |
| `StopLoadAndDropTablesOnCancel` | 30 s | On a stop: ends the load and drops its tables |
| `CleanupInfrastructureOnCancel` | 60 s | On a stop: terminates the instance under a shorter deadline |

### What else is affected

The fill writes real data, so it also drives write IOPS, WAL/redo and replica lag for its duration. Consumed space is held by leaving tables in place, which costs nothing further until the drop.

## Parameters

### Database Configuration
- **DatabaseEngine**: `postgres`, `mysql`, `sqlserver`, or `oracle`
- **DatabaseEndpoint**: RDS instance endpoint or cluster writer endpoint
- **DatabasePort**: Database port (5432 / 3306 / 1433 / 1521)
- **DatabaseName**: Database name, or service name for Oracle. **Target a dedicated test database**, not `master` or the `mysql` schema
- **DatabaseUser**: Database username
- **DatabasePasswordSecretArn**: ARN of the Secrets Manager secret holding the password

### Space Settings
- **TargetSpaceGB**: How much storage to consume, in GiB, spread evenly across `WorkerThreads` (default 10). **This is the size of the fault** - start small
- **WorkerThreads**: Concurrent workers, each filling its own table (default 5)
- **RowSizeMB**: Payload size per row, in MiB (default 1)
- **FillTimeout**: Maximum time for the fill phase, ISO 8601 (default PT30M). Counted with `ExperimentDuration` against a combined limit of 6600 s
- **ExperimentDuration**: How long to hold the consumed space after the target is reached, ISO 8601 (default PT15M)
- **MinSpaceAchievedPercentage**: Minimum percentage of `TargetSpaceGB` that must be measured as consumed for the run to count as a successful fault injection (default 90). MySQL reports an estimate rather than an exact size, so allow more headroom there

### Infrastructure
- **SubnetId**: Subnet for the load generator
- **LoadGeneratorSecurityGroupId**: The security group you created in Prerequisites, tagged `FIS-Experiment=DatabaseSpaceExhaustion`
- **InstanceType**: EC2 instance type (default t3.medium). Fill speed is usually bound by instance network throughput

## Executing the Experiment
- Once the template is deployed, **update it** in the console or via the API with parameters for your target
- To update via the console:
  1. Open the FIS Console
  2. Select the experiment template "Database-space-exhaustion"
  3. Select **Actions / Update Experiment Template**
  4. Select the **FillAndHoldSpace** Action
  5. Update the **Document parameters** for your target
  6. **Note** there is no target defined in the template, since targeting is through the Document parameters, so **do not amend the target section**
  7. Select **Save**, then **Update experiment template**, then **Start experiment**

## Stop Conditions

The experiment does not have any specific stop conditions defined. It will continue to run until manually stopped or until the automation execution ends: after the fill, the hold and the cleanup, or when a step fails.

Stop conditions are based on an AWS CloudWatch alarm based on an operational or
business metric requiring an immediate end of the fault injection. This
template makes no assumptions about your application and the relevant metrics
and does not include stop conditions by default.

A stop cancels the automation. Systems Manager then runs the cancel workflow for at most two minutes, so the runbook has a separate, shorter cleanup for it. Which cleanup runs depends on when the stop comes:

- **Before the load starts**: `CleanupInfrastructureOnCancel` terminates the instance if one was launched. No tables exist yet
- **During the fill, the hold, or `CleanupTables`**: `StopLoadAndDropTablesOnCancel` ends this run's load and drops its tables, then `CleanupInfrastructureOnCancel` runs
- **During `CleanupInfrastructure`**: `CleanupInfrastructureOnCancel` runs again; it is safe to run twice

A stop just before the load command starts cannot start a load at all: the stop step takes the run's lock and writes a `.stopped` marker, and the load refuses to start if the marker is set.

**After every stop, check three things**, because FIS shows the experiment Stopped whether or not the cleanup finished. Wait until `aws ssm get-automation-execution --automation-execution-id <execution ID> --query "AutomationExecution.AutomationExecutionStatus"` shows anything other than `InProgress` or `Cancelling`, then:

- **The step results**: `aws ssm describe-automation-step-executions --automation-execution-id <execution ID> --query "StepExecutions[].[StepName,StepStatus,FailureMessage]"`
- **The load generator**: `aws ec2 describe-instances --filters Name=tag:FIS-Experiment,Values=DatabaseSpaceExhaustion Name=instance-state-name,Values=pending,running,stopping,stopped --query "Reservations[].Instances[].[InstanceId,State.Name,LaunchTime]"`. If it lists an instance while no experiment from this template is running, terminate it with `aws ec2 terminate-instances --instance-ids <instance ID>`
- **The tables**, if the stop came during the load - list this run's tables as Manual restore describes

A stopped experiment can't be resumed; start a new one ([stop an experiment](https://docs.aws.amazon.com/fis/latest/userguide/stop-experiment.html)).

**A stop does not undo the storage effects.** Dropping the tables releases the space to the engine, but see "Storage you may not get back": on RDS Oracle, and MySQL without file-per-table, `FreeStorageSpace` does not recover, and any autoscaling expansion is permanent.

### Known limitations

- **Two RDS/Aurora variants were not run.** All four engine code paths (`postgres`, `mysql`, `sqlserver`, `oracle`) were live-tested, but on one variant each - see "Tested with". Aurora MySQL and RDS PostgreSQL were not run; they share the `mysql` and `postgres` code paths with the variants that were
- **No free-storage preflight.** An earlier version read `FreeStorageSpace` and refused to run if `TargetSpaceGB` would not fit. It was removed to keep the runbook under Systems Manager's 64 KB limit. **Check free storage yourself** (Prerequisites 4)
- **A stop at the wrong moment can skip the cleanup.** If a stop arrives in the fraction of a second as a command step finishes, Systems Manager can end the automation without running either stop step. The instance then shuts itself down on its own schedule - the 200-minute timer set in user data, or the shorter poweroff the command steps re-arm. The load generator check above finds it sooner. The experiment doesn't change security groups, so nothing else is left
- **A killed load can leave a locked table.** If a statement holds a lock on one of the run's tables past the drop deadline, the step names that table to drop by hand
- **MySQL size is an estimate.** `information_schema` reports an InnoDB approximation, so `MinSpaceAchievedPercentage` of 90 can fail a run that actually worked. Lower it for MySQL

### Manual restore

If a run ends Failed or Stopped and names something left behind, remove it as follows. First find the execution ID:

```
aws ssm describe-automation-executions \
  --filters Key=StartTimeAfter,Values=<experiment start time, for example 2024-01-01T00:00:00Z> \
  --query "AutomationExecutionMetadataList[?contains(DocumentName, 'DatabaseSpaceExhaustion-Automation')].[AutomationExecutionId,AutomationExecutionStatus,ExecutionStartTime]"
```

The run's tables are named `fis_sp_<last 8 alphanumeric characters of the execution ID, lowercased>_<n>`. List and drop them:

- **PostgreSQL**: `SELECT tablename FROM pg_tables WHERE schemaname = current_schema() AND tablename LIKE 'fis_sp\_<suffix>\_%';` then `DROP TABLE "<name>";`
- **MySQL**: `SELECT table_name FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name LIKE 'fis\_sp\_<suffix>\_%';` then `DROP TABLE \`<name>\`;`
- **SQL Server**: `SELECT name FROM sys.tables WHERE name LIKE 'fis\_sp\_<suffix>\_%' ESCAPE '\';` then `DROP TABLE [<name>];`
- **Oracle**: `SELECT table_name FROM user_tables WHERE table_name LIKE 'FIS\_SP\_<SUFFIX>\_%' ESCAPE '\';` then `DROP TABLE "<name>" PURGE;`

Terminate any load generator the checks above found: `aws ec2 terminate-instances --instance-ids <instance ID>`.

## Tested with

Live runs in one AWS account against doc version 3. Every run used 2 workers and `RowSizeMB` 1, and every one reported `FaultInjected: true` with 0 worker errors, 0 hung workers, and all of its tables dropped:

| Engine | Instance class | Target | Written | Measured | Achieved | Tables dropped |
|---|---|---|---|---|---|---|
| Aurora PostgreSQL 17.7 | db.t3.medium | 2 GiB | 2.000 GiB | 2.082 GiB | 104.1% | 2 of 2 |
| RDS Oracle 19c | db.t3 class | 2 GiB | 2.000 GiB | 2.376 GiB | 118.8% | 2 of 2 |
| RDS MySQL 8 | db.t4g.micro | 1 GiB | 1.000 GiB | 0.958 GiB | **95.8%** | 2 of 2 |
| RDS SQL Server Express | db.t3.small | 1 GiB | 1.000 GiB | 1.028 GiB | 102.8% | 2 of 2 |

The measured figure differs from bytes written in both directions, and the reason is per-engine:

- **Oracle reads high (118.8%)** because a BLOB's segment and LOB index are counted alongside the table segment
- **SQL Server reads high (102.8%)** because `reserved_page_count` includes allocated-but-unused pages
- **MySQL reads low (95.8%)** because `information_schema` reports an InnoDB estimate rather than an exact size. It is the only engine that undershoots, and at the default `MinSpaceAchievedPercentage` of 90 it passed with little margin - **lower that value for MySQL** if a run fails at 0 errors

**A stop during the fill** was tested on Aurora PostgreSQL: `FillAndHoldSpace` ended `Cancelled`, `StopLoadAndDropTablesOnCancel` killed the load process and dropped both tables leaving none, `CleanupInfrastructureOnCancel` succeeded, and the automation reached `Cancelled` about 90 seconds after the stop - inside Systems Manager's two-minute cancel window. No load generator was left behind.

**A deliberate misconfiguration** was also checked: pointing `DatabaseName` at a system database (`mysql`, and `master` on SQL Server) made every worker fail on permissions. The run reported `FaultInjected: false`, failed, created no tables, and still terminated its instance - the verification gate behaved as intended rather than reporting a false success.

**What was not tested**: Aurora MySQL and RDS PostgreSQL (same code paths as the RDS MySQL and Aurora PostgreSQL runs above); durations near the 6600-second combined limit; worker counts above 2; and stops at stages other than during the fill.

## Next Steps

1. **Start small**: 1-2 GiB and a short hold, to validate the whole path including cleanup before consuming a meaningful fraction of your storage
2. **Monitor**: `FreeStorageSpace` (RDS), `FreeLocalStorage` and `VolumeBytesUsed` (Aurora), `WriteIOPS`, `WriteThroughput`, `WriteLatency`
3. **Set a leading alarm** on free storage with enough headroom to act, and use this experiment to confirm it fires early enough
4. **Add stop conditions** tied to a business metric
5. **Watch the cost tail**: check `AllocatedStorage` (RDS) or `VolumeBytesUsed` (Aurora) after the run; autoscaling expansion is permanent
6. **Rehearse recovery**: use the hold to practise your "database is out of space" runbook while the condition is real but controlled

## Import Experiment
You can import the json experiment template into your AWS account via cli or aws cdk. For step by step instructions on how, [click here](https://github.com/aws-samples/fis-template-library-tooling).
