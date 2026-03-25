## Overview

The **CUBRID DBeaver External Plugin** provides additional tools to extend DBeaver functionality for CUBRID databases.

After installing the plugin, the following features become available:

* Export table definitions to Excel
* Export data using LoadDB format
* Import CUBRID connections from CM/CA

## Plugin Installation
1. Open DBeaver.
2. Go to Help → Install New Software....
3. Click Add... and enter the plugin update site URL: https://cam.buabu.duckdns.org/cam/
4. Select the desired CUBRID features from the list.
5. Click Next and follow the prompts to complete the installation.
6. Restart DBeaver
After installation, all features are available directly in the UI.

## Export Excel Feature
<img width="602" height="302" alt="Screenshot 2026-03-25 at 14 15 50" src="https://github.com/user-attachments/assets/45bc051d-0280-400e-93e1-4fe093a46f72" />

### Overview
Export CUBRID table definitions to an Excel file.

### How to Access
1. Open DBeaver
2. In Database Navigator, right-click a connected CUBRID database
3. Click Exporting Table Definitions to Excel

### Workflow
1. Export dialog appears
2. Configure export options (location, file name, etc.)
3. Click Export

### Result
Table definitions are exported to an Excel file.

## Export LoadDB Feature
<img width="679" height="411" alt="Screenshot 2026-03-25 at 14 16 20" src="https://github.com/user-attachments/assets/1f33f9d1-2842-40e6-a344-1527f45acd1b" />

### Overview
Export database data using CUBRID UnloadDB format.

### How to Access
You can access this feature in multiple ways:

**Option 1**
1. Right-click a CUBRID database
2. Select Export LoadDB option

**Option 2**
1. Expand CUBRID database
2. Right-click Schemas
3. Select Export LoadDB option

**Option 3**
1. Expand CUBRID database
2. Expand Schemas Folder
3. Right-click a specific schema
4. Select Export LoadDB option

### Workflow
1. Export LoadDB Wizard opens
2. Configure objects to export, location, file charset and etc.
3. Start export

### Result
Data is exported in LoadDB format, ready for use in another CUBRID environment.

## Import Connection Plugin
<img width="660" height="381" alt="Screenshot 2026-03-25 at 14 16 42" src="https://github.com/user-attachments/assets/13df33bd-a8ee-42ce-957a-072c206651c4" />

### Overview
Import CUBRID connection settings from CUBRID Manager (CM) or CUBRID Admin (CA).

### Supported Format
`.prefs`

### How to Access

**Option 1**
1. Go to File
2. Select Import
3. Select CUBRID
4. Choose Import CUBRID Connection

**Option 2**
1. Click dropdown next to Add Database Connection on the top left
2. Choose Import CUBRID Connection

**Option 3**
1. Right-click empty area in Database Navigator
2. Choose Import CUBRID Connection

**Option 4**
1. Right-click a CUBRID database
2. Choose Import CUBRID Connection

### Workflow
1. Open Import Connection Wizard
2. Upload .prefs file
3. Click Next
4. Select connections to import

### Result
Selected connections appear in the Database Navigator and are ready to use.