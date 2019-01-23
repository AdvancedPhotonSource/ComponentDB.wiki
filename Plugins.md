The purpose of this wiki is to show how some plugins are configured to work with ComponentDB.

# The Traveler Plugin
The ComponentDB can integrate with the traveler system by allowing the user to create and link traveler forms, instances, and binders to components. This section will outline the steps needed for connecting the two applications together. 

1. Deploy the traveler system: https://github.com/AdvancedPhotonSource/traveler (follow instructions in the readme or utilize docker configurations)
2. Edit service.json configuration of the traveler system to have information for CDB. 
```
{
"device_application": "cdb",
"cdb" : {
    "web_portal_url": "https://cdburl/cdb",
    "web_service_url":"http://webserviceurl:10232/cdb"
  }
}
```
3. cd into CDB distribution directory.
5. run `source setup.sh`
4. run `make deploy-cdb-plugin`
    1. use the default directory 
    2. type the number that corresponds to traveler plugin
    3. follow prompts to configure the plugin
5. Add the property for traveler instance, traveler binder, and traveler template. 
6. 
