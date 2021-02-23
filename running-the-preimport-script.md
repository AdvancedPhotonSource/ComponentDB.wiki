The "configDir", "type", "groupId", and "deploymentName" command line parameters control the operation of the preimport script. 
 
The "type" parameter specifies whether we are importing Source, CableType, CableDesign, or CableInventory objects, and controls the execution of the script accordingly.  The "preimport.conf" file in the configDir has some [DEFAULT] options used for all the types.  There is also a section for each type e.g., [CableDesign] that has options specific to that type.
 
The "groupId" determines the config file to open in the specified configDir.  The groupId has no meaning, other than to identify the correct config file.  So, running with "groupId = IT" means we look for the file "IT.conf" in the configDir.  That file specifies the inputExcelFile, which is the workbook file to open.  The group options file also includes a section for each import type, that specifies things like the start/end data rows of the corresponding sheet for that type.
 
You can rename the group config files like IT.conf if you don't like the naming convention, it is just a symbolic name for the corresponding excel file and settings for reading that file.
 
When a new workbook file is generated, you create a new group.conf file for it.  Or if an existing xlsx file is updated, you need to update the corresponding start/end data rows in the existing group.conf file.  The thinking is that the preimport.conf file should be fairly static, where as the group.conf files will change as the data changes.
 
The cdb-deployment-info.conf file maps a symbolic name for each deployment to url/user/password settings for that deployment.  So if we specify "--deploymentName KABELBOX" on the command line, the script looks for a section [KABELBOX] in the deployment config file and uses the specified url/user/password.  There is a [DEFAULT] section that applies to all deployments.
 
If you want to explicitly specify a cdb url/user/password (or override what's in the deployment config file), you can specify cdbUrl, cdbUser, and cdbPassword on the command line.