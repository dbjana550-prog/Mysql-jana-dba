# MySQL Upgrade SOP: Upgrading from MySQL 8.0.4 to 8.4 in Production

## Introduction
This document outlines the Standard Operating Procedure (SOP) for upgrading MySQL from version 8.0.4 to 8.4 while maintaining master-slave replication with full encryption. It includes compatibility fixes, configuration parameters, and troubleshooting guidelines.

## Pre-upgrade Checklist
- [ ] Backup databases and configuration files.
- [ ] Review changes between MySQL 8.0.4 and 8.4.
- [ ] Test the upgrade in a staging environment.

## Step 1: Upgrade Master Node
1. **Stop MySQL Service**
   - Run the command: `sudo systemctl stop mysql`

2. **Update MySQL Packages**
   - Use your package manager to update to MySQL 8.4. Example for Ubuntu:
     ```bash
     sudo apt-get update
     sudo apt-get install mysql-server=8.4.*
     ```

3. **Start MySQL Service**
   - Run the command: `sudo systemctl start mysql`

4. **Run MySQL Upgrade**
   - Execute: `mysql_upgrade`

5. **Check Compatibility**
   - Review the configuration for deprecated variables and adjust as necessary.

## Step 2: Upgrade Slave Nodes
1. **Stop MySQL Service on Slave**
   - Run the command: `sudo systemctl stop mysql`

2. **Update MySQL Packages on Slave**
   - Similar to the master node, update MySQL.

3. **Start MySQL Service on Slave**
   - Run the command: `sudo systemctl start mysql`

4. **Run MySQL Upgrade on Slave**
   - Execute: `mysql_upgrade`

## Encryption
- Ensure that SSL is configured appropriately for both master and slave servers.
- Verify that encryption parameters are compatible with version 8.4.

## Compatibility Fixes
- Review SQL mode and adjust. MySQL 8.4 may enforce stricter modes.
- Check deprecated parameters in your configuration files.

## Supported Parameters for MySQL 8.4
| Parameter              | Supported | Notes                               |
|------------------------|-----------|-------------------------------------|
| sql_mode               | Yes       | Needs to be checked after upgrade.  |
| innodb_buffer_pool_size| Yes       | Adjust based on available RAM.      |
| ...                    | ...       | [More parameters as per requirement]|

## Unsupported Parameters for MySQL 8.4
| Parameter              | Unsupported | Notes                             |
|------------------------|-------------|-----------------------------------|
| old_parameter          | Yes         | Remove from configuration.         |

## Troubleshooting Guide
- **Issue: MySQL won't start**
  - Check error logs located at `/var/log/mysql/error.log`.
  - Verify that deprecated parameters are removed from the configuration file.
- **Issue: Replication lag occurs**
  - Check network latency and replicate configuration.
- **Contact Support** if issues persist.

## Conclusion
This SOP provides a complete guide to upgrading MySQL in a production environment while ensuring data integrity and availability. Always perform upgrades during maintenance windows to minimize impact on users.

## Version Control
- **Document Version:** 1.0
- **Prepared By:** dbjana550-prog
- **Date Prepared:** 2026-02-16 19:41:16
