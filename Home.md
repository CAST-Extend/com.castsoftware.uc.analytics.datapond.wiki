Welcome to the com.castsoftware.uc.analytics.datapond wiki!

# Description
Datapond extracts 90% of customers request from CAST into Postgres. It creates 5 tables in CAST_XAPP_TOOLS and expose to any reporting tool. Simple key structure, minimal duplication, and faster and safer access to portfolio data.

# Release History 
| Version  | Publisher | Description |
| ----- | -------------------- | --------- |
| 1.0.0 | Yun Liu | Initial Version |
| 1.1.0 | Yun Liu | Second official version | 
| 2.0.1 | Yun Liu | Bug fix | 
| 2.2.1 | Shruthi Ramesh | New utilities added | 
| 3.0| Shruthi Ramesh | Dependency on AAR/Drill Removed | 
| 6.1.0| Shruthi Ramesh | Clean up of redundant views and data, Added Highlight and Appmarq reporting | 
| 6.1.1| Shruthi Ramesh | Minor bug fixes | 

# Compatibility
## CAST AIP Compatibility
The following gives the list of CAST AIP configurations where the Extension has been implemented: 
CAST AIP Release: 8.1.0 or better

## Other Technology Compatibility
AAR version=6.5.0
Python version="3.6.4"
Postgres ODBC driver (if reporting tool and CAST Postgres are able to communicate with each other but are not residing in the same location)

# Installation Instructions 
MAKE SURE TO FOLLOW AAR INSTALLATION INSTRUCTION BEFORE INSTALLING DATAPOND
1. Pick the correct DATAPOND installation folder according to your system type (32bit vs 64bit)

2. Install Python using the executable included in the folder. Make sure to go to "Advanced Options" and check the following: 1. "Install for all users" 2. "Add Python to environment variables"

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.analytics.datapond/master/Python.PNG)

3. Edit DATAPOND_INSTALL-{version}\setup_datapond.bat accordingly

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.analytics.datapond/master/datapond_setup.PNG)

4. Run setup_datapond.bat

5. Verify that the "Datapond" folder is present in your AAR location

# Create Datapond in Postgres
1. Run AAR\Datapond\DataPond-Install.bat to create schema and tables in database
2. Run AAR\Datapond\DataPond-Load.bat. If the portfolio has demographic, such as organization defined, enter "Y".
3. Validate by going into cast_xapp_tools and check if data is available in the DataPond tables.