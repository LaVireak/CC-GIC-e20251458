# Midterm Practical Exam — Variant 5 (Private RDS MySQL & Snapshot DR)

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Date completed:** 2026-12-03

## 1. Custom VPC, Subnets & DB Subnet Group
![rds-vpc subnets and DB subnet group](images/01-vpc-subnets-group.png)

## 2. Security Group Chaining (`db-sg`)
![db-sg allowing 3306 from client-sg only](images/02-db-sg-chaining.png)

## 3. Private Primary RDS Instance (`midterm-db`)
![midterm-db private connectivity and security](images/03-rds-primary-private.png)

## 4. Primary Data Creation (`SELECT * FROM students`)
![MySQL insert and select on midterm-db](images/04-mysql-insert-verify.png)

## 5. Manual DB Snapshot & Simulated Data Loss
![midterm-db-snap available](images/05-rds-snapshot-available.png)
![DROP TABLE and empty SHOW TABLES](images/06-drop-table-empty.png)

## 6. Snapshot Restore & Recovered Data Proof
![restored-db available and private](images/07-rds-restored-available.png)
![SELECT * FROM students on restored-db](images/08-mysql-recovered-rows.png)

## Notes

- `restored-db` was restored from `midterm-db-snap` into `rds-vpc` with the subnet group `midterm-db-subnets` and the security group `db-sg`. It got its own endpoint, and `SELECT * FROM students;` returned both rows, including my Student ID and name.
- The console shows **Encryption: Enabled** on `restored-db`. I did not turn encryption off when I created `midterm-db`, and the restored instance kept that setting.

## Clean-Up Confirmation
- [x] `midterm-db`, `restored-db`, `midterm-db-snap`, `midterm-db-subnets`, `rds-client`, `db-sg`, `client-sg`, `rds-igw`, and `rds-vpc` deleted.
