# Script Overview

The preimport script reads a Kabel workbook, an Excel file containing the cable types and cables for a particular subsystem, performs validation, and creates an output Excel file intended to be used as input to the CDB web portal's import mechanism.  It supports four CDB "domains" including source, cable catalog/type, cable design, and cable inventory.

# Workflow

The script is run for a single domain and subsystem at a time, so the workflow for processing a particular subsystem looks like this:
* run preimport script for Sources (only necessary if cable types on CableSpecs tab include values in manufacturer column)
* manually import group.Source.xlsx file to CDB Sources from portal
* run preimport script for Cable Types on CableSpecs tab
* manually import group.CableType.xlsx to CDB
* run preimport script for Cable Designs on Cables tab
* manually import group.CableDesign.xlsx to CDB
* run preimport script for Cable Inventory for cables listed on Cables tab (still under development)
* manually import group.CableInventory.xlsx to CDB

# File locations

The preimport script is called preImport.py, and lives in the following directory of the CDB installation: "tools/developer_tools/utilities/cable_import/".  In the github repository, it is found here: https://github.com/AdvancedPhotonSource/ComponentDB/tree/master/tools/developer_tools/utilities/cable_import

The latest input workbook files are maintained in Box at the following location:
https://anl.app.box.com/folder/93474654693?s=ss5xelagosenuzs5ttaaai752a1u2tdd

# Running Script

To run the script, [create a pycharm project](https://github.com/AdvancedPhotonSource/ComponentDB/wiki/setting-up-pycharm-project-for-preimport-script) or set up a conda environment with the requisite dependencies.

# Command Line Parameters

A sample command line looks like the following:

preImport.py --configDir ./configDir --type CableType --groupId IT --deploymentName LOCAL

## required parameters

The "configDir", "type", "groupId", and "deploymentName" command line parameters control the operation of the preimport script. 
* --configDir - Parameter points to the directory containing the script's configuration files.  See "Configuration Files", below, for more information.
* --type - Parameter specifies whether we are importing Source, CableType, CableDesign, or CableInventory objects, and controls the execution of the script accordingly.
* --groupId - Determines the config file to open in the specified configDir, which specifies details such as input Excel file and processing options.  The groupId has no meaning, other than to identify the correct config file.  See "Configuration Files", below, for more information.

## optional parameters

* --deploymentName - Specifies the CDB system to use for API processing.  The value for this parameter must map to a section in the cdb-deployment-info.conf file, discussed below.  In lieu of (or in addition to) this parameter, the url, user, and password may be specified explicitly as discussed below.  Explicit command-line values for those parameters override config file values if both options are used.
* --cdbUrl - URL for the CDB system, e.g., "http://kabelbox.aps.anl.gov:8080/cdb".
* --cdbUser - CDB user, e.g., "nda".
* --cdbPassword - CDB password for specified user, e.g., "Ch@ngeMe".

# Configuration Files

The script configuration files live in the directory specified in the "configDir" command line parameter.

## preimport.conf

Contains options for each supported domain/type. It includes a [DEFAULT] section whose options apply to all types.  There is also a section for each type e.g., [CableDesign] that has options specific to that type.  The file contains a section for each supported value of the "type" command line parameter.  Values specified in the section for a specific type override the default values.  It is anticipated that this file will not change often.  

Here is a sample "preimport.conf" file:
```
[DEFAULT]
inputDir = ./inputDir
outputDir = ./outputDir
projectId = #APS-U Production
ownerUserId = #cdb
ownerGroupId = #APSU_CABLE_CONFIG

[Source]
sheetNumber = 3

[CableType]
sheetNumber = 3

[CableDesign]
sheetNumber = 1
mdRoot = APS-U Facility Design - May 2022
```

* inputDir - directory containing input Excel workbook files
* outputDir - directory in which to write output files
* projectId - default CDB project id for each item
* ownerUserId - default cdb owner user id for each item
* ownerGroupId - default cdb owner group id for each item
* sheetNumber - for all types of items, the workbook sheet that will be read by the script (3 for cable types and source, 1 for cable design items)
* mdRoot - root of the CDB machine item hierarchy where cable endpoint items are located
 
## group configuration files

Running the script with "groupId = IT" means we look for the file "IT.conf" in the configDir.  That file specifies the inputExcelFile, which is the workbook file to open.  The group options file also includes a section for each import type, that specifies things like the start/end data rows of the corresponding sheet for that type.  The group config files like IT.conf can be renamed if you don't like the naming convention, it is just a symbolic name for the corresponding excel file and settings for reading that file.  The only requirement is that there is a file for each "groupId" command line parameter value.  

When a new workbook file is generated, you create a new group.conf file for it.  Or if an existing xlsx file is updated, you need to update the corresponding start/end data rows in the existing group.conf file.  The thinking is that the preimport.conf file should be fairly static, where as the group.conf files will change as the data changes.

Here is a sample file group config file, "IT.conf":
```
[DEFAULT]
inputExcelFile = MBA Kabel Information_Tech.xlsx
techSystemId = #IT
validateOnly = False
ignoreExisting = False

[Source]
headerRow = 80
firstDataRow = 81
lastDataRow = 101

[CableType]
headerRow = 80
firstDataRow = 81
lastDataRow = 101
excelCableTypeRangeName = Information_Tech

[CableDesign]
headerRow = 19
firstDataRow = 20
lastDataRow = 70
ignorePortColumns = True
```

* inputExcelFile - Excel workbook file containing the group's cable types and cables
* techSystemId - default CDB tech system identifier for each item
* validateOnly - if True, runs the script in a mode to validate the spreadsheet contents only, doesn't invoke any CDB API's to retrieve data
* ignoreExisting - if True, runs the script in a mode that ignores existing items with the same ID in CDB, and only generates rows in the output spreadsheet for new items.  This mode should not be used in production, but is probably more appropriate for working with a test system.
* headerRow - for each data type, specifies the header row number in the input Excel file
* firstDataRow - for each data type, specifies the first data row number in the input Excel file
* lastDataRow - for each data type, specifies the last data row number in the input Excel file
* excelCableTypeRangeName - for type=CableType, specifies the Excel named range to use for validating ownership of cable types for a particular technical system
* ignorePortColumns - for type=CableDesign, specifies that values in the "from port" and "to port" columns of the kabel workbook's Cables tab should be ignored.  This option is provided for use on a test system where the device ports may not yet be defined in CDB, but the port names are specified in the kabel workbook.  Not for use in production.


## cdb-deployment-info.conf

Maps a symbolic name for each deployment to url/user/password settings for that deployment.  So if we specify "--deploymentName KABELBOX" on the command line, the script looks for a section [KABELBOX] in the deployment config file and uses the specified url/user/password.  There is a [DEFAULT] section that applies to all deployments.  If you want to explicitly specify a cdb url/user/password (or override what's in the deployment config file), you can specify cdbUrl, cdbUser, and cdbPassword on the command line.

Here is a sample deployment info file, "cdb-deployment-info.conf":
```
[DEFAULT]
cdbUser = cdb
cdbPassword = cdb

[KABELBOX]
cdbUrl = http://kabelbox.aps.anl.gov:8080/cdb

[LOCAL]
cdbUrl = http://localhost:8080/cdb
```

* cdbUrl - the URL for the CDB system to connect to
* cdbUser - CDB userid to use for connection
* cdbPassword - CDB password to use for connection

# Script Outputs

Files created by the script are written to the directory specified by the "outputDir" resource in preimport.conf.  Depending on processing options and issues detected, one or more of the following files are generated by the script (the names assume that we ran the script with command line options "--type CableDesign --groupId IT"):
* IT.CableDesign.xlsx - This is the primary output of the script, an Excel file formatted for import to CDB using the cable design domain's "import" mechanism
* IT.CableDesign.validation.xlsx - If the script is run in validateOnly mode (specified in IT.conf), or if the script detects validation errors, this Excel file contains a summary of validation errors ordered by input spreadsheet row number.
* IT.CableDesign.debug.xlsx - Each domain supported by the script includes details about processing, such as listing names from the input spreadsheet that duplicate existing CDB items.  This Excel file contains a detailed column for each category tracked for the domain.
* IT.CableDesign.log - a detailed log file detailing the row-by-row processing of the input file.  This is a good place to look when there are inexplicable errors.
