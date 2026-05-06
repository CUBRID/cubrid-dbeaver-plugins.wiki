### Overview
This feature enables the seamless migration of connection settings from **CUBRID Manager (CM)** or **CUBRID Admin (CA)** into DBeaver.

By importing existing configuration files, users can avoid manual setup. The imported connections are automatically configured and appear immediately in the `Database Navigator`.

### Supported Format
File extension: `.prefs`

### How to Access

**Option 1:** Go to `File` > `Import`, expand the `CUBRID` folder, and select `Import Connection`.

<img width="351" height="400" alt="screenshot 1" src="https://github.com/user-attachments/assets/02a50cbe-7cd9-485d-8b8a-2b9e5ebe56f9" />
<img width="490" height="400" alt="screenshot 2" src="https://github.com/user-attachments/assets/1fcfe133-311d-4cac-8391-2813aad70a95" />

**Option 2**: Click the dropdown arrow next to the `Add Database Connection` icon in the top toolbar and select `Import CUBRID Connection`.

<img width="445" height="294" alt="screenshot 3" src="https://github.com/user-attachments/assets/07d42fa0-6b3e-4409-a25f-1c309a470bf2" />
<img width="295" height="294" alt="screenshot 4" src="https://github.com/user-attachments/assets/45464fb7-a9d7-48b5-8ef3-ddf7f44067ef" />

**Option 3**: Right-click any **empty space** within the `Database Navigator`.

<img width="388" height="400" alt="screenshot 5" src="https://github.com/user-attachments/assets/1909753f-10e0-4483-a0b8-64ce30d31772" />

**Option 4**: Right-click an **existing CUBRID connection** already in your list.

<img width="455" height="400" alt="screenshot 6" src="https://github.com/user-attachments/assets/aa3103b6-16e8-47f7-9f36-668318491f0a" />

### Workflow

1. Launch the Wizard: Use any of the access methods above to open the `Import CUBRID Connection` wizard.
2. Upload Configuration: Click the `Browse...` button to select your `.prefs` file. Then click `Next` button.
    - CA/CM AdminMode prefs File : $WORKSPACE/.metadata/org.eclipse.core.runtime/com.cubrid.cubridmanager.ui.prefs
    - CM QueryMode prefs file : $WORKSPACE/.metadata/org.eclipse.core.runtime/com.cubrid.cubridquery.ui.prefs

<img width="681" height="382" alt="screenshot 7" src="https://github.com/user-attachments/assets/909e5ac2-1ed4-43ba-9883-4fa107f6ff38" />

3. Select Connections: The wizard will display a list of all database connections stored within it.
4. Choose Databases: Tick the checkboxes for the specific connections you wish to import into DBeaver.
5. Finalize: Click the `Finish` button to complete the process.

<img width="681" height="383" alt="screenshot 8" src="https://github.com/user-attachments/assets/312a4d2a-9977-40a3-94fd-784ef18b5a68" />

### Result

The selected connections will now appear in your Database Navigator. All host, port, and user settings are preserved, making them ready for immediate use.

<img width="439" height="373" alt="screenshot 9" src="https://github.com/user-attachments/assets/6b6e1089-2a4d-4f66-9b40-29034d6436f3" />

**Password Security**: For security reasons, passwords are not imported. You will be prompted to enter your password the first time you connect to an imported database.
