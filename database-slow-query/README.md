# AWS Fault Injection Service Experiment: Database Slow Query

This is an experiment template for use with AWS Fault Injection Service (FIS) and fis-template-library-tooling. This experiment template requires deployment into your AWS account and requires resources in your AWS account to inject faults into.

THIS TEMPLATE WILL INJECT REAL FAULTS! THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## What this experiment does in your account

- **You set up once:** a security group for the query driver, tagged `FIS-Experiment=DatabaseSlowQuery`, and a rule on your database's security group that lets it in on the database port (see Prerequisites). The experiment never creates, changes or deletes a security group.
- **Before it does anything, it checks the target:** `DatabaseEndpoint` must be the endpoint of one RDS DB instance (a writer or a reader instance) or a cluster's writer endpoint, of the engine `DatabaseEngine` names, tagged `FIS-Ready=True`. Reader, custom and RDS Proxy endpoints, non-RDS endpoints and other engines (such as DocumentDB or Neptune) are refused.
- **Each run creates:** one EC2 instance in your subnet (the query driver). It creates no tables and writes no rows: every load statement is a read-only `SELECT`, a wait, or CPU work, over a row source the run generates. The cleanup also ends this run's own sessions, and on Oracle each connection sets its module name.
- **While it runs:** `ConcurrentQueries` workers each run `floor(ExperimentDuration / QueryDuration)` queries of `QueryDuration`, back to back, each worker on its own connection. A query that fails is replaced while there is room; the run fails unless every worker delivered its planned load (see How It Works).
- **Before the first query,** it checks that the database user can list and end its own sessions, so the cleanup can work. If it can't, no query starts and the run fails naming the missing permission.
- **When a run ends or is stopped,** it ends this run's own database sessions and terminates the instance. If it can't, its cleanup step fails and names what is left.
- **A stop at one exact moment can leave the instance running, and nothing reports it.** If the stop arrives in the fraction of a second as a command step finishes, Systems Manager can skip the cleanup. The instance always has a self-shutdown set, at most 35 minutes after boot before the load and at most 10 minutes after the load ends (see Known limitations).
- **After every stop,** check that the instance is gone and that no sessions of the run remain. The commands are under Stop Conditions.
- **The load also affects** every other client of the database: it uses connections, on PostgreSQL holds back cleanup of dead rows for as long as each query runs, and with `cpu` uses CPU on the database (see What else is affected).

## Hypothesis

If a long-running query runs against the {service1} database for far longer than the expected {expected} seconds, monitoring should detect it and notify the DevOps team within {y} minutes, naming the offending statement well enough to act on it. Users of {workload} should still complete the {service1} user journey within the SLA, and other critical user journeys ({service2}, {service3}) should continue unaffected. Once the long-running queries end, any alarm should clear within {z} minutes without manual intervention.

The hypothesis holds only if your monitoring has long-running-query detection configured: a session-view alarm, a slow query log alarm, an alarm on the `DBLoad` metric of CloudWatch Database Insights (which replaced Performance Insights), or a custom metric. On Oracle only the `cpu` pattern raises `DBLoad`: `realistic` and `sleep` wait in idle wait events, which don't count as load (see Where to Look While It Runs). Name the metric and the value that would prove it false, for example "the P1 long-query alarm fires within {y} minutes of a query exceeding {expected} seconds". Measure {y} from the query start the run prints (`FirstQueryStartUTC`, and each query's UTC start), not from the start of the experiment.

### What does this enable me to verify?

This experiment exists to **test your detection, not your database**. It produces queries of a known, controlled duration so you can confirm:

* A long-running query is actually detected, and how long detection takes from the query starting
* Your alarm threshold is set where you think it is: a query held for `QueryDuration` either trips it or it does not
* The alert carries enough to act on: statement text, duration, session, and originating application
* The query is visible where you expect it: Database Insights Top SQL, the slow query log, the engine's session view, or a custom CloudWatch metric
* Whether your detection is really duration-based: compare the `realistic` and `sleep` patterns. If `realistic` alerts and `sleep` does not, your detection is measuring work (such as rows examined), not duration, and a genuinely blocked or waiting query will go unnoticed
* Whether a server-side statement timeout is already protecting you (and whether that is the limit you intended)

## Description

This experiment runs deliberately long queries against your database by:

1. **Checking the target** is one RDS DB instance or a cluster's writer endpoint, of the engine you named, tagged `FIS-Ready=True`, and validating the duration and size parameters, before anything is created
2. **Dynamically creating** an ephemeral EC2 instance as a query driver
3. **Bootstrapping** it with the client for `DatabaseEngine` (PostgreSQL, MySQL, SQL Server, or Oracle)
4. **Reporting any server-side statement limit** up front (read on a connection that sets no limit of its own), since that is the most common reason a slow-query experiment fails to produce slow queries
5. **Checking the cleanup can work**: the database user must be able to list and end its own other sessions; otherwise no query starts and the run fails naming the missing permission
6. **Running `ConcurrentQueries` workers**, each on its own connection, each running `floor(ExperimentDuration / QueryDuration)` queries back to back. Every statement carries a per-run marker so it can be found in logs, Database Insights and session views
7. **Replacing a failed query**: a query that errors, is interrupted (including MySQL `SLEEP()` returning 1, a dropped connection, or a server statement timeout) or ends before 95% of `QueryDuration` doesn't count; the worker runs a replacement of full `QueryDuration` while one still fits, reconnecting first when the query ended in an error. Three queries in a row that fail within 2 seconds of starting, or a worker left without a connection for more than 30 seconds, stop the run at once, with the error text
8. **Observing the database's own session view** on a background connection, recording the longest query duration and peak concurrency as monitoring would see it (reported for information; the pass/fail test is client-side)
9. **Verifying** that every worker delivered its planned load (its counted queries add up to at least 95% of the planned time, with no gap over 30 seconds from the worker's start or between its queries), and failing the run otherwise
10. **Ending this run's own sessions** by marker, then terminating the query driver

**No data is written to your database.** No tables are created and no rows are inserted or modified. The statements still have side effects on the database while they run: on PostgreSQL each holds back the cleanup of dead rows, and the generated row source can spill to temporary files (see What else is affected). It is a real fault against a real database.

Supported targets: RDS and Aurora PostgreSQL, RDS and Aurora MySQL, RDS SQL Server, and RDS Oracle (18c or later), through one DB instance's endpoint or a cluster's writer endpoint. Each of these engines was live-tested: the RDS engines through a DB instance endpoint, the Aurora engines through a cluster writer endpoint (versions under Prerequisites, Tested with). Run a short smoke test against your target engine first: `QueryDuration=PT2M`, `ExperimentDuration=PT2M`, `ConcurrentQueries=1`. A run that finishes normally leaves no session for the cleanup to end, so stop one smoke test during the query to exercise the session cleanup.

### Choosing a query pattern

| | `realistic` (default) | `sleep` | `cpu` |
|---|---|---|---|
| Shape | Real read-only scan, then waits for `QueryDuration` | Pure wait, examines no rows | Sustained CPU-bound work for about `QueryDuration` |
| Duration | `QueryDuration` plus the scan time | `QueryDuration` | At least 95% of `QueryDuration` to count; by runtime calibration on PostgreSQL, MySQL and Oracle, ended by the run at 1.1 × `QueryDuration` if it runs longer; a time-bounded loop on SQL Server |
| Rows examined | Generated rows | None | Generated rows (CPU work) |
| Server cost | One scan, then a waiting session | Negligible; one waiting session | Real CPU for the full duration: about one vCPU per query in the live tests (see below) |
| Visible to (measured) | Session views, duration-based alarms and slow query logs. Database Insights load for the whole query, except on Oracle (see Where to Look) | Session views, duration-based alarms and slow query logs that filter by duration only. Database Insights load as for `realistic` | All of the above **plus** CPU alarms, and Database Insights load on Oracle too |
| Best for | **Most runs** | Isolating whether detection is genuinely duration-based | A query that is both long **and** genuinely expensive |

**Use `realistic` unless you have a reason not to.** It scans rows and has a real plan, so it should reach monitoring surfaces that filter out trivial statements, while the wait pins the duration close to `QueryDuration`. The scan adds to `QueryDuration` (measured at the default `ScanRowCount`, which MySQL ignores: about 0.1 s on PostgreSQL, under 0.05 s on MySQL, SQL Server and Oracle). It is still read-only: the scan is a `COUNT(*)` and nothing is modified.

The scanned rows always come from a **generated row source**, never from a table you name. An earlier version took a table name as a parameter (`TargetTableName`); it was removed because a `SELECT` against an operator-supplied name runs as the experiment's database user, the master user by default, so whoever owns that object could make it a view over a `SECURITY INVOKER` function and have it execute with master rights. An identifier allowlist does not close that: the name is valid, the payload is the object behind it. If you want the scan to hit a specific table of your own, you can edit the `SYNTHETIC_SOURCE` entry for your engine in the automation document, where it is a reviewed constant rather than an input. That brings the same risk back unless only `DatabaseUser` can drop or replace that table (and, on PostgreSQL, its schema). The scan then also holds that table's lock for the whole query, scan and wait, so DDL on the table waits for it.

`sleep` is a deliberate contrast: run `realistic` first to confirm detection works, then `sleep`. If `realistic` fires an alarm and `sleep` does not, your detection depends on the query doing work, and a genuinely blocked or waiting query will be missed.

> **`cpu` consumes real CPU on your database.** Size `CpuWorkUnits` and `ConcurrentQueries` against the instance class, and do not run it against anything serving production traffic. In the live tests on 2-vCPU instance classes, one `cpu` query used about one vCPU (50-57% `CPUUtilization`) on every engine measured, and the default 3 concurrent queries used the whole instance (99-100%). SQL Server is the exception: it keeps each session on one of its schedulers (one per vCPU), so the three used one vCPU (about 53%) in a run where they shared a scheduler, and the whole instance (about 100%) in a run where they were split two and one. Calibration runs on one uncontended connection, so when the concurrent queries compete for CPU each runs longer than calibrated. The run bounds that: it ends a `cpu` query at 1.1 × `QueryDuration` and still counts it (see How the cpu pattern reaches its duration).

How `realistic` is built per engine, and the caveats that come with each shape:

| Engine | `realistic` statement | Note |
|---|---|---|
| PostgreSQL | `WITH scan AS (SELECT pg_catalog.count(*) ... FROM <source>) SELECT rows_examined, pg_catalog.pg_sleep(n) FROM scan` | Single statement. Every function and operator is called by its `pg_catalog` name, so a function or operator someone creates in a schema on the search path can't stand in for it |
| MySQL | `SELECT s.rows_examined, SLEEP(n) FROM (SELECT COUNT(*) ... FROM <source>) s` | Single statement. If the server interrupts `SLEEP()` it returns 1; the run counts that query as interrupted and replaces it |
| SQL Server | `SELECT COUNT_BIG(*) ... FROM <source>; WAITFOR DELAY 'hh:mm:ss'` | A two-statement batch. The experiment reads through every result set, so the whole batch is timed. Top-SQL views may attribute the time to the batch rather than the inner `SELECT`; the session stays active for the full duration |
| Oracle | `SELECT (SELECT COUNT(*) FROM <source>), SYS.DBMS_PIPE.RECEIVE_MESSAGE('<marker>-<random>', n) FROM dual` | A single SQL statement where `DBMS_PIPE` is executable, else an anonymous PL/SQL block that waits in `SYS.DBMS_SESSION.SLEEP` (see below) |

`<source>` is always a generated row source: `pg_catalog.generate_series` (PostgreSQL), `information_schema.COLUMNS` (MySQL), a `TOP (ScanRowCount)` cross join of `sys.all_objects` (SQL Server), or a cross join of two 1,000-row `CONNECT BY` sources limited to `ScanRowCount` rows (Oracle). **`ScanRowCount` is ignored on MySQL**, whose source is `information_schema.COLUMNS` and takes no row count.

#### Oracle: why a single SQL statement matters

An anonymous PL/SQL block is hard to recognise as a slow query: `v$sql`, `v$session.sql_id` and AWR attribute the time to the block, not to a `SELECT`. `DBMS_PIPE.RECEIVE_MESSAGE` is a function, so it can be called from SQL, putting the wait inside the statement itself and giving the fault its own `SQL_ID`. The experiment probes for this at startup and reports which form it chose. If `DBMS_PIPE` is not executable by `DatabaseUser` it falls back to the PL/SQL block and recommends `GRANT EXECUTE ON SYS.DBMS_PIPE` (on RDS Oracle, via `rdsadmin.rdsadmin_util.grant_sys_object`). Each query waits on its own pipe with a random name, so no other session can end the wait early. The session is `ACTIVE` for the full duration in both forms (both confirmed live), so session-view monitoring works either way; only top-SQL attribution differs. **Both waits are idle wait events** (`pipe get` for the pipe, `PL/SQL lock timer` for `DBMS_SESSION.SLEEP`), so Active Session History and Database Insights don't count them as load even though the elapsed time is long. In the live test with the pipe form, `realistic` and `sleep` showed near-zero database load and their statements were not in Top SQL, while each `cpu` query added about one active session to the database load and ranked first in Top SQL. So Oracle `realistic` is a good test of elapsed-time detection and a poor test of load detection; use `cpu` if you need Oracle to register as load.

#### How the cpu pattern reaches its duration

On PostgreSQL, MySQL and Oracle, `cpu` calibrates one bounded burn unit at startup and repeats it enough times to fill 1.05 × `QueryDuration`. The fastest timing can still be a few percent off, so the extra 5% keeps a query counted when its burns run up to about 9.5% faster than timed; one whose burns run slower still counts, ended at 1.1 × `QueryDuration` at the latest, as the next paragraph describes. Calibration starts from a unit of 1,000 and grows it toward about half a second, never above `CpuWorkUnits`, so the first attempt is always small. If the unit is still shorter than that at `CpuWorkUnits`, calibration times more repeats of it instead, until one timing lasts 2 seconds, then times that size twice more and uses the fastest of the three, so one slow timing can't shorten every query; the repeat count is computed only once a timing has lasted 2 seconds. `CpuWorkUnits` is the largest unit allowed: at most 100,000 on PostgreSQL (where each unit is a `generate_series`: at the default 4 MB `work_mem`, a unit of 81,000 stayed in memory and one of 100,000 spilled about 340 KB per repeat to a temporary file, measured on RDS PostgreSQL 17) and 1,000,000 on the other engines. On Oracle every row source is a cross join of two 1,000-level `CONNECT BY` sources, never one large `CONNECT BY` (which can raise ORA-30009), so a burn has at most 1,000,000 repeats: a run that would need more fails at calibration, before any query, and asks for a larger `CpuWorkUnits`. On SQL Server, `cpu` runs a time-bounded `WHILE SYSDATETIME() < @end` loop of hash work instead, so it reaches `QueryDuration` without calibration; there `CpuWorkUnits` sizes each loop batch. The run reports the unit and the repeat count it chose.

Calibration times the burn with nothing else running, so when the concurrent queries compete for CPU each repeat takes longer and the query runs past `QueryDuration`. The run ends a calibrated `cpu` query at **1.1 × `QueryDuration`** and counts it: on PostgreSQL with the connection's `statement_timeout`, on MySQL with a `MAX_EXECUTION_TIME` hint on the statement, and on Oracle with the driver's call timeout, each at 1.1 × `QueryDuration` (PostgreSQL and Oracle up to 1 s later). For `cpu` queries those limits replace a lower server-side statement limit on PostgreSQL and MySQL, so test a server-side limit with `realistic` or `sleep`. At the default 3 concurrent queries on 2-vCPU classes, every calibrated `cpu` query in the live tests reached that bound (990-991 s for PT15M) and was counted. One query alone ended near its target of 1.05 × `QueryDuration` (189 s for PT3M): after 186-197 s. SQL Server's loop ends at `QueryDuration`.

## Prerequisites

Before running this experiment, ensure that:

1. **VPC Configuration**:
   - A subnet that can reach your database, and whose route table and any VPC endpoints/NAT give the query driver outbound HTTPS (443) to: Amazon SSM and SSM Messages, AWS Secrets Manager, the Amazon Linux package repositories and PyPI, and `packages.microsoft.com` (SQL Server) or `download.oracle.com` (Oracle). Interface endpoints alone are not enough: the client installs need an internet route via IGW or NAT.

2. **Load generator security group**: create it once, in the subnet's VPC, and use it for every run. If your database's security group is managed by CloudFormation, the CDK or Terraform, add the group and the rule there instead.
   1. Create the group with the tag the automation role's IAM policy requires (the command prints the new group's ID; if the VPC already has a group with this name, use it or pick another name):
      ```
      aws ec2 create-security-group \
        --group-name FIS-DatabaseSlowQuery-LoadGenerator \
        --description "Query driver for the FIS database slow query experiment" \
        --vpc-id <VPC ID> \
        --tag-specifications 'ResourceType=security-group,Tags=[{Key=FIS-Experiment,Value=DatabaseSlowQuery}]'
      ```
   2. Allow it into your database's security group on the database port:
      ```
      aws ec2 authorize-security-group-ingress \
        --group-id <database security group ID> \
        --ip-permissions 'IpProtocol=tcp,FromPort=<port>,ToPort=<port>,UserIdGroupPairs=[{GroupId=<load generator security group ID>}]'
      ```
   3. Replace the group's allow-all outbound rule with two rules, the database port to your database's security group and HTTPS (443):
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
   4. Check the outbound rules: `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<load generator security group ID> --query "SecurityGroupRules[?IsEgress].[SecurityGroupRuleId,IpProtocol,FromPort,CidrIpv4,CidrIpv6,ReferencedGroupInfo.GroupId]"`. It should list only the two rules you added. If it also lists a rule to `::/0`, remove it with `aws ec2 revoke-security-group-egress --group-id <load generator security group ID> --security-group-rule-ids <rule ID>`.

   Outside a run the group has no members, so the rule on your database's security group lets nothing in. Use the group only for this experiment.

3. **Database Configuration**:
   - A supported database, tagged `FIS-Ready=True` on the RDS DB instance or cluster. For the instance endpoint of a cluster member (Aurora or a Multi-AZ DB cluster), the tag may be on the instance or on its cluster. CheckTargets refuses to run otherwise.
   - Use the endpoint of one DB instance (the writer, or one reader instance) or the cluster's writer endpoint. A reader or custom endpoint is refused, because it spreads the connections over several instances and the session cleanup, which connects once, would see only one of them.
   - You know the database endpoint and username, and the password is in a Secrets Manager secret (a JSON secret with a `password` key, or a plain-text secret). Use a secret made for this experiment.
   - The database user can connect and run read-only `SELECT`s, and **must** be able to list and end its own other sessions. The run checks this before the first query and fails, starting nothing, when it can't. Per engine:
     - **PostgreSQL**: nothing extra. A user sees its own sessions in `pg_stat_activity` and may `pg_terminate_backend` them.
     - **MySQL**: `performance_schema` must be on, because the run finds its sessions by the `program_name` connection attribute it sets, in `performance_schema.session_account_connect_attrs`, never by statement text. Check with `SELECT @@performance_schema;` (1 = on). It is a static parameter: turning it on needs a change in the DB parameter group and a reboot, and on Aurora MySQL the DB cluster parameter group sets it when the instance's DB parameter group leaves it at its default. On Aurora MySQL with Database Insights on, leaving it at its default in both parameter groups also works: Database Insights then turns it on, after a reboot ([Turn on the Performance Schema for Aurora MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_PerfInsights.EnableMySQL.RDS.html)). Without it the run refuses to start, naming it. A user sees its own threads in `information_schema.PROCESSLIST` and may `KILL` them. The user needs a privilege on the `DatabaseName` database, such as `SELECT`, to connect to it.
     - **SQL Server**: `VIEW SERVER STATE` (to list the run's sessions; without it the session view shows only the caller's own session) and `ALTER ANY CONNECTION` (to `KILL` them). The RDS master user has both and can grant them, but it can't create a database user in `master` (Msg 15247), so create the login's database user in a user database and set `DatabaseName` to it.
     - **Oracle**: `SELECT` on `V$SESSION` and `GV$SESSION` (for example through `SELECT_CATALOG_ROLE`) and `EXECUTE` on `rdsadmin.rdsadmin_util` (the run checks that `ALL_PROCEDURES` lists `RDSADMIN.RDSADMIN_UTIL.KILL`); the RDS master user has these.
   - Oracle 18c or later: the PL/SQL form waits in `DBMS_SESSION.SLEEP`, which 18c added.
   - `ConcurrentQueries` connections are available within the connection limit, with headroom for the observer, probe, calibration and cleanup connections and for one replacement connection per worker (a `cpu` query ended at its bound also reconnects).

4. **Query driver**:
   - The default AMI is the latest Amazon Linux 2023 x86_64 image. It includes the SSM Agent (3.x; the runbook only sends `AWS-RunShellScript` commands), cloud-init, Python 3.9, `bash` 5, `dnf`, `curl`, `awk`, coreutils `stat`/`timeout`, util-linux `flock`, and systemd `shutdown`/`busctl`, all used by the scripts. Another `LatestAmiId` must provide the same on x86_64, and the Amazon Linux 2023 package names the install uses (`python3-pip`, `postgresql15`, `mariadb105`, `libaio`, `unixODBC-devel`).
   - The install step installs, per engine, with pinned Python package versions: PostgreSQL `psycopg2-binary` 2.9.10; MySQL `mysql-connector-python` 9.2.0 (the first with a read timeout); SQL Server `pyodbc` 5.2.0 with Microsoft ODBC Driver 18 for SQL Server (`mssql-tools18` from Microsoft's RHEL 9 repository, the version that repository serves); Oracle `oracledb` 2.5.1 in thick mode with Oracle Instant Client 23.4; and `boto3` 1.35.99 on all.
   - The instance keeps its per-run files in `/var/lib/fis-database-slow-query/<execution id>`, readable only by root.

5. **Monitoring you intend to test is already in place.** This experiment is pointless against a database with no long-running-query detection: set that up first.

6. **Tested with**: RDS PostgreSQL 17.11 (db.t4g.micro, db.t4g.small), Aurora PostgreSQL 17.9 (db.t4g.medium), RDS MySQL 8.0.46 (db.t3.small), Aurora MySQL 3.14.0, compatible with MySQL 8.0.46 (db.t4g.medium), RDS SQL Server 2022 Express 16.00.4305.5 (db.t3.small) and RDS Oracle SE2 19c (db.t3.small), all 2-vCPU classes, in nine Regions (us-east-1, us-east-2, us-west-2, ca-central-1, eu-central-1, eu-west-1, eu-north-1, ap-northeast-1, ap-northeast-2). The RDS databases were single DB instances reached by their instance endpoint, the Aurora clusters were reached by their writer endpoint. Not live-tested: the instance endpoint of a read replica or of a cluster member, and Multi-AZ DB clusters.

### Create Required Experiment Resources

1. **Experiment template**: import `database-slow-query-experiment-template.json` into your AWS account via the CLI or the CDK. For step by step instructions, [click here](https://github.com/aws-samples/fis-template-library-tooling).

2. **IAM Roles**: create these roles using the sample policies provided:
   - FIS execution role (`DatabaseSlowQuery-FIS-Role`) with `database-slow-query-fis-role-iam-policy.json` and trust policy `fis-iam-trust-relationship.json`.
   - SSM automation role (`DatabaseSlowQuery-SSM-Automation-Role`) with `database-slow-query-ssm-automation-role-iam-policy.json` and trust policy `ssm-iam-trust-relationship.json`. It can launch an instance only with the `DatabaseSlowQuery-Instance-Profile` profile into a security group tagged `FIS-Experiment=DatabaseSlowQuery`, run commands only on instances tagged `FIS-Experiment=DatabaseSlowQuery`/`ManagedBy=FIS-SSM-Automation`, terminate only such instances, and read RDS metadata for the target check. It has no permission to create, change or delete security groups.
   - EC2 instance role `DatabaseSlowQuery-EC2-Role` with the `AmazonSSMManagedInstanceCore` managed policy **and** `database-slow-query-ec2-instance-role-iam-policy.json`, and trust policy `ec2-iam-trust-relationship.json`. The policy allows `secretsmanager:GetSecretValue` on your database secret only, and `kms:Decrypt` on your customer managed key. **If the secret uses the AWS managed key (`aws/secretsmanager`), delete the `AllowKMSDecryptForSecret` statement**; it has no key ARN to name. The query driver reads the password on the instance under this role; the SSM automation role has no Secrets Manager permission.
   - The instance profile must be named `DatabaseSlowQuery-Instance-Profile` and hold that role. The console's EC2 role wizard creates a profile named after the role instead, so create this one with the CLI:
     ```
     aws iam create-instance-profile --instance-profile-name DatabaseSlowQuery-Instance-Profile
     aws iam add-role-to-instance-profile --instance-profile-name DatabaseSlowQuery-Instance-Profile --role-name DatabaseSlowQuery-EC2-Role
     ```
   - Replace `<YOUR DATABASE SECRET ARN>`, `<YOUR CUSTOMER MANAGED KMS KEY ARN>`, `<YOUR REGION>` and `<YOUR AWS ACCOUNT>` in the policies and trust policies.
   - **Note**: this template hardcodes the role, profile and document names in the automation document's `assumeRole`, the FIS action's `documentArn`, the template's `roleArn`, and both IAM policies. Create the resources with these exact names, or update `database-slow-query-automation.yaml`, `database-slow-query-experiment-template.json`, `database-slow-query-fis-role-iam-policy.json` and `database-slow-query-ssm-automation-role-iam-policy.json` consistently if you rename them.

3. **SSM Document**: deploy `database-slow-query-automation.yaml`, naming it `DatabaseSlowQuery-Automation`.

## How It Works

Each step has its own timeout, given in parentheses. The whole runbook, at its longest (14,740 s), fits inside the FIS action's `maxDuration` of PT250M (15,000 s).

1. **CheckTargets** (aws:executeScript, 120 s): validates the duration and size parameters; resolves `DatabaseEndpoint` against every RDS DB instance and cluster in the account and Region; and fails unless it is exactly one instance endpoint or cluster writer endpoint, of an engine `DatabaseEngine` covers, tagged `FIS-Ready=True` (for a cluster member's instance endpoint, the tag may be on the instance or its cluster), on `DatabasePort`. A reader or custom endpoint, a non-RDS or RDS Proxy endpoint, another engine, a missing tag or a port mismatch fails the run before anything is created.
2. **LaunchLoadGenerator** (aws:runInstances, 300 s): starts one instance of `InstanceType` in `SubnetId` with your load generator security group, the instance profile `DatabaseSlowQuery-Instance-Profile`, IMDSv2 required, the client token set to the execution ID, `InstanceInitiatedShutdownBehavior=terminate`, and user data that runs `shutdown -h +35`, so the instance terminates itself if nothing later moves or cancels that.
3. **WaitForSSMAgent** (300 s): waits for the SSM Agent to report online.
4. **InstallDatabaseClient** (980 s; the command is bounded at 840 s): installs the client for `DatabaseEngine`. The 35-minute expiry from boot covers the launch, the agent wait, the install and the delivery of the next command.
5. **ExecuteSlowQueries** (12,540 s; the command is bounded at 12,400 s): under a per-run lock (`/var/lib/fis-database-slow-query/<execution id>.lock`, beside the root-only run directory), writes the load and cleanup scripts into the run directory, refuses to start if a stop has already marked the run stopped, then starts the load with `python3 -u` and records its PID with its start time. The load script then:
   - moves the instance's self-shutdown to the end of the longest this load can take, plus the two cleanup steps and 10 minutes. If it can't, it fails before connecting to the database. If a stop marked the run stopped meanwhile, it puts the self-shutdown back to 10 minutes out and starts nothing;
   - reads the password, connects once, reports any server-side statement limit (on PostgreSQL read before the connection sets its own 30 s limit) and, on Oracle, which statement form it can use;
   - checks that the cleanup can list and end this user's other sessions (see Prerequisites), and fails, starting no query, if not;
   - calibrates the `cpu` burn, and fails if setup took more than 240 s;
   - starts `ConcurrentQueries` workers 0.2 s apart. Each runs up to `N = floor(ExperimentDuration / QueryDuration)` counted queries back to back from its own start. A query counts if it ran at least 95% of `QueryDuration` and ended cleanly, or if it is a `cpu` query the run ended at 1.1 × `QueryDuration`. A query that doesn't count is replaced by another of full `QueryDuration` (after a reconnect, if it ended in an error), and a worker starts a query only while a full `QueryDuration` still fits in its window of `(N + 1) × QueryDuration`, plus 5% of `N × QueryDuration` for scan time and calibration error, plus 30 s for reconnects. That spare `QueryDuration` is the time a worker has for replacements: one full-length query, or more when the failed queries ended early; the last query may run past the window. A worker delivered its load when its counted queries, each credited at most 1.1 × `QueryDuration` even when its result reached the client later, add up to at least 95% of `N × QueryDuration` and no gap longer than 30 s, measured both from the worker's own start to its first query and between its queries (so a load shifted late in the window fails). Three queries in a row that fail within 2 s of starting, or a worker left without a connection for more than 30 s since its start or its last query, stop the whole run at once, naming the worker and the error. Each connection has a connect timeout and a timeout on each call (on PostgreSQL, TCP keepalives instead for `realistic` and `sleep`, so the server's own `statement_timeout` still applies); a worker still blocked 300 s after its window (and, for `cpu`, the bound) ends is reported as hung;
   - samples the session view on a background connection, for information (on MySQL it counts only sessions whose `COMMAND` is `Query`);
   - after the setup lines it printed while starting (the self-shutdown time, the target, the pattern and load window, the server-side limit, on Oracle the statement form, for `cpu` the calibration, and the statement), prints, in this order: the JSON result line (with the totals, `FirstQueryStartUTC` and the session-view readings) and the verdict; the count of hung workers; one line per worker with its planned and counted queries, replacements, failed connects, its first query's UTC start and its last query's end, and why it fell short; the first 10 query errors; then each query's UTC start and end, length and result, up to about 3,000 characters, with a note of how many lines were left out. The whole output stays under 20,000 characters at every allowed setting. `GetCommandInvocation` returns the first 24,000 characters of a step's output, so the API and the console show all of it. The run fails unless every worker delivered its load and none hung.

   When the load ends, the step moves the self-shutdown to 10 minutes out.
6. **TerminateQueries** (320 s; failure path too): moves the self-shutdown to 10 minutes out, stops this run's load process, then ends this run's database sessions by marker prefix (the marker is `FIS-SLOW-QUERY-` plus the last 8 letters and digits of the execution ID, lower-cased, so calibration, probe and observer sessions are included). The sessions are found by the name each connection carries: PostgreSQL `application_name`, SQL Server program name, Oracle module, MySQL `program_name` connection attribute of the same account, never by statement text. The count of sessions ended comes from listing them again afterwards. If the cleanup can't connect, it retries until its deadline; if its connection is lost or ended after a listing worked (for example in a failover), it lists again once on a new connection. It fails and names the marker if any remain or if it could not list them, for example because the user lacks `VIEW SERVER STATE` on SQL Server or `performance_schema` is off on MySQL; it never reports none left when it couldn't see them. On Oracle, sessions already marked `KILLED` are waited for within the deadline and reported separately, not as left.
7. **CleanupInfrastructure** (180 s; 120 s deadline): finds this run's instance by its client token and terminates it, retrying through EC2's eventual consistency, and fails naming the instance if it is not shutting down or terminated after its terminate call. It uses the client token, not earlier steps' outputs, so it still cleans up after a step that failed partway. Each EC2 call is bounded (3 s to connect, 5 s to read, 3 attempts), so a last sweep started at the deadline still ends inside the step's 180 s.

On a stop, steps 6 and 7 run as **StopQueriesOnCancel** (70 s: delivery 30 s, the minimum Systems Manager accepts, plus a 30 s command and 10 s of margin) and **CleanupInfrastructureOnCancel** (45 s; 35 s deadline), 115 s together, inside the 2-minute cancel window. StopQueriesOnCancel first marks the run stopped under the lock, so a load command the agent has not started yet refuses to start; its session cleanup has a 20 s deadline.

### What else is affected

- **Every other client of the database**: the load uses connections (`ConcurrentQueries`, plus the observer, probe, calibration and cleanup connections, and a replacement connection per failed query) and, with `cpu`, CPU for the full duration of each query (about one vCPU per query in the live tests, see the `cpu` note above). Replicas may lag. Run it only against a database whose other users expect the fault.
- **Cleanup of dead rows**: what each pattern holds back depends on the engine. On **PostgreSQL** every running statement holds a snapshot, so every pattern holds back VACUUM's `xmin` horizon for every database on the instance for as long as each query runs (and, through `hot_standby_feedback`, on the writer when you target a reader); dead rows grow on a write-heavy database and alarms on transaction age may fire. That follows from PostgreSQL's documented snapshot rules, and the live tests showed it: each `realistic` session kept the same `backend_xmin` for its whole query. On **MySQL** InnoDB opens a read view at a transaction's first consistent read of an InnoDB table, so `sleep` (`SLEEP()`) and `cpu` (`BENCHMARK()`) read no table and are expected not to hold back purge; whether `realistic`'s read of `information_schema.COLUMNS` does is not settled by the documentation, nor by the live tests, whose databases had too little write traffic to show it. On **SQL Server** under the default read committed isolation, and on **Oracle**, which has no dead-row cleanup a query delays, no effect is expected. The MySQL, SQL Server and Oracle statements are reasoned from the engines' documentation, not measured.
- **Temporary storage on PostgreSQL**: the generated source materialises `ScanRowCount` rows per query, which can spill to temporary files beyond `work_mem`.
- **Resources sharing the database security group**: the ingress rule you add to your database's security group (Prerequisites) lets the query driver reach every resource that uses that group on the database port, not only the database. Outside a run the query driver group has no members, so the rule admits nothing.
- **The database security group**: it keeps the rule you added between runs; the experiment never changes it. If the group is managed by CloudFormation, the CDK or Terraform, add the rule there so a later deploy does not remove it or report drift.
- **The subnet**: one instance and one network interface for the length of the run.
- The database is selected only by `DatabaseEndpoint`. CheckTargets confirms it is tagged `FIS-Ready=True` and runs the named engine, but it does not check that it is the database you meant among several that share the security group.

## Parameters

### Database Configuration
- **DatabaseEngine**: `postgres`, `mysql`, `sqlserver`, or `oracle` (default: `postgres`). Must match the target's RDS engine (`postgres`/`aurora-postgresql`, `mysql`/`aurora-mysql`, `sqlserver-*`, `oracle-*`)
- **DatabaseEndpoint**: the endpoint of one RDS DB instance (writer or reader instance), or a cluster's writer endpoint; not a reader, custom or RDS Proxy endpoint. The instance or cluster must be tagged `FIS-Ready=True`
- **DatabasePort**: 1-5 digits (default: 5432; 3306 MySQL, 1433 SQL Server, 1521 Oracle). Must be the database's port
- **DatabaseName**: database name, or service name for Oracle (default: `postgres`)
- **DatabaseUser**: database username (default: `postgres`); it must be able to list and end its own sessions (Prerequisites)
- **DatabasePasswordSecretArn**: ARN of the Secrets Manager secret with the password

### Query Settings
- **QueryPattern**: `realistic`, `sleep`, or `cpu` (default: `realistic`) - see Choosing a query pattern
- **ScanRowCount**: rows in the generated row source that `realistic` scans, 100-1000000 (default: 500000). Ignored for other patterns and on MySQL. (There is no table parameter; see Choosing a query pattern for why `TargetTableName` was removed.)
- **QueryDuration**: how long each query runs, ISO8601 PT (default: PT15M). At least `LongQueryThresholdSeconds` + 10 s, at most `ExperimentDuration`, and with `ExperimentDuration` at most PT3H together, so at most PT1H30M. **This is the number your monitoring has to notice.**

  | Value | Scenario |
  |---|---|
  | PT2M - PT5M | Quick threshold check - does the alarm fire at all, and how fast |
  | **PT15M** (default) | A genuinely problematic long-running query |
  | PT30M - PT1H30M | Escalation and on-call response |

  Every value in the table is accepted with the default `LongQueryThresholdSeconds` of 60. For `realistic` the scan adds to it. For `cpu` it is reached by runtime calibration, and a query that runs longer is ended at 1.1 × `QueryDuration` (on SQL Server, a time-bounded loop).
- **ExperimentDuration**: how long each worker's planned queries take: each worker runs `floor(ExperimentDuration / QueryDuration)` queries back to back (default: PT15M, one query). Set it to a multiple of `QueryDuration`; any remainder is not used. `ExperimentDuration` + `QueryDuration` must be at most **PT3H**: the extra `QueryDuration` is the time each worker has for replacement queries
- **ConcurrentQueries**: workers, each running its queries on its own connection, 1-50 (default: 3). Check against your connection limit
- **CpuWorkUnits**: the largest CPU burn unit for `cpu`, at most 100000 on PostgreSQL and 1000000 on MySQL, SQL Server and Oracle (default: 100000). Calibration starts at 1,000 and grows toward about half a second per unit; on SQL Server it sizes each loop batch and nothing is calibrated. On Oracle a value so small that a query would need more than 1,000,000 repeats fails at calibration. Ignored for `realistic` and `sleep`

### Detection Verification
- **LongQueryThresholdSeconds**: the experiment's own threshold, in seconds (default: 60), **not your alarm threshold**. The pattern allows 1-99999, but since `QueryDuration` must be at least this plus 10 s and at most PT1H30M, only 1-5390 can run. The run reports `VisibleToServerSideMonitoring` when the session view showed a query at least this old, and `QueryDuration` must be at least this plus 10 s. Leave it at the default unless you want that report against another value; when you test just under an alarm threshold, keep it at least 10 s below `QueryDuration`

The run passes only when every worker delivers its planned load (counted queries adding up to at least 95% of `floor(ExperimentDuration / QueryDuration) × QueryDuration`, with no gap over 30 s). There is no separate minimum count.

### Infrastructure
- **SubnetId**: subnet for the query driver (`subnet-...`)
- **LoadGeneratorSecurityGroupId**: the security group you created (`sg-...`), tagged `FIS-Experiment=DatabaseSlowQuery`
- **InstanceType**: EC2 instance type, x86_64 only (default: t3.small). The queries run on the database, so the default suffices for most runs
- **LatestAmiId**: AMI for the query driver (default: the latest Amazon Linux 2023 x86_64 image from its public SSM parameter)

## Executing the Experiment
- Once the template is deployed, **update the experiment template** (console or API) to set parameters for your target.
- To update via the console:
  1. Open the FIS Console
  2. Select the experiment template "Database-slow-query"
  3. Select **Actions / Update Experiment Template**
  4. Select the **ExecuteSlowQueries** Action
  5. Update the **Document parameters** to match your target, for example: `{"DatabaseEngine": "postgres", "DatabaseEndpoint": "<your endpoint>", "DatabasePort": "5432", "DatabaseName": "postgres", "DatabaseUser": "postgres", "DatabasePasswordSecretArn": "<your secret ARN>", "QueryPattern": "realistic", "QueryDuration": "PT15M", "ExperimentDuration": "PT15M", "ConcurrentQueries": "3", "LongQueryThresholdSeconds": "60", "CpuWorkUnits": "100000", "ScanRowCount": "500000", "SubnetId": "<your subnet>", "LoadGeneratorSecurityGroupId": "<your load generator SG>", "InstanceType": "t3.small"}`. FIS accepts at most 1,024 characters for this value. With real endpoint, secret ARN and ID values the example is about 650 characters; if long names push it over, leave out the parameters you keep at their defaults
  6. **Note** there is no target defined in the FIS template, since the target is managed through the SSM Automation document and the Document parameters, so **do not amend the target section of the template**
  7. Select **Save** and then **Update experiment template**
  8. You can now **Start experiment**

## Where to Look While It Runs

The point of the experiment is what your monitoring does, so watch these during the run. The marker in the output (`FIS-SLOW-QUERY-<suffix>`) appears in the statement text and the client application name, so you can search for it directly; the cleanup matches the connection name, not statement text, so such a search is never ended by it. The `ExecuteSlowQueries` output gives `FirstQueryStartUTC`, each worker's first query start, and each query's UTC start up to its detail limit, which is where detection lead time starts.

| Surface | PostgreSQL | MySQL | SQL Server | Oracle |
|---|---|---|---|---|
| Session view | `pg_stat_activity` (`state='active'`, `query_start`) | `information_schema.PROCESSLIST` (`TIME`) | `sys.dm_exec_requests` (`start_time`) | `v$session` (`last_call_et`) |
| Slow query log | `log_min_duration_statement` | slow query log, `long_query_time` | Extended Events | AWR / `v$sql` |
| Database Insights | Top SQL by load | Top SQL by load | Top SQL by load | Top SQL by load |
| CloudWatch | `CPUUtilization`, `DatabaseConnections` | same | same | same |

What the live tests showed (Database Insights on Aurora PostgreSQL, Aurora MySQL, SQL Server and Oracle; slow query logs on RDS PostgreSQL, RDS MySQL and Aurora MySQL):
- **Database Insights counts a waiting query as load, except on Oracle.** On Aurora PostgreSQL (wait event `Timeout:PgSleep`), Aurora MySQL (`User sleep`) and SQL Server (`WAITFOR`), each `realistic` or `sleep` query added about one active session to the database load for its whole duration, as each `cpu` query did. On Oracle the waits are idle wait events: `realistic` and `sleep` showed near-zero load and did not appear in Top SQL.
- **The slow query log records by duration.** PostgreSQL's `log_min_duration_statement` logged every `realistic` and `sleep` query, and a `cpu` query that ended on its own; a `cpu` query the run ended at 1.1 × `QueryDuration` was logged only as a `canceling statement due to statement timeout` error with its statement, without a duration. MySQL logged all three patterns, `sleep` with `Rows_examined: 1`, so raising `min_examined_row_limit` (default 0) above 1 would filter it out.

**If `realistic` is detected and `sleep` is not, that is a genuine gap in your coverage** - a query that waits without working goes unseen. `cpu` is the pattern to test CPU alarms, and on Oracle it is the only one that registers as database load.

## Stop Conditions

The experiment template does not have any specific stop conditions defined by default. It will continue to run until the query phase completes, a step fails, or it is manually stopped via the FIS console/API.

Stop conditions are based on an AWS CloudWatch alarm based on an operational or
business metric requiring an immediate end of the fault injection. This
template makes no assumptions about your application and the relevant metrics
and does not include stop conditions by default.

A stop cancels the automation. Systems Manager then runs the cancel workflow for at most two minutes, so the runbook has a separate, shorter cleanup for it. Which cleanup runs depends on when the stop comes:

- **Before the load starts** (CheckTargets, LaunchLoadGenerator, WaitForSSMAgent, InstallDatabaseClient): `CleanupInfrastructureOnCancel` terminates the instance if one was launched. No sessions exist yet.
- **During the load (ExecuteSlowQueries) or during TerminateQueries**: `StopQueriesOnCancel` marks the run stopped (so a load the agent has not started refuses to start), moves the self-shutdown to 10 minutes out, stops this run's load process, and ends this run's sessions by marker within a 20-second deadline; then `CleanupInfrastructureOnCancel` terminates the instance. A stop during TerminateQueries cuts that step off and runs the same pair, so the session cleanup starts again from the beginning. The two steps are bounded at 70 s and 45 s, inside the 2-minute cancel window.
- **During CleanupInfrastructure**: `CleanupInfrastructureOnCancel` runs again; it is safe to run twice.

A stop during a step that runs a command on the instance (InstallDatabaseClient, ExecuteSlowQueries or TerminateQueries) also makes Systems Manager try to cancel that command as the automation role. The role isn't granted `ssm:CancelCommand`, because that permission can't be limited to this run's commands, so CloudTrail shows one `AccessDenied` for it; the stop steps above end the run's work instead.

A stop does not instantly free the database: a `pg_sleep`, `WAITFOR`, pipe wait, `DBMS_SESSION.SLEEP` or `SLEEP()` whose client was killed keeps its session until the server notices or the session is ended. The stop path ends this run's sessions by marker; if it cannot, the step fails and names the marker, and the sessions clear only when the server notices the client is gone. A run whose user lacks the session-ending grants does not get this far: it fails before its first query. In the live tests a stop during the load ended the run's sessions within 13 s, and the stop path, including terminating the query driver, finished 29 to 35 s after the stop on every engine.

**After every stop, check two things**, because FIS shows the experiment Stopped whether or not the cleanup finished. Find the execution ID as in Manual restore, and wait until the automation has ended (`aws ssm get-automation-execution --automation-execution-id <execution ID> --query "AutomationExecution.AutomationExecutionStatus"` shows anything other than `InProgress` or `Cancelling`). Then:

- **The query driver**: `aws ec2 describe-instances --filters Name=tag:FIS-Experiment,Values=DatabaseSlowQuery Name=instance-state-name,Values=pending,running,stopping,stopped --query "Reservations[].Instances[].[InstanceId,State.Name,LaunchTime,ClientToken]"`. The last column is the execution ID of the run that launched the instance. If it lists an instance whose run has ended, terminate it with `aws ec2 terminate-instances --instance-ids <instance ID>`. Leave an instance whose run is still going.
- **This run's sessions**: if the stop came during the load, check the session view for the run's marker as Manual restore describes.

A stopped experiment can't be resumed; start a new one ([stop an experiment](https://docs.aws.amazon.com/fis/latest/userguide/stop-experiment.html)). A stop does not undo the load's effect on the database; connections, any replica lag and the held-back cleanup of dead rows recover on their own once the sessions end.

### Known limitations

- **A stop at the wrong moment can skip the cleanup.** If a stop arrives in the fraction of a second as a command step finishes, Systems Manager can end the automation without running either stop step. The query driver is then left running, no step names it, and FIS shows the experiment stopped. Its self-shutdown still ends it. What a skip leaves depends on the boundary: between LaunchLoadGenerator and ExecuteSlowQueries, the instance terminates itself 35 minutes after boot at most (no sessions exist yet); at the start of ExecuteSlowQueries, before the load script moves the expiry, the same; at the end of ExecuteSlowQueries or of TerminateQueries, it terminates itself 10 minutes after that step set the expiry, and a skip at the end of ExecuteSlowQueries can also leave sessions of a failed load, which then clear only when the server notices the client is gone. Once CleanupInfrastructure has run, the instance is already shutting down. The query-driver check under Stop Conditions finds it sooner. The live tests didn't hit that moment: in 22 stops at every stage of a run, the stop steps for that stage always ran and every query driver launched was terminated by a cleanup step.
- **A session the cleanup cannot end is left until the server notices.** If ending a session fails (for example a `KILL` refused mid-run), the cleanup step fails and names the marker, and that session keeps running server-side until the engine's dead-connection detection ends it. In the live tests SQL Server ended a stopped client's `WAITFOR` sessions itself within about 2 s, so the cleanup found none left; PostgreSQL, MySQL and Oracle still had the sessions when the cleanup ended them a few seconds later.
- **On Oracle, a session marked `KILLED` may stay in `v$session` for a while.** The cleanup waits for such sessions within its deadline and reports any still listed separately; they are already ending.
- **Anyone who can start a session or send a command to the query driver during a run can read the database password.** The instance role can read the secret, and `ssm-user` has `sudo` on Amazon Linux 2023, so a principal allowed `ssm:StartSession` or `ssm:SendCommand` on the instance can take the role's credentials and call `GetSecretValue`. Use a secret made for this experiment, and keep those permissions away from instances tagged `FIS-Experiment=DatabaseSlowQuery`. For example, attach this statement to the roles and users that have Session Manager or Run Command access (the automation role itself sends only `AWS-RunShellScript`, which this does not block unless you attach it there too):
  ```
  {"Effect": "Deny", "Action": ["ssm:StartSession", "ssm:SendCommand"], "Resource": "arn:aws:ec2:*:*:instance/*",
   "Condition": {"StringEquals": {"aws:ResourceTag/FIS-Experiment": "DatabaseSlowQuery"}}}
  ```
- **The connection to the database is not certificate-checked.** PostgreSQL uses libpq's default `sslmode=prefer`, MySQL Connector/Python does not verify the server certificate by default, SQL Server sets `TrustServerCertificate=yes`, and the Oracle connection is plain TCP, encrypted only if the server enforces Oracle native network encryption. Inside a VPC with Amazon-provided DNS that is the usual setup; if the database is reached across another network, review it first.
- **A worker can fall short when its queries run long.** A worker starts a query only while a full `QueryDuration` fits in its window, so with `cpu` on a busy database (queries up to 1.1 × `QueryDuration`) a run that repeats many queries can have fewer counted queries than planned. It still passes when the counted queries add up to 95% of the planned time with no gap over 30 s; otherwise the run says which worker fell short, by how much, and its longest gap.
- **A reconnect longer than 30 seconds fails the run.** A failover or reboot that keeps a worker without a connection for more than 30 s (measured from its start or its last query) leaves a gap in the load; the run stops early and fails, naming the worker's longest gap or the connect error. The same happens when the database refuses connections because other clients have used up its connection limit. In the live tests a reboot of an RDS PostgreSQL instance, without failover, cut the workers off for about 12 s, so each ran one replacement and the run passed, while a 45-second loss of login stopped the run early, naming the worker. A Multi-AZ or Aurora failover was not tested.

### Manual restore

If a run ends Failed or Stopped and its output names something left, remove it as follows. First find the automation execution ID:

```
aws ssm describe-automation-executions \
  --filters Key=StartTimeAfter,Values=<experiment start time, e.g. 2026-01-01T09:00:00Z> \
  --query "AutomationExecutionMetadataList[?contains(DocumentName, 'DatabaseSlowQuery-Automation')].[AutomationExecutionId,AutomationExecutionStatus,ExecutionStartTime]"
```

- **Instance**: `aws ec2 describe-instances --filters Name=client-token,Values=<execution ID> --query "Reservations[].Instances[].[InstanceId,State.Name]"`, then `aws ec2 terminate-instances --instance-ids <instance ID>`.
- **Sessions**: the marker is `FIS-SLOW-QUERY-<suffix>`, where `<suffix>` is the last 8 letters and digits of the execution ID, in lower case. Connect as the experiment's user to the same instance endpoint (or the writer endpoint) the run used, list this run's sessions and end them. Each statement below selects what the cleanup itself selects:
  - PostgreSQL: `SELECT pg_catalog.pg_terminate_backend(pid) FROM pg_catalog.pg_stat_activity WHERE application_name LIKE 'FIS-SLOW-QUERY-<suffix>%' AND pid <> pg_catalog.pg_backend_pid();`
  - MySQL: `SELECT p.ID FROM information_schema.PROCESSLIST p JOIN performance_schema.session_connect_attrs a ON a.PROCESSLIST_ID = p.ID WHERE a.ATTR_NAME = 'program_name' AND a.ATTR_VALUE LIKE 'FIS-SLOW-QUERY-<suffix>%' AND p.USER = '<DatabaseUser>' AND p.ID <> CONNECTION_ID();`, then `KILL <id>;` for each. The cleanup reads `session_account_connect_attrs`, but that view shows only sessions from the client host you connect from, so from anywhere but the query driver use `session_connect_attrs`, which needs `SELECT` on `performance_schema`.
  - SQL Server: `SELECT session_id FROM sys.dm_exec_sessions WHERE program_name LIKE 'FIS-SLOW-QUERY-<suffix>%' AND login_name = SUSER_SNAME() AND session_id <> @@SPID;`, then `KILL <session_id>;` for each (needs `VIEW SERVER STATE` and `ALTER ANY CONNECTION`).
  - Oracle: `SELECT sid, serial#, status FROM gv$session WHERE module LIKE 'FIS-SLOW-QUERY-<suffix>%';`, then `EXEC rdsadmin.rdsadmin_util.kill(<sid>, <serial#>, 'IMMEDIATE');` for each that is not already `KILLED`.
- **When you stop using the experiment**: remove the rule from your database's security group with `aws ec2 revoke-security-group-ingress --group-id <database security group ID> --ip-permissions 'IpProtocol=tcp,FromPort=<port>,ToPort=<port>,UserIdGroupPairs=[{GroupId=<load generator security group ID>}]'`, then, once no query driver is running, delete the group with `aws ec2 delete-security-group --group-id <load generator security group ID>`.

## Next Steps

As you adapt this scenario to your needs, we recommend:

1. **Start Small**: one concurrent query with `QueryDuration=PT2M` and `ExperimentDuration=PT2M`, to confirm the path from launch to instance termination. A normal finish leaves no session for the cleanup to end, so run it once more and stop it during the query: only a stop exercises the session cleanup. Then raise `QueryDuration` for a realistic test
2. **Measure Detection Lead Time**: compare `FirstQueryStartUTC` (in the JSON line of the `ExecuteSlowQueries` output, the first line after its setup lines), each worker's first query start, or a query's UTC start in the per-query detail against when your alarm fired. That gap is your detection latency. Don't measure from the step's start time, which includes the instance setup
3. **Probe the Threshold**: run at `QueryDuration` just under and just over your alarm threshold, with `ExperimentDuration` equal to it. For an alarm at 300 seconds, run `PT4M50S` and then `PT5M10S`; both are accepted with the default `LongQueryThresholdSeconds` of 60, which is the experiment's own threshold, not your alarm's. Only the second should fire
4. **Run All Three Patterns**: `realistic` should be caught by duration-based detection, including the slow query log; `sleep` tests whether detection survives a query that only waits; `cpu` adds genuine CPU load, so it should also trip CPU alarms; on Oracle it is also the only pattern that registers as database load. Test a server-side statement limit with `realistic` or `sleep`: `cpu` sets its own limit at 1.1 × `QueryDuration`
5. **Check the Alert Payload**: can the on-call engineer identify the statement from the notification alone? If not, add the statement text and session to the alarm
6. **Add Stop Conditions**: tie a CloudWatch alarm on a business metric to the template so a real customer impact halts the run. An alarm stop runs the same stop path as a manual stop. To test it, set the alarm to ALARM during a run with `aws cloudwatch set-alarm-state --alarm-name <name> --state-value ALARM --state-reason test` ([SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html))
7. **Watch for Timeouts**: if the per-query detail or the query errors show queries ending in an error or as `short`, read the error text: a server-side statement timeout is the usual cause. A limit shorter than `QueryDuration` ends every query early, so the replacements fail too and the run fails; the reported server-side limit at the start of the output tells you which limit it is. Decide whether that limit is the one you want
8. **Implement Safeguards**: a deliberate statement timeout, query-level monitoring independent of CPU, and a documented procedure for identifying and terminating a runaway query

## Import Experiment
You can import the json experiment template into your AWS account via cli or aws cdk. For step by step instructions on how, [click here](https://github.com/aws-samples/fis-template-library-tooling).
