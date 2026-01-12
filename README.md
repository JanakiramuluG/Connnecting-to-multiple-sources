1. SQL Server (On-Premises)

Required:

Gateway: On-Premises Data Gateway installed and configured.

Credentials: Username and password or Windows authentication account.

Server details: Server name, instance name (if applicable), database name.

Where to get:

Server details from your DBA or server administrator.

Credentials from your database administrator.

Gateway from the Power Platform admin portal (download/install and register).

2. Azure SQL Database

Required:

Server name (e.g., yourserver.database.windows.net)

Database name

Authentication method: SQL login, AAD (Azure Active Directory) login, or Managed Identity

Firewall rules: Ensure your client IP or service IP is allowed

Where to get:

Server & database names from Azure Portal > SQL Databases

SQL login from your DBA

Firewall rules from Azure Portal > SQL Server > Networking

3. Azure Blob Storage

Required:

Storage account name

Container name

Access method:

Storage account key

Shared Access Signature (SAS)

Azure Active Directory (AAD) access

Where to get:

Storage account & container: Azure Portal > Storage Accounts

Keys/SAS: Access keys/SAS tab in Storage Account

AAD access: Azure Active Directory roles/permissions

4. Azure Data Lake Storage Gen2 (ADLS Gen2)

Required:

Account URL (e.g., https://<accountname>.dfs.core.windows.net)

Directory path within the storage

Authentication method:

Access Key

SAS

Azure AD

Where to get:

Account URL & directory: Azure Portal > Storage Accounts > Containers / Data Lake

Access key/SAS: Access keys / SAS tab

Azure AD: Assigned via Azure Active Directory

5. Databricks / Data Lakehouse

Required:

Workspace access: URL of the workspace

Lakehouse endpoint or SQL endpoint

Authentication:

Personal Access Token (PAT)

Username/password or OAuth

Where to get:

Workspace URL: Databricks portal

Endpoint: Databricks workspace > SQL endpoints

Token: User settings > Access Tokens

6. SQL Warehouse / Synapse / Snowflake

Required:

Endpoint / server name

Database / warehouse name

Authentication: SQL login, AAD, or token

Where to get:

From your DBA or cloud portal

Auth details from DBA or security admin

7. SharePoint

Required:

Site URL

Authentication: Organizational login (Azure AD / Microsoft 365 account)

Library / folder path

Where to get:

Site URL from SharePoint site owner

Organizational login is your work account

Path: Navigate to the library/folder

8. Excel / CSV Files

Required:

File path:

Local: requires On-Premises Data Gateway

Network drive: may require gateway

Format details (sheet name for Excel, delimiter for CSV)

Where to get:

File location from file owner

Gateway if accessing local or network files

✅ Summary Table
Source	Required Details	Where to Get / Notes
SQL Server (On-Prem)	Gateway, server/DB, credentials	DBA, admin portal
Azure SQL DB	Server/db, login/auth, firewall	Azure Portal, DBA
Blob Storage	Account, container, key/SAS/AAD	Azure Portal
ADLS Gen2	Account URL, directory, key/SAS/AAD	Azure Portal, AD
Data Lakehouse	Workspace, endpoint, auth token	Databricks portal
SQL Warehouse	Endpoint, DB/Warehouse, auth	DBA, portal
SharePoint	Site URL, library path, org login	SharePoint owner
Excel / CSV	File path, sheet/delimiter, gateway if local	File owner/admin
