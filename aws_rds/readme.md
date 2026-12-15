# AWS RDS + EC2 Practice: MariaDB and a Read Replica

This document records a hands-on AWS exercise: create an Amazon RDS for MariaDB database, connect to it from an EC2 instance, run SQL commands, and create a read replica.

> **Cost and security:** RDS and EC2 can incur charges while they exist. Use a disposable practice environment, keep the database private, never commit passwords or secret values, and delete the resources when finished. Review the current AWS pricing for your region and instance choices.

## What I practiced

- Creating a MariaDB RDS DB instance in **Asia Pacific (Mumbai) (`ap-south-1`)**.
- Connecting to the database from an EC2 instance in the same VPC using the MariaDB/MySQL client.
- Running SQL to list databases and create a database.
- Creating a MariaDB read replica from the primary DB instance.
- Understanding that the primary is for writes and the replica is intended for read workloads.

## Resources shown in the screenshots

| Resource | Value shown |
| --- | --- |
| Primary DB identifier | `database-1` |
| Database engine | MariaDB |
| DB instance class | `db.t3.micro` |
| Availability Zone | `ap-south-1c` |
| Master username | `admin` |
| EC2 instance name | `Database-1` |
| EC2 instance type | `t3.micro` |
| Read replica identifier | `database-replica` |
| SQL-created database | `instagram` |

The replica screenshot captures it in **Creating** state. Wait for AWS to report **Available** before attempting to connect to or test it. Exact options, availability, and pricing can vary by account and region.

## Architecture

```text
Admin workstation
	|
	| SSH / Session Manager
	v
EC2 client (same VPC)
	| TCP 3306, allowed by security group
	+-----------------------> RDS MariaDB primary (database-1)
						  |
						  | asynchronous replication
						  v
					  RDS read replica
```

The EC2 instance is used as a client/jump host. RDS is not installed on EC2; it is a managed database service. Keep the RDS instance private and allow port **3306** only from the EC2 instance's security group.

## Screenshots

### Primary DB instance

The console shows the MariaDB instance and its configuration summary.

![RDS primary instance details](db_instance.png)

### Initial connection credentials

The console displayed the master username and a masked/generated password. Store credentials in a secure password manager or AWS Secrets Manager; do not put them in this README, source control, shell history, or screenshots.

![RDS connection details with password masked](db_instance_credential.png)

### EC2 client instance

This is the EC2 instance used to connect to RDS. Its screenshot contains network identifiers; avoid sharing such details publicly unless you have checked and intentionally redacted them.

![EC2 instance details](ec2_instance.png)

### SQL session

The MariaDB client lists the built-in schemas, then creates the `instagram` database. The first attempt in the screenshot uses invalid syntax (`create databases`); the corrected command uses singular `DATABASE`.

![MariaDB SQL session](sql_cli.png)

### Read replica

The console shows `database-replica` as a replica of `database-1`. The captured state is **Creating**, so it is evidence that creation was started—not that the replica had finished provisioning or had been queried.

![RDS read replica creation status](db_instance_read_replica.png)

## Procedure

### 1. Create the RDS primary

1. In the AWS Console, select **Asia Pacific (Mumbai) (`ap-south-1`)** and open **RDS → Databases → Create database**.
2. Select **MariaDB** and choose a suitable practice template/configuration. Use the smallest eligible instance class for a temporary lab, while checking the current price and free-tier eligibility.
3. Set a DB identifier (shown here as `database-1`), master username, and a strong password. Save the password securely.
4. Place the DB in the VPC where the EC2 client runs. Configure a DB subnet group covering appropriate subnets and keep **Public access** disabled.
5. Configure a VPC security group for the DB. Add an inbound rule for **MySQL/Aurora TCP 3306** whose source is the **EC2 security group ID**—not `0.0.0.0/0` or a broad public CIDR.
6. Create the DB and wait for its status to become **Available**. From the RDS details page, copy the endpoint hostname and port. The endpoint is not the DB identifier.

### 2. Prepare EC2 connectivity

1. Ensure EC2 and RDS are in the same VPC, with routes and network ACLs that allow the connection.
2. In the RDS security group, allow inbound TCP **3306** from the EC2 instance's security group.
3. Ensure the EC2 security group permits outbound traffic to the RDS security group on TCP **3306**. For administrative access to EC2, prefer AWS Systems Manager Session Manager; otherwise restrict SSH to your trusted IP.
4. Connect to EC2, then install or use an available MariaDB/MySQL command-line client. For Amazon Linux, a package name such as `mariadb105` may be available depending on the OS release; consult the package manager for the selected AMI.

### 3. Connect and run SQL

From the EC2 shell, connect with the RDS **endpoint** (replace the placeholder; do not include angle brackets):

```sh
mariadb --host=YOUR-RDS-ENDPOINT --port=3306 --user=admin --password
```

The client prompts for the password. Some installations use the `mysql` client command instead of `mariadb`. Do not put the password directly in the command line.

At the MariaDB prompt, run:

```sql
SHOW DATABASES;
CREATE DATABASE instagram;
SHOW DATABASES;
```

The correct syntax is `CREATE DATABASE instagram;` (singular). `CREATE DATABASES instagram;` produces a SQL syntax error. If the prompt shows an unfinished statement, `\c` clears the current input buffer; it does not exit the client. Use `exit;` or `\q` to quit.

Optionally verify a table and sample row on the **primary**:

```sql
USE instagram;
CREATE TABLE practice_notes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    note VARCHAR(100) NOT NULL
);
INSERT INTO practice_notes (note) VALUES ('Created on the primary');
SELECT * FROM practice_notes;
```

### 4. Create and test the read replica

1. In **RDS → Databases**, select `database-1`, then choose **Actions → Create read replica** (console labels may change).
2. Set the replica identifier to `database-replica`. Choose an appropriate instance class and networking/security-group configuration; keep it private and permit access from the EC2 security group.
3. Create the replica and wait until its status is **Available**. The screenshot records the intermediate **Creating** status.
4. Copy the replica's own endpoint from its details page. Connect to that endpoint from EC2 using the same client and credentials, then run read-only checks:

```sql
SHOW DATABASES;
USE instagram;
SELECT * FROM practice_notes;
```

5. To observe replication, insert another row on the primary and query the replica again after a short delay. RDS MariaDB read replicas replicate asynchronously, so a change may not appear immediately. Check replica status/lag in the RDS console.
6. Treat the replica as a read target. Perform application writes against the primary. Do not expect writes made directly to the replica to replicate back to the primary; replica promotion/failover is a separate operation.

## Troubleshooting notes

| Symptom | Checks |
| --- | --- |
| `ERROR 1064` near `databases` | Use `CREATE DATABASE instagram;`—the command keyword is singular. |
| Connection timeout | Verify endpoint/port, VPC/subnets/routes, network ACLs, and that RDS inbound TCP 3306 allows the EC2 security group. |
| Access denied | Verify username/password and that the client is connecting to the intended DB instance. Reset the master password through RDS if needed. |
| Cannot resolve endpoint | Confirm the DB is Available and use its DNS endpoint, not the DB identifier. Check VPC DNS settings and the EC2 resolver. |
| Database/table not present on replica yet | Confirm replica status is Available, allow time for asynchronous replication, and check replication health/lag. |

Avoid opening database port 3306 to the internet as a troubleshooting shortcut.

## Cleanup

To avoid ongoing charges after the exercise:

1. Delete the read replica first. Skip a final snapshot only if the data is disposable.
2. Delete the primary DB instance after deciding whether a final snapshot is needed. A retained snapshot can also incur storage charges.
3. Stop or terminate the EC2 instance, as appropriate, and release any separately allocated Elastic IP.
4. Remove unused security groups, subnet groups, and other lab-only resources after confirming nothing else depends on them.

## Learning outcome

This lab demonstrates the basic managed-database workflow: provision an RDS instance, connect privately from compute in the VPC, execute SQL, and create a separate replica for read scaling. It also highlights the importance of correct SQL syntax, network-level access control, secure credential handling, replica readiness/lag, and cleanup.
