# Purpose
Define tests that need to be done before any a new version of CDB can be released for production environment. 
# Environment 
To perform the pre-release tests, the CDB must be deployed on a local environment. This includes the payara server (can run through netbeans but is not required). A local mysql database that is configured for the deployment. The command in the execution section will take a snapshot of the database and restore an appropriate test data for the tests. 
# Execution
The following command will start the execution of all the tests defined below as well as populate the database with appropriate test data. 
```sh
cd $CDB_DIST_DIRECTORY
make test
```
# Overview of Tests. 
The releasing of CDB consists of multiple tests that include maven build & test. 

## Maven Build and tests
##