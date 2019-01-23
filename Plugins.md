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
5. run `make deploy-web-portal`
6. Add the property for traveler instance, traveler binder, and traveler template. 
    1. Navigate the the portal 
    2. Log in as administrative account
    3. On navigation bar expand administrative and click on Property Types
    4. Create Traveler instance, traveler template, and traveler binder properties. 
        1. Click Add
        2. Fill in the property name, select internal, click save
        3. Click Edit
        4. Select handler for the corresponding traveler instance/binder/template, click save
        5. Click Return
        6. Repeat until all traveler properties are added 
7. [Optionally] for traveler template property, you can add traveler template ids as an 'allowed value' to allow any inventory item to create corresponding instance. 
8. You should now find a section for traveler template on a catalog item details. You need to add some templates for its inventory items to have selection to create traveler instances from. 
