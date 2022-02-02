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
| 6.4.0| Shruthi Ramesh | Major Highlight capabilities included, no changes in AIP setup|
| 6.5.0| Shruthi Ramesh | Included new table to capture thirdparty library folder path location|
| 6.5.1| Shruthi Ramesh | Bug fix to handle scenario where component version is not available|
| 6.5.2| Shruthi Ramesh | Included new table to capture whitelist/blacklist components if any |
| 6.5.3| Shruthi Ramesh | Included 2 new columns in highlight_application table to capture cloud containerization blockers and roadblocks score |
| 6.5.4| Shruthi Ramesh | Minor bug fixes | 
| 6.5.4| Shruthi Ramesh | Minor bug fixes | 
| 7.0.0| Shruthi Ramesh | Removed datapond for AIP , datapond will not exist only for Highlight reporting| 
| 7.0.1| Shruthi Ramesh | Included datapond(for AIP) to datamart transition document| 

### Datapond for AIP deprecated as of version 7.0.0
Users can transition to Datamart by following steps in document 'Datapond(AIP) to Datamart.docx' available in datapond folder

### Whats new in Highlight reporting:
1. Supports full history (starting when enabled, refreshed daily) of:
   * Open-Source Safety (CVEs, Licensing, Scoring) 
   * Cloud Readiness (Blockers, Boosters, Roadblocks, Scoring) 
1. In built functionality added for snapshot incrementor to enable storing history
1. In built functionality added for calculating added/deleted CVEs and license risks
1. In built views for capturing trending data at a portfolio, monthly and application level
1. New (optional) program for capturing timeline details for a a particular component - this program will capture any releases and CVE information in the last 6 months for the components available in the portfolio 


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
* This should only be run once and is a clean install.
* If you decide to change the schema name ( e.g. create a test db) simply edit the first few lines of the . sql file and it will create it in a new table space. 
* The default is cast_xapp_tools but it can be anything.  This should be located in the \DDL folder created when you unzip
* The below SQL files contains the DDL definitions, separated by a semi-colon.   
   * _DataPond-base-tables.SQL_ - contains datapond table/view definitions for AIP
   * _DataPond-Highlight.SQL_- contains datapond table/view definitions for Highlight
   * _DataPond-AIP_Highlight.sql_ - contains datapond view definitions for customers who have AIP and HL
   * _DataPond-custom.SQL_ - There are tables/views created that may not be used immediately. They exist for specific client needs. 
   * _DataPond-Appmarq.sql_ - contains datapond table/view definitions for Appmarq

* There are no parameters required although you may want to change the default schema if you have more than one pond. 

### Step 2, 3, 4:

Updates: DataPond gets refreshed by running 3 commands in order.  The first extracts the data from the CAST Databases, the second creates .sql files that will load the data, the 3rd loads the database, and the final job cleans up and installs codeword redaction. 

**2.DataPond-Load.bat**
* This batch runs the restapi and pulls the data using CURL. 
* These produce a combination of .csv and .json files.  
* It also runs one SQL which pulls the quality model and produces a psv file.  These files are all placed in a /inputs directory
* This requires no parameters besides what is located config.bat


Incase of AIP: **3.DataPond-DataExtract.bat**

Incase of HL : **2.DataPond-HighlightExtract.bat**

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

**_Custom Additional program for Highlight_:** Reads component list from view highlight_comp_inventory and pulls timeline for last 6 months

**4.DataPond_HL_Timeline_extract.bat** - this program will capture any releases and CVE information in the last 6 months for the components available in the portfolio 

**5.Datapond-HL_Timeline_SQL_Load.bat** - this program will Load the component timeline information into the table
 

**AIP tables:**
1. _DataPond_Basedata_ – contains most of the key metrics on scores, including health factors, LOC, AFP, critical violation and regular violation evolutions for all snapshots
1. _DataPond_Violations_ – contains all of the failed rules, across all of the technologies and all of the applications for latest snapshot. The single largest table in the pond. 
1. _DataPond_Exclusions_ – Contains list of exclusions as reported for all apps
1. _DataPond_AP_ ( Action Plans) - as captured by the application. Usually used for growth comparison. 
1. _DataPond_info_ ( internal use only) – list of application, central schema name,  internal application number and other useful utility information. 
1. _Datapond_Organization_ – All AAD tags
1. _Datapond_Patterns_ – Count of bookmarks for each violation for latest snapshot
1. _Version_(internal)

**Highlight tables:**
1. _Highlight_domains_- holds list of all domains
1. _Highlight_application_ - holds list of all applicatins
1. _Highlight_domain2app_ - holds mapping of domains and its respective applications
1. _Highlight_comp_hist_ - Component history table to track components used in the application  
1. _Highlight_comp_license_hist_ - The license history for each of the components in the component history table 
1. _Highlight_comp_CVE_hist_ - The CVE history for each of the components in the component history table
1. _Highlight_application_scores_hist_ - holds history of application scores
1. _Highlight_CVE_counts_hist_ - The CVE history of added/removed counts
1. _Highlight_lic_risk_count_hist_ - - The License history of added/removed counts
1. _Highlight_comp_timeline_ - holds component info along with CVE of last 6 months
1. _Highlight_comp_path_ - holds component path information
1. _Highlight_white_black_list_ - holds components which is whitelisted or blacklisted

**_There are also a set of views that make rapid reporting easier:_**

**For AIP:**
1. _DataPond_basedata_flat_ – This view pulls all of the cast metrics and creates a simple, one row per app/snapshot view with most of the 
base metrics ( not sizing). This view exists for the clients who have not implemented sizing. 
1. _DataPond_complete_ – combines all of the data into a flat table for reporting. Includes sizing (AEP) and the various metrics. 
   One new subcomponent ( besides the defect density) is a flag for current snapshot so you can easily select ONLY the most recent scans. 
1. _Metrics_master_ – Select only the violations within the CISQ rule set by joining to this table. 


**For Highlight:**
-- applicable only if there is more than 1 snapshot --
1. _Highlight_cve_portfolio_trending_ - this view will give the trending data for added/deleted CVE at a portfolio level
1. _Highlight_risk_portfolio_trending_ - this view will give the trending data for added/deleted license risk at a portfolio level
1. _Highlight_cve_monthly_trending_ - this view will give the trending data for added/deleted CVE at a monthly level
1. _Highlight_risk_monthly_trending_ - this view will give the trending data for added/deleted CVE at a monthly level
1. _Highlight_cve_app_level_trending_- this view will give the trending data for added/deleted CVE at application level
1. _Highlight_risk_app_level_trending_- this view will give the trending data for added/deleted CVE at application level


## Data-Dictionary:

### Highlight_Domain
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|domain_id|Integer|Id's of Parent/root domain and all sub-domains|
|domain_name|Text|List of Domain names corresponding to Domain Id|
|company_id|Integer|Parent Domain Id|
|company_name|Text|Parent Domain Name|
|master_id|Integer|Master Id|
|appcount|Integer|Number of applications per domain|

### Highlight_Application
note: highlight_application_scores_hist also has same definition with an additional column for snapshot incrementor

|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|Appid|Integer|Application ID|
|Appname|Text|Application Name|
|Snapshotlabel|Text|snapshotlabel|
|Snapshot_date|Date|snapshot_date|
|Softwareagility|numeric|softwareagility Score|
|Softwareelegance|numeric|softwareelegance Score|
|Softwareresiliency|numeric|softwareresiliency Score|
|Open_source_safety|numeric|Open_source_safety Score|
|Businessimpact|Integer|Businessimpact Score|
|Roarindex|numeric|Roarindex Score|
|Backfiredfp|Integer|backfiredfp Score|
|Technicaldebt|numeric|technicaldebt Score|
|Maintenancerecordedfte|numeric|maintenancerecordedfte Score|
|Maintenancerecommendedfte|numeric|maintenancerecommendedfte Score|
|Total_ftes|numeric|total_ftes per application|
|Cloudready|numeric|cloudready Score|
|Cloudreadyscan|numeric|cloudreadyscan Score|
|Boosters|numeric|number of boosters per application|
|Blockers|numeric|number of blockers per application|
|Roadblocks|Integer|number of roadblocks per application|
|Totallinesofcode|Integer|Lines of code of application|
|Totalfiles|Integer|totalfiles|
|Totalthirdparty|Integer|Count of totalthirdparty|
|Extractthirdparty|Integer|extractthirdparty|
|total_container_blockers|Integer|total_container_blockers|
|total_container_roadblocks|Integer|total_container_roadblocks|


### highlight_domain2app
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
domain_id|integer|Domain Id|
appid|integer|Application to Domain mapping|

### highlight_comp_hist
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|appid|Integer|Application Id|
|snapshot_id|Integer|Snapshot Id|
|snapshot_label|Text|snapshot_label|
|snapshot_date|Date|snapshot_date|
|comp_id_num|Integer|Id number of the thirdparty component|
|comp_id|Text|Id Name of the thirdparty component|
|comp_name|Text|Component Name|
|version_id|Text|Component Version used in the application|
|release_date|Date|Release date of the component version used in the application|
|last_version_id|Text|Last available version of component |
|last_release_date|Date|Release Date of Last available version of component |
|languages|Text|Technology of the component|
|origin|Text|Origin of component if it was detected as part of scan or dependency|
|num_versions_last_12_mos|Integer|Number of versions released in last 12 months|
|num_loc|Integer|num_loc|
|num_files|Integer|num_files|


### highlight_comp_license_hist
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|appid|integer|Application ID|
|snapshot_id|smallint|snapshot_id|
|snapshot_date|Date|snapshot_date|
|comp_id_num|integer|Id number of the thirdparty component|
|license_id|integer|Id of the License used by the component|
|license_name|Text|License used by the component|
|license_risk|Text|Risk of the license categorized as "high","medium","low","undefined"|


### highlight_cve
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|appid|Integer|Application ID|
|lib_name|Text|Component Name|
|component|Text|Component Name|
|cve_vendor|Text|cve_vendor|
|cve_product|Text|cve_product|
|cve_version|Text|cve_version|
|cve_name|Text|cve_name|
|cve_link|Text|cve_link|
|description|Text|description|
|cweid|Text|cweid|
|cwelabel|Text|cwelabel|
|criticality|Text|criticality|
|cpe|Text|cpe|
|is_new|boolean|is_new|

### highlight_cve_counts_hist

|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|appid|integer|Application Id|
|snapshot_id|Integer|snapshot_id|
|snapshot_date|Date|snapshot_date|
|comp_id_num|integer|Id number of the thirdparty component|
|vendor|Text|CVE vendor|
|product|Text|CVE product|
|version_id|Text|Component version id|
|added_crit_cve_count|Integer|Number of critical CVE added|
|added_high_cve_count|Integer|Number of high CVE added|
|added_med_cve_count|Integer|Number of medium CVE added|
|added_low_cve_count|Integer|Number of low CVE added|
|removed_crit_cve_count|Integer|Number of critical CVE removed|
|removed_high_cve_count|Integer|Number of high CVE removed|
|removed_med_cve_count|Integer|Number of medium CVE removed|
|removed_low_cve_count|Integer|Number of low CVE removed|

### highlight_cve_counts
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
domain_id|integer|Domain id
critical_cves|integer|Total Number of critical CVEs per domain|
high_cves|integer|Total Number of High CVEs per domain|
medium_cves|integer|Total Number of Medium CVEs per domain|
low_cves|integer|Total Number of Low CVEs per domain|

### Highlight_comp_path
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|appid|integer|Application id|
|comp_id_num|integer|Id number of the thirdparty component|
|comp_name|Text|Thirdparty component name|
|version_id|Text|Component version|
|release_date|Date|Release date of component|
|localfilepath|Text|Local path of file where the thirdparty component was detected|
|componentfilepath|Text|File of file where the thirdparty component was detected|

### highlight_white_black_list
|COLUMN| TYPE| DESCRIPTION|
|------|-----|------------|
|id|integer|internal reference id|
|comp_name|Text|Thirdparty component name|
|classification|Text|Provides classification of component if it is Whitelist or blacklist|
