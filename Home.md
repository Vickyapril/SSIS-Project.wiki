We use SSIS a tool vastly used in Business Intelligence projects to create data flows. Starting from the source files, the model of Data warehouse (DWH) will be deployed with previous steps STA (Staging) and ODS (Operational Data Store). 
Create a datawarehouse (DWH) using two spreadsheets: 

1.Crimes_Delits_France_depuis_1996
2.Mapping départements

**# Design Overview** 
5.1 Design Approach  A single SSIS Solution: BI_IS_Project  A single Database: BI_CrimesInFrance  A DataSource repository in the root of C: drive for the Excel and CSV files  An initial SSIS package to initialize environment and database, plus utility packages to run all packages according to their dependencies  All imported record have a RecordCreatedDate field to track initial import date 
5.2 Limitations / Potential improvements  No historical retention in DWH: data is fully reloaded for both facts and dimension in DWH by default for sake of simplicity.  Limited Technical/Functional validation rejects 
5.3 Requirements  In order to import Excel data and depending on what is installed in your environment, you may need to install either the 32-bit or 64-bit version of Microsoft Access Database Engine 2010 or 2016 (DatabaseEngine.exe or AccessDatabaseEngine_X64.exe)  Microsoft Access Database Engine 2016 Redistributable   Microsoft Access Database Engine 2010 Redistributable  
Note: Running the solution in release mode has not been tested and may require to have 32-bit version of SSIS Runtime installed 
5.4 Usage Configuration 
Update the GitSourceDir project parameter to match with your configuration. 
Packages Execution 
Package Description _Project_InitEnv Execute this package to create the proper folder/file structure on your machine as well as database and tables. It should be executed only once. _Project_RunSTA Execute this package to run both the Excel & CSV imports into STA _Project_RunODS Execute this package to run all packages in ODS according to their dependencies _Project_RunDWH Execute this package to run all packages in DWH according to their dependencies 
 