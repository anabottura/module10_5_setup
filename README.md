# Azure Sandbox: Deploy Sakila (Azure SQL) + Connect from VS Code

This guide uses **Azure Cloud Shell (PowerShell)** to deploy an **ARM template** that creates:
- Azure SQL **logical server**
- Azure SQL **database** named `sakila`
- Storage account + Azure Files share (as per your template)

Then it loads the **Sakila schema + sample data** and connects via **VS Code**.

---

## 0) Start the Azure sandbox + open Cloud Shell

1. In the lab/module, click **Activate sandbox**.
2. Open **Cloud Shell** in the Azure Portal.
3. Choose **PowerShell**.

---

## 1) Create the ARM template file in Cloud Shell

Run:

```powershell
cd $HOME
```

Create `sakila-deploy.json` by pasting the code below in CloudShell:

```powershell
@'
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "serverName": {
      "defaultValue": "[concat('sakila', uniqueString(resourceGroup().id))]",
      "type": "String"
    },
    "location": {
      "defaultValue": "[resourceGroup().location]",
      "type": "String"
    },
    "administratorLogin": {
      "defaultValue": "corndeladmin",
      "type": "String"
    },
    "administratorLoginPassword": {
      "defaultValue": "Password01",
      "type": "SecureString"
    },
    "storageAccountName": {
      "defaultValue": "[concat('cloudshell', uniqueString(resourceGroup().id))]",
      "type": "String"
    }
  },
  "variables": {
    "fileShareName": "fileshare"
  },
  "resources": [
    {
      "type": "Microsoft.Sql/servers",
      "apiVersion": "2019-06-01-preview",
      "name": "[parameters('serverName')]",
      "location": "[parameters('location')]",
      "properties": {
        "administratorLogin": "[parameters('administratorLogin')]",
        "administratorLoginPassword": "[parameters('administratorLoginPassword')]",
        "publicNetworkAccess": "Enabled"
      }
    },
    {
      "type": "Microsoft.Sql/servers/firewallRules",
      "apiVersion": "2014-04-01",
      "name": "[format('{0}/AllowAll', parameters('serverName'))]",
      "dependsOn": [
        "[resourceId('Microsoft.Sql/servers', parameters('serverName'))]"
      ],
      "properties": {
        "startIpAddress": "0.0.0.0",
        "endIpAddress": "255.255.255.255"
      }
    },
    {
      "type": "Microsoft.Sql/servers/databases",
      "apiVersion": "2020-11-01-preview",
      "name": "[concat(parameters('serverName'), '/sakila')]",
      "location": "[parameters('location')]",
      "dependsOn": [
        "[resourceId('Microsoft.Sql/servers', parameters('serverName'))]"
      ],
      "properties": {
        "collation": "SQL_Latin1_General_CP1_CI_AS",
        "maxSizeBytes": "2147483648"
      },
      "sku": {
        "name": "S0",
        "tier": "Standard"
      }
    },
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2019-06-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2",
      "properties": {}
    },
    {
      "type": "Microsoft.Storage/storageAccounts/fileServices/shares",
      "apiVersion": "2019-06-01",
      "name": "[concat(parameters('storageAccountName'), '/default/', variables('fileShareName'))]",
      "dependsOn": [
        "[resourceId('Microsoft.Storage/storageAccounts', parameters('storageAccountName'))]"
      ],
      "properties": {
        "shareQuota": 100
      }
    }
  ]
}
'@ | Out-File -FilePath .\sakila-deploy.json -Encoding utf8
```

Optional sanity check:

```powershell
Get-Content .\sakila-deploy.json -First 10
```
Check that the output looks like this:
<img width="810" height="238" alt="image" src="https://github.com/user-attachments/assets/236f1c88-a096-4827-93a8-87fb8823e361" />

---

## 2) Deploy the ARM template into the sandbox resource group

Get the resource group name:

```powershell
$rg = (Get-AzResourceGroup | Select-Object -First 1).ResourceGroupName
$rg
```

Deploy:

```powershell
New-AzResourceGroupDeployment `
  -ResourceGroupName $rg `
  -TemplateFile .\sakila-deploy.json
```

---

## 3) Get the SQL Server hostname (FQDN)

```powershell
$serverFqdn = (Get-AzSqlServer -ResourceGroupName $rg | Select-Object -First 1).FullyQualifiedDomainName
$serverFqdn
```

You’ll use this in VS Code. It will look like:

```
something.database.windows.net
```

---

## 4) Ensure `Invoke-Sqlcmd` is available (Cloud Shell)

Your load script uses `Invoke-Sqlcmd` from the **SqlServer** module.

```powershell
if (-not (Get-Command Invoke-Sqlcmd -ErrorAction SilentlyContinue)) {
  Install-Module -Name SqlServer -Scope CurrentUser -Force
}
Import-Module SqlServer
```

---

## 5) Load Sakila schema + data (idempotent)

This uses the `actor` table as a “canary”:
- If `dbo.actor` doesn’t exist → run schema script
- If `dbo.actor` is empty → run insert-data script
- Otherwise → skip inserts

Create the loader script:

```powershell
@'
# Define the URLs for the SQL schema and data insert files
$SchemaFileUrl = "https://raw.githubusercontent.com/Corndel/sakila/main/sql-server-sakila-db/sql-server-sakila-schema.sql"
$DataInsertFileUrl = "https://raw.githubusercontent.com/Corndel/sakila/main/sql-server-sakila-db/sql-server-sakila-insert-data.sql"

# Credentials
$username = "corndeladmin"
$password = "Password01"

function DoesTableExist {
    param (
        [string]$serverInstanceName,
        [string]$tableName
    )

    $query = "IF EXISTS (SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = 'dbo' AND TABLE_NAME = '$tableName') SELECT 1 ELSE SELECT 0"
    $result = Invoke-Sqlcmd -ServerInstance $serverInstanceName -Database "sakila" -Username $username -Password $password -Query $query
    return ($result -eq 1)
}

function IsTableEmpty {
    param (
        [string]$serverInstanceName,
        [string]$tableName
    )

    $query = "SELECT TOP 1 1 FROM dbo.$tableName"
    $result = Invoke-Sqlcmd -ServerInstance $serverInstanceName -Database "sakila" -Username $username -Password $password -Query $query
    return ($null -eq $result)
}

# Main script execution
Write-Output "Script started at $(Get-Date)"

# Get the only existing resource group
$resourceGroupName = (Get-AzResourceGroup | Select-Object -First 1).ResourceGroupName

# Get the SQL Server instance details
$serverInstanceName = (Get-AzSqlServer -ResourceGroupName $resourceGroupName | Select-Object -First 1).FullyQualifiedDomainName

$tableExists = DoesTableExist -serverInstanceName $serverInstanceName -tableName "actor"

if (-not $tableExists) {
    Write-Output "Table 'actor' does not exist. Running schema script."

    # Download and execute the SQL schema file
    $SchemaFileContent = Invoke-WebRequest -Uri $SchemaFileUrl -UseBasicParsing | Select-Object -ExpandProperty Content
    Invoke-Sqlcmd -ServerInstance $serverInstanceName -Database "sakila" -Username $username -Password $password -Query $SchemaFileContent
}

$tableEmpty = IsTableEmpty -serverInstanceName $serverInstanceName -tableName "actor"

if ($tableEmpty) {
    Write-Output "Table 'actor' is empty. Running data insertion script."

    # Download and execute the SQL data insert file
    $DataInsertFileContent = Invoke-WebRequest -Uri $DataInsertFileUrl -UseBasicParsing | Select-Object -ExpandProperty Content
    Invoke-Sqlcmd -ServerInstance $serverInstanceName -Database "sakila" -Username $username -Password $password -Query $DataInsertFileContent
} else {
    Write-Output "Data already exists in the 'actor' table. Skipping data insertion."
}

Write-Output "Script completed at $(Get-Date)"
'@ | Out-File -FilePath .\load-sakila.ps1 -Encoding utf8
```

Run it:

```powershell
.\load-sakila.ps1
```

Verify quickly:

```powershell
Invoke-Sqlcmd -ServerInstance $serverFqdn -Database "sakila" -Username "corndeladmin" -Password "Password01" `
  -Query "SELECT COUNT(*) AS ActorCount FROM dbo.actor;"
```

---

## 6) Connect from VS Code (mssql extension)

### 6.1 Install the extension
In VS Code:
1. Go to **Extensions**
2. Install **SQL Server (mssql)** by Microsoft

### 6.2 Create a connection
1. Press **Ctrl+Shift+P**
2. Run: **MS SQL: Connect** (or **MS SQL: New Connection**)
3. Enter:

- **Server**: `<yourserver>.database.windows.net`
- **Database**: `sakila`
- **Authentication**: `SQL Login`
- **User**: `corndeladmin`
- **Password**: `Password01`
- **Encrypt**: `Yes`
- **Trust server certificate**: `No`
- **Port** (if asked): `1433`

### 6.3 Open a SQL Query editor
1. Press **Ctrl+Shift+P**
2. Run: **MS SQL: New Query**
3. Select your connection
4. Click inside the new `.sql` tab (so it has focus)

Run:

```sql
SELECT TOP 10 * FROM dbo.actor;
```

> If you see: **“mssql: A SQL editor must have focus …”**  
> you’re not clicked into a `.sql` query tab—click into it, then execute again.

---

## Troubleshooting quick wins

### Deployment fails
- In Cloud Shell, check the deployment errors:

```powershell
Get-AzResourceGroupDeployment -ResourceGroupName $rg | Select-Object -First 1 | Format-List
```

### VS Code can’t connect
- Confirm you copied the **server name** from the **SQL server** resource (not the database).
- Corporate network may block outbound SQL. Try a different network if needed.
- In real environments you’d normally restrict firewall rules rather than allow all IPs.

---

## Safety note (for non-sandbox use)
Your ARM template includes:
- public network access enabled
- a firewall rule allowing **0.0.0.0–255.255.255.255**
- a weak default password

That’s OK for a disposable sandbox/lab, but not recommended for production.

