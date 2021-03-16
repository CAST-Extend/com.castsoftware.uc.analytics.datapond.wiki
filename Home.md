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
|6.4.0|Shruthi Ramesh| Major Highlight capabilities included, no changes in AIP setup|


### Whats new in Highlight reporting:
1. Supports full history (starting when enabled, refreshed daily) of:
 * Open-Source Safety (CVEs, Licensing, Scoring) 
 * Cloud Readiness (Blockers, Boosters, Roadblocks, Scoring) 
1. In built functionality added for snapshot incrementor to enable storing history
1. In built functionality added for calculating added/deleted CVEs and license risks
1. In built views for capturing trending data at a portfolio, monthly and application level
1. New (optional) program for capturing timeline details for a a particular component - this program will capture all release and CVE information for the component in the last 6 months.


# Compatibility
## CAST AIP Compatibility
The following gives the list of CAST AIP configurations where the Extension has been implemented: 
CAST AIP Release: 8.1.0 or better

## Other Technology Compatibility
Python version="3.6.4" and above

Postgres ODBC driver (if reporting tool and CAST Postgres are able to communicate with each other but are not residing in the same location)

# Installation Instructions 



We have added a new process to pull the python libraries and make sure they are in place. That should be run first. That is called:DP_LibraryInstall.bat. Psycopg2 and Requests libraries needs to installed using this batch or run command 'pip install requests'.


 

### Step 0:

**0.config.bat** – The first step is to update the config file contains the specific database, port and connection information. This must match your system. If it already exists, it is probably fine. The format has not changed significantly 
 

For Non-postgres users, these commands can be applied using your database utility. Almost all DB come with one for processing batch SQL commands


### Step 1:

Incase of AIP: **1.DataPond-setup.bat** 

Incase of HL : **1.DataPond-Highlight_Setup.bat**

* It is a batch file that reads and processes that file. 
* This should only be run once and is a clean install. \ 
* If you decide to change the schema name ( e.g. create a test db) simply edit the first few lines of the . sql file and it will create it in a new table space. 
* The default is cast_xapp_tools but it can be anything.  This should be located in the \DDL folder created when you unzip
* The below SQL files contains the DDL definitions, separated by a semi-colon.   
   * DataPond-base-tables.SQL - contains datapond table/view definitions for AIP
   * DataPond-Highlight.SQL - contains datapond table/view definitions for Highlight
   * DataPond-AIP_Highlight.sql - contains datapond view definitions for customers who have AIP and HL
   * DataPond-custom.SQL - There are tables/views created that may not be used immediately. They exist for specific client needs. 
   * DataPond-Appmarq.sql - contains datapond table/view definitions for Appmarq

* There are no parameters required although you may want to change the default schema if you have more than one pond. 

### Step 2, 3, 4:

Updates: DataPond gets refreshed by running 3 commands in order.  The first extracts the data from the CAST Databases, the second creates .sql files that will load the data, the 3rd loads the database, and the final job cleans up and installs codeword redaction. 

**2.DataPond-Load.bat**
* This batch runs the restapi and pulls the data using CURL. 
* These produce a combination of .csv and .json files.  
* It also runs one SQL which pulls the quality model and produces a psv file.  These files are all placed in a /inputs directory
* This requires no parameters besides what is located config.bat


**Incase of AIP: 3.DataPond-DataExtract.bat**

**Incase of HL : 2.DataPond-HighlightExtract.bat**

* Reads the files produced by the previous step, and formats them into sql files. 
* These are standard SQL files with commits every 10,000 rows. They may be large. 
* It also accesses the AIP database to perform loops for violations and exclusions where there is no “global” restapi, only by application. 
* The files produced are ANSI Standard SQL. They are not specific to any database. Each command ends with a semi-colon ( ; ) as a delimiter. The files should be processed in a specific order.  
* When complete, you should see a set of files in the inputs directory

 


Incase of AIP: **4.DataPond-sql_load.bat**

Incase of HL : **3.Datapond-Highlight_SQL_Load.bat**

* Loads the database information into the database. 
* Warnings on transaction are normal – We commit without being part of a transaction which causes some database engines to throw a warning. 
* Non-postgres: This step should be replaced by whatever the equivalent utility is in your own database. 
* Steps 2,3,4 should be performed at each load or simply run the DataPond-Refresh.bat – do NOT RUN SETUP again. 
* If there is no sizing implemented, the AEP.SQL table will be blank. If it is implemented, these will be rolled in. 
* Once complete, the main tables will be loaded. 

_Custom Additional program for Highlight_: Reads component list from view highlight_comp_inventory and pulls timeline for last 6 months
4.DataPond_HL_Timeline_extract.bat - Captures component timeline history for last 6 months
5.Datapond-HL_Timeline_SQL_Load.bat - Loads component timeline history for last 6 months
 

**AIP tables:**
1. DataPond_Basedata – contains most of the key metrics on scores, including health factors, LOC, AFP, critical violation and regular violation evolutions for all snapshots
1. DataPond_Violations – contains all of the failed rules, across all of the technologies and all of the applications for latest snapshot. The single largest table in the pond. 
1. DataPond_Exclusions – Contains list of exclusions as reported for all apps
1. DataPond_AP ( Action Plans) - as captured by the application. Usually used for growth comparison. 
1. DataPond_info ( internal use only) – list of application, central schema name,  internal application number and other useful utility information. 
1. Datapond_Organization – All AAD tags
1. Datapond_Patterns – Count of bookmarks for each violation for latest snapshot
1. Version (internal)

**Highlight tables:**
1. Highlight_domains- holds list of all domains
1. Highlight_application - holds list of all applicatins
1. Highlight_domain2app - holds mapping of domains and its respective applications
1. Highlight_comp_hist - Component history table to track components used in the application in snapshots 
1. Highlight_comp_license_hist - The license history for each of the components in the component history table 
1. Highlight_comp_CVE_hist - The CVE history for each of the components in the component history table
1. Highlight_application_scores_hist - holds history of application scores
1. highlight_CVE_counts_hist - The CVE history of added/removed counts
1. highlight_lic_risk_count_hist - - The License history of added/removed counts
1. highlight_comp_timeline - holds component info along with CVE of last 6 months

**_There are also a set of views that make rapid reporting easier:_**

**For AIP:**
1. DataPond_basedata_flat – This view pulls all of the cast metrics and creates a simple, one row per app/snapshot view with most of the 
1. base metrics ( not sizing). This view exists for the clients who have not implemented sizing. 
1. DataPond_complete – combines all of the data into a flat table for reporting. Includes sizing (AEP) and the various metrics. 
   One new subcomponent ( besides the defect density) is a flag for current snapshot so you can easily select ONLY the most recent scans. 
1. Metrics_master – Select only the violations within the CISQ rule set by joining to this table. 


**For Highlight:**
1. Highlight_cve_portfolio_trending - this view will give the trending data for added/deleted CVE at a portfolio level
1. Highlight_risk_portfolio_trending - this view will give the trending data for added/deleted license risk at a portfolio level
1. Highlight_cve_monthly_trending - this view will give the trending data for added/deleted CVE at a monthly level
1. Highlight_risk_monthly_trending - this view will give the trending data for added/deleted CVE at a monthly level
1. Highlight_cve_app_level_trending- this view will give the trending data for added/deleted CVE at application level
1. Highlight_risk_app_level_trending- this view will give the trending data for added/deleted CVE at application level



