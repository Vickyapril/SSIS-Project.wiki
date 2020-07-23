We use SSIS a tool vastly used in Business Intelligence projects to create data flows. Starting from the source files, the model of Data warehouse (DWH) will be deployed with previous steps STA (Staging) and ODS (Operational Data Store). 
Create a datawarehouse (DWH) using two spreadsheets: 

1.Crimes_Delits_France_depuis_1996

2.Mapping départements

 

 Design Approach 

* A single SSIS Solution: BI_IS_Project 
* A single Database: BI_CrimesInFrance 
* A DataSource repository in the root of C: drive for the Excel and CSV files 
* An initial SSIS package to initialize environment and database, plus utility packages to run all packages according to their dependencies 
* All imported record have a RecordCreatedDate field to track initial import date.

Limitations / Potential improvements

* No historical retention in DWH: data is fully reloaded for both facts and dimension in DWH by default for sake of simplicity.

* Limited Technical/Functional validation rejects.

Requirements 

* In order to import Excel data and depending on what is installed in your environment, you may need to install either the 32-bit or 64-bit version of Microsoft Access Database Engine 2010 or 2016 (DatabaseEngine.exe or AccessDatabaseEngine_X64.exe)

* Microsoft Access Database Engine 2016 Redistributable 
* Microsoft Access Database Engine 2010 Redistributable  

Note: Running the solution in release mode has not been tested and may require to have 32-bit version of SSIS Runtime installed 


DATA FLOW



![Dataflow](https://user-images.githubusercontent.com/50442839/88275753-30196c80-ccde-11ea-9098-25f2e0b9f49f.png)


DATA SCHEMA


![Dataschema](https://user-images.githubusercontent.com/50442839/88276073-bb92fd80-ccde-11ea-942b-f081282a0b24.png)





