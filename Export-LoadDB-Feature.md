### Overview
This feature allows users to export CUBRID database structures and data into the native LoadDB format directly from DBeaver. This is ideal for migrating data or creating backups that can be re-imported into other CUBRID environments.

### How to Access
There are multiple ways to initiate the export process:

<img width="435" height="412" alt="screenshot 1" src="https://github.com/user-attachments/assets/56079ca1-d397-49c8-b8fd-ec5ba106b6f5" />

* **Option 1 (Full Database)**: Right-click a connected CUBRID database and select `Export to LoadDB`.

* **Option 2 (Schemas Folder)**: Right-click the Schemas folder, and select `Export to LoadDB`.

* **Option 3 (Specific Schema)**: Right-click a specific schema, and select `Export to LoadDB`.

   _(This option only exports tables belonging to the selected schema)_

### Workflow

#### 1. Table Selection

Once the menu item is selected, the `Export to loadDB` wizard appears, select the specific tables you wish to export. You can also use the `Select All` checkbox to export all tables. Then click `Next` button to proceed.

<img width="682" height="414" alt="screenshot 2" src="https://github.com/user-attachments/assets/1c9c516c-3fc6-4337-86c9-c7e0da6387cd" />

#### 2. Configuration & Export Options

<img width="682" height="415" alt="screenshot 3" src="https://github.com/user-attachments/assets/e32a173d-cbf6-4052-9250-9107d36500a2" />

In the configuration screen, define how you want your data exported:
* Export Options: Choose to include Schema, Indexes, Triggers, or Data (all are selected by default).
* Export Location: Specify the destination directory for the generated files.
* Data Options:
  * Charset: Change the file character encoding if necessary.
  * Split Schema File: If enabled, this splits the schema into separate files for table classes and view classes.
  * Auto-increment: Option to use current auto-increment values in the export.



#### 3. Confirmation & Execution
Review your settings on the Confirmation screen. If everything is correct, click `Finish` button. The export runs as a background task.

<img width="680" height="414" alt="screenshot 4" src="https://github.com/user-attachments/assets/d75f00c9-a2f0-4396-9691-5ff3a93d388b" />


### Result
The data is now exported in LoadDB format at the specified location, formatted and ready for deployment in another CUBRID environment.
