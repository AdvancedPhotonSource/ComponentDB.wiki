Below is the **complete, updated** documentation for the Python client. In addition to the previously requested changes (using the date format `%a %b %d 00:00:00 CDT %Y`, providing a code block for generating that format, and clarifying the allowed values for image scaling), this version **adds references for how to fetch and use supporting classes** (e.g., domains, categories, item types) needed by certain API calls.

---

# Component Database API Python Client Documentation

**Package Name:** ComponentDB-API  
**API Version:** 3.16.1.dev1  
**Specification:** OpenAPI 3.0.1  
**Contact:** djarosz@anl.gov  
**License:** Copyright (c) UChicago Argonne, LLC. All rights reserved.  
([License Details](https://raw.githubusercontent.com/AdvancedPhotonSource/ComponentDB/master/LICENSE))

The Component Database API provides access to various types of data such as components, cables, machine designs, locations, logs, and more. The Python client—generated from the OpenAPI definition—allows you to interact with the API via high‑level methods and model classes rather than dealing with raw REST calls.

---

## Table of Contents

1. [Getting Started with CdbApiFactory](#getting-started-with-cdbapifactory)  
2. [Installation and Setup](#installation-and-setup)  
3. [Using the API Endpoints](#using-the-api-endpoints)  
   - [3.1 AppItemsApi](#31-appitemsapi)  
   - [3.2 CableCatalogItemsApi](#32-cablecatalogitemsapi)  
   - [3.3 CableDesignItemsApi](#33-cabledesignitemsapi)  
   - [3.4 ComponentCatalogItemsApi](#34-componentcatalogitemsapi)  
   - [3.5 ComponentInventoryItemsApi](#35-componentinventoryitemsapi)  
   - [3.6 ConnectorTypesApi](#36-connectortypesapi)  
   - [3.7 DomainApi](#37-domainapi)  
   - [3.8 DownloadsApi](#38-downloadsapi)  
   - [3.9 ItemApi](#39-itemapi)  
   - [3.10 LocationItemsApi](#310-locationitemsapi)  
   - [3.11 LogApi](#311-logapi)  
   - [3.12 MAARCItemsApi](#312-maarcitemsapi)  
   - [3.13 MachineDesignItemsApi](#313-machinedesignitemsapi)  
   - [3.14 PropertyTypeApi](#314-propertytypeapi)  
   - [3.15 PropertyValueApi](#315-propertyvalueapi)  
   - [3.16 SearchApi](#316-searchapi)  
   - [3.17 SourcesApi](#317-sourcesapi)  
   - [3.18 TestApi](#318-testapi)  
   - [3.19 UsersApi](#319-usersapi)  
4. [Fetching Supporting Classes](#fetching-supporting-classes)  
5. [Error Handling](#error-handling)  
6. [Additional Notes](#additional-notes)

---

## 1. Getting Started with CdbApiFactory

Before using any API endpoints, create a factory instance, authenticate your user, and import the exception type.

```python
from CdbApiFactory import CdbApiFactory
from cdbApi import OpenAPIException

# Create the factory instance with your API's base URL.
cdb_api_factory = CdbApiFactory('https://cdb-url')

# Authenticate the user. This call raises an OpenAPIException if authentication fails.
cdb_api_factory.authenticateUser(username="your_username", password="your_password")

# For long‑running processes, verify that the token remains valid.
if cdb_api_factory.testAuthenticated():
    print("Authentication is valid!")
else:
    print("Token may have expired. Re‑authenticate.")

# When finished, log out the user.
cdb_api_factory.logOutUser()
```

After authentication, retrieve each API interface with one‑line calls. For example:

```python
app_api = cdb_api_factory.get_app_items_api()
inventory_api = cdb_api_factory.get_component_inventory_items_api()
connector_api = cdb_api_factory.get_connector_types_api()
domain_api = cdb_api_factory.get_domain_api()
```

---

## 2. Installation and Setup

Install the client package (version **3.16.1.dev1** or later) from PyPI using pip:

```bash
pip install ComponentDB-API
```

Since authentication is performed via the factory’s interface, simply supply your API's base URL when creating the factory instance.

---

## 3. Using the API Endpoints

Below are examples for each API class. In each section, the first code block stores the API instance in a variable. For API calls that require an input object, the object is created and immediately passed to the API call within the same code block. When creating new items, **do not** provide a field named exactly `"id"`. For update calls, fields ending with `"Id"` are assigned literal random values (for example, 4321, 9876, 42, or 8765).

### 3.1 AppItemsApi

_First, obtain the AppItems API instance:_

```python
app_api = cdb_api_factory.get_app_items_api()
```

**Create App Item** (PUT /api/AppItems/create)  
*Input: NewAppInformation*  
- **name (str):** The name of the application.  
- **description (str):** A brief description.  
- **technicalSystemList (list):** List of associated technical system objects (see Section [4](#fetching-supporting-classes) on how to fetch these).  
- **typeList (list):** List of associated type objects (also in Section [4](#fetching-supporting-classes)).

```python
from cdbApi import NewAppInformation

try:
    new_app = NewAppInformation(
        name="My New App",
        description="A sample application",
        technicalSystemList=[],  # e.g. [system_obj1, system_obj2]
        typeList=[]              # e.g. [type_obj1, type_obj2]
    )
    created_app = app_api.create_app(new_app)
    print("Created App Item:", created_app)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.2 CableCatalogItemsApi

```python
catalog_api = cdb_api_factory.get_cable_catalog_items_api()
```

**Get Cable Catalog Item List** (GET /api/CableCatalogItems/all)

```python
try:
    catalog_list = catalog_api.get_cable_catalog_item_list()
    print("Cable Catalog Item List:", catalog_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Catalog Item by ID** (GET /api/CableCatalogItems/ById/{id})

```python
try:
    catalog_item = catalog_api.get_cable_catalog_item_by_id(100)
    print("Cable Catalog Item by ID:", catalog_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Catalog Item by Name** (GET /api/CableCatalogItems/ByName/{name})

```python
try:
    catalog_item = catalog_api.get_cable_catalog_item_by_name("CableName")
    print("Cable Catalog Item by Name:", catalog_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.3 CableDesignItemsApi

```python
cable_design_api = cdb_api_factory.get_cable_design_items_api()
```

**Get Cable Design Metadata** (GET /api/CableDesignItems/CableDesignMetadata/{cableDesignId})

```python
try:
    metadata = cable_design_api.get_cable_design_metadata(10)
    print("Cable Design Metadata:", metadata)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Design Connection List** (GET /api/CableDesignItems/ConnectionList/{cableDesignId})

```python
try:
    connection_list = cable_design_api.get_cable_design_connection_list(10)
    print("Cable Design Connection List:", connection_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Design Item List** (GET /api/CableDesignItems/all)

```python
try:
    design_list = cable_design_api.get_cable_design_item_list(includeConnections=False)
    print("Cable Design Item List:", design_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Design Item by ID** (GET /api/CableDesignItems/ById/{id})

```python
try:
    design_item = cable_design_api.get_cable_design_item_by_id(20)
    print("Cable Design Item by ID:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Design Item by Name** (GET /api/CableDesignItems/ByName/{name})

```python
try:
    design_item = cable_design_api.get_cable_design_item_by_name("DesignName")
    print("Cable Design Item by Name:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Add or Update Cable Design** (POST /api/CableDesignItems/CableDesignAddUpdate)  
*Input: Cable design parameters.*  
- For new items, do not pass any field named exactly `"id"`.  
- If you need a cable type, itemProjectIds, or technical system references, see Section [4](#fetching-supporting-classes).

```python
try:
    cable_design = cable_design_api.add_or_update_cable_design(
        name="Design A",
        alternateName="Alt A",
        description="Sample cable design",
        itemProjectIds=[101, 102],
        technicalSystemIds=[201],
        cableTypeId=1,
        end1MachineDesignId=301,
        end1DevicePortName="DP1",
        end1ConnectorName="C1",
        end2MachineDesignId=302,
        end2DevicePortName="DP2",
        end2ConnectorName="C2"
    )
    print("Cable Design:", cable_design)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Cable Design Metadata** (POST /api/CableDesignItems/CableDesignMetadataUpdate)  
*Input: ItemDomainCableDesignMetadata*

```python
from cdbApi import ItemDomainCableDesignMetadata

try:
    metadata_instance = ItemDomainCableDesignMetadata(
        cableDesignId=4321,
        externalCableName="External Cable Name",
        importCableId="Import123",
        alternateCableId="Alt123",
        laying="Overhead",
        voltage="110V",
        routedLength="15m",
        route="Route A",
        totalReqLength="20m",
        notes="Some notes",
        endpoint1Description="Endpoint 1 desc",
        endpoint1Route="Route 1",
        endpoint1EndLength="5m",
        endpoint1Termination="Termination1",
        endpoint1Pinlist="Pinlist1",
        endpoint1Notes="Endpoint 1 notes",
        endpoint1Drawing="Drawing1.png",
        endpoint2Description="Endpoint 2 desc",
        endpoint2Route="Route 2",
        endpoint2EndLength="5m",
        endpoint2Termination="Termination2",
        endpoint2Pinlist="Pinlist2",
        endpoint2Notes="Endpoint 2 notes",
        endpoint2Drawing="Drawing2.png"
    )
    updated_metadata = cable_design_api.update_cable_design_metadata(metadata_instance)
    print("Updated Cable Design Metadata:", updated_metadata)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Cable Type ID** (POST /api/CableDesignItems/UpdateCableTypeId)  
*Input: UpdateCableDesignAssignedItemInformation*

```python
from cdbApi import UpdateCableDesignAssignedItemInformation

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="New Cable Type",
        inventoryId=8765,
        inventoryTag="INV-5678",
        isInstalled=True
    )
    result = cable_design_api.update_cable_type_id(update_info)
    print("Updated Cable Type ID:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**...**  
*(Other update calls such as `clear_cable_type`, `update_assigned_inventory_name`, etc. follow the same pattern—see earlier documentation for code examples.)*

---

### 3.4 ComponentCatalogItemsApi

```python
catalog_items_api = cdb_api_factory.get_component_catalog_items_api()
```

**Add Catalog Element** (PUT /api/ComponentCatalogItems/createElement/{catalogItemId})  
*Input: NewCatalogElementInformation*

```python
from cdbApi import NewCatalogElementInformation

try:
    new_catalog_element_info = NewCatalogElementInformation(
        catalogItemId=123,
        partName="Part X",
        partDescription="Description for Part X"
    )
    element = catalog_items_api.add_catalog_element(123, new_catalog_element_info)
    print("Catalog Element Added:", element)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Create Catalog Item** (PUT /api/ComponentCatalogItems/create)  
*Input: NewCatalogInformation*

```python
from cdbApi import NewCatalogInformation

try:
    new_catalog_info = NewCatalogInformation(
        name="Catalog Item X",
        modelNumber="Model 001",
        alternateName="Alt X",
        description="Description for Catalog Item X",
        # See Section [4](#fetching-supporting-classes) to learn
        # how to fetch the items for technicalSystemList, functionList, etc.
        technicalSystemList=[],  
        functionList=[],         
        itemProjectsList=[]      
    )
    catalog = catalog_items_api.create_catalog(new_catalog_info)
    print("Catalog Item Created:", catalog)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.5 ComponentInventoryItemsApi

```python
inventory_api = cdb_api_factory.get_component_inventory_items_api()
```

**Create Inventory Item** (PUT /api/ComponentInventoryItems/create)  
*Input: NewInventoryInformation*

```python
from cdbApi import NewInventoryInformation

try:
    new_inventory = NewInventoryInformation(
        catalogId=456,
        tag="INV-12345",
        serialNumber="SN-98765",
        description="Inventory item for component X",
        qrId=789
    )
    created_inventory = inventory_api.create_inventory(new_inventory)
    print("Created Inventory Item:", created_inventory)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.6 ConnectorTypesApi

```python
connector_api = cdb_api_factory.get_connector_types_api()
```

**Get Connector Type List** (GET /api/ConnectorTypes/all)

```python
try:
    connector_types = connector_api.get_connector_type_list()
    print("Connector Types:", connector_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Connector Type by ID** (GET /api/ConnectorTypes/ById/{id})

```python
try:
    connector = connector_api.get_connector_type_by_id(5)
    print("Connector Type by ID:", connector)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Connector Type by Name** (GET /api/ConnectorTypes/ByName/{name})

```python
try:
    connector = connector_api.get_connector_type_by_name("TypeName")
    print("Connector Type by Name:", connector)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.7 DomainApi

```python
domain_api = cdb_api_factory.get_domain_api()
```

**Get Allowed Entity Type List** (GET /api/Domains/ById/{id}/EntityTypes)

```python
try:
    allowed_types = domain_api.get_allowed_entity_type_list(1)
    print("Allowed Entity Types:", allowed_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Domain Type List** (GET /api/Domains/ById/{id}/Types)

```python
try:
    domain_types = domain_api.get_domain_type_list(1)
    print("Domain Types:", domain_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Item Category by ID** (GET /api/Domains/Category/ById/{id})

```python
try:
    category = domain_api.get_item_category_by_id(10)
    print("Item Category by ID:", category)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**...**  
*(Other domain operations such as `get_item_category_allowed_types`, `get_item_type_by_id`, `get_domain_category_list`, etc. are similar.)*

---

### 3.8 DownloadsApi

```python
downloads_api = cdb_api_factory.get_downloads_api()
```

**Get Image** (GET /api/Downloads/PropertyValue/Image/{imageName}/{scaling})  
Allowed scaling values: `"scaled"`, `"thumbnail"`, `"original"`.

```python
try:
    image_data = downloads_api.get_image("sample_image.png", "scaled")
    print("Downloaded image data.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Download by Property Value ID** (GET /api/Downloads/PropertyValue/{propertyValueId})

```python
try:
    file_data = downloads_api.get_download_by_property_value_id(50)
    print("Downloaded File Data:", file_data)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.9 ItemApi

```python
item_api = cdb_api_factory.get_item_api()
```

**Get Item by ID** (GET /api/Items/ById/{itemId})

```python
try:
    item = item_api.get_item_by_id(123)
    print("Item Details:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Item Status** (POST /api/Items/UpdateStatus/{itemId})  
*Input: ItemStatusBasicObject*  
The date format for `effectiveFromDate` should be `%a %b %d 00:00:00 CDT %Y`.

```python
from cdbApi import ItemStatusBasicObject

try:
    status_update = ItemStatusBasicObject(
        status="Active",
        effectiveFromDate="Sat Mar 01 00:00:00 CDT 2025"
    )
    updated_status = item_api.update_item_status(123, status_update)
    print("Updated Status:", updated_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Upload Document** (POST /api/Items/uploadDocument/{itemId})

```python
try:
    result = item_api.upload_document(123, file_upload_obj)
    print("Document Uploaded:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Upload Image** (POST /api/Items/uploadImage/{itemId})

```python
try:
    result = item_api.upload_image(123, file_upload_obj)
    print("Image Uploaded:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Delete Item by ID** (DELETE /api/Items/DeleteById/{itemId})

```python
try:
    item_api.delete_item_by_id(123)
    print("Item deleted successfully.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.10 LocationItemsApi

```python
location_api = cdb_api_factory.get_location_items_api()
```

**Get Location Items by Name** (GET /api/LocationItems/ByName/{name})

```python
try:
    locations = location_api.get_location_items_by_name("Warehouse")
    print("Location Items:", locations)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Full Location Item List** (GET /api/LocationItems/all)

```python
try:
    loc_list = location_api.get_location_item_list()
    print("Location Item List:", loc_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Inventory Located Here** (GET /api/LocationItems/InventoryHere/{locationId})

```python
try:
    inventory_here = location_api.get_inventory_located_here(5)
    print("Inventory Located Here:", inventory_here)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Location Parent** (POST /api/LocationItems/UpdateLocationParent/{locationItemId}/{newParentId})

```python
try:
    updated_location = location_api.update_location_parent(10, 20)
    print("Updated Location Parent:", updated_location)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.11 LogApi

```python
log_api = cdb_api_factory.get_log_api()
```

**Get Successful Login Logs** (GET /api/Logs/System/LoginInfo)

```python
try:
    logs = log_api.get_successful_login_log()
    print("Successful Login Logs:", logs)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Unsuccessful Login Logs** (GET /api/Logs/System/LoginWarning)

```python
try:
    warnings = log_api.get_unsuccessful_login_log()
    print("Unsuccessful Login Logs:", warnings)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.12 MAARCItemsApi

```python
maarc_api = cdb_api_factory.get_maarc_items_api()
```

**Get MAARC Item by Name** (GET /api/MAARCItems/ByName/{name})

```python
try:
    item = maarc_api.get_maarc_item_by_name("UniqueItemName")
    print("MAARC Item:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get MAARC Connection Relationship List** (GET /api/MAARCItems/getMaarcRelationshipList/{maarcID})

```python
try:
    relationships = maarc_api.get_maarc_connection_relationship_list(100)
    print("MAARC Connection Relationship List:", relationships)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Create MAARC Relationship** (PUT /api/MAARCItems/createRelationship/{maarcID}/{relatedItemId})

```python
try:
    relationship = maarc_api.create_maarc_relationship(100, 200)
    print("MAARC Relationship Created:", relationship)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Create MAARC Item** (PUT /api/MAARCItems/create)  
*Input: NewMAARCInformation*  
For new items, do not pass a field exactly named `"id"`.

```python
from cdbApi import NewMAARCInformation

try:
    new_maarc_info = NewMAARCInformation(
        name="MAARC Item X",
        description="Description for MAARC item X",
        entityTypeList=[],        # e.g. from domain_api or search_api
        itemProjectsList=[],      # from item_api or domain_api
        ownerUser=None,           # from users_api
        ownerGroup=None,          # from users_api
        parentItemId=123,
        parentElementName="Parent Element",
        experimentFilePath="/path/to/experiment",
        experimentName="Experiment X"
    )
    created_maarc = maarc_api.create(new_maarc_info)
    print("Created MAARC Item:", created_maarc)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.13 MachineDesignItemsApi

```python
machine_design_api = cdb_api_factory.get_machine_design_items_api()
```

**Get Machine Design Connector List** (GET /api/MachineDesignItems/ConnectorListForMachine/{machineId})

```python
try:
    connectors = machine_design_api.get_machine_design_connector_list(10)
    print("Machine Design Connector List:", connectors)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Machine Design Item List** (GET /api/MachineDesignItems/all)

```python
try:
    design_list = machine_design_api.get_machine_design_item_list()
    print("Machine Design Item List:", design_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Machine Design Item by ID** (GET /api/MachineDesignItems/ById/{id})

```python
try:
    design_item = machine_design_api.get_machine_design_item_by_id(10)
    print("Machine Design Item by ID:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Create Control Element** (PUT /api/MachineDesignItems/createControlElement)  
*Input: NewMachinePlaceholderOptions*

```python
from cdbApi import NewMachinePlaceholderOptions

try:
    new_control = NewMachinePlaceholderOptions(
        name="Control Element",
        alternateName="Ctrl-01",
        description="Control element description",
        projectId=202  # e.g. from item_project references
    )
    control_element = machine_design_api.create_control_element(new_control)
    print("Created Control Element:", control_element)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Create Control Relationship** (PUT /api/MachineDesignItems/createControlRelationship)  
*Input: NewControlRelationshipInformation*

```python
from cdbApi import NewControlRelationshipInformation

try:
    new_control_relationship_info = NewControlRelationshipInformation(
        controlledMachineId=101,
        controllingMachineId=102,
        linkedParentMachineRelationshipId=None,
        controlInterfaceToParent="Interface A"
    )
    relationship = machine_design_api.create_control_relationship(new_control_relationship_info)
    print("Created Control Relationship:", relationship)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**...**  
*(Other calls like `promote_assembly_element_to_machine`, `unassign_template_from_machine_element`, etc. follow similar patterns.)*

---

### 3.14 PropertyTypeApi

```python
property_type_api = cdb_api_factory.get_property_type_api()
```

**Get All Property Types** (GET /api/PropertyTypes/all)

```python
try:
    types = property_type_api.get_all()
    print("All Property Types:", types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Property Type by ID** (GET /api/PropertyTypes/ById/{id})

```python
try:
    prop_type = property_type_api.get_property_type_by_id(1)
    print("Property Type by ID:", prop_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Add Allowed Value** (PUT /api/PropertyTypes/ById/{id}/AllowedValue)

```python
from cdbApi import AllowedPropertyValue

try:
    allowed_value = AllowedPropertyValue(
        value="NewValue",
        units="unit",
        description="A new allowed value",
        sortOrder=1.0
    )
    result = property_type_api.add_allowed_value(1, allowed_value)
    print("Added Allowed Value:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.15 PropertyValueApi

```python
property_value_api = cdb_api_factory.get_property_value_api()
```

**Get Property Values by Property Type ID** (GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId})

```python
try:
    values = property_value_api.get_property_values_by_property_type_id(1)
    print("Property Values by Type ID:", values)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Property Value** (GET /api/PropertyValues/ById/{id})

```python
try:
    prop_val = property_value_api.get_property_value(5)
    print("Property Value:", prop_val)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Delete a Property Value** (DELETE /api/PropertyValues/DeleteById/{propertyValueId})

```python
try:
    property_value_api.delete_property_by_id(5)
    print("Property Value deleted successfully.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Add or Update Property Value Metadata by Map** (POST /api/PropertyValues/ById/{id}/AddUpdateMetadata)**

```python
try:
    metadata_list = property_value_api.add_or_update_property_value_metadata_by_map(
        5, {"key": "value"}
    )
    print("Updated Metadata:", metadata_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.16 SearchApi

```python
search_api = cdb_api_factory.get_search_api()
```

**Search Entities** (POST /api/Search/Entities)  
*Input: SearchEntitiesOptions*

```python
from cdbApi import SearchEntitiesOptions

try:
    search_options = SearchEntitiesOptions(
        searchText="component",
        includeCatalog=True,
        includeInventory=True,
        includeCableDesign=True,
        includeMachineDesign=True,
        includeItemLocation=True,
        includeMAARC=True,
        includeItemElement=True,
        includeItemType=True,
        includeItemCategoy=True,
        includePropertyType=True,
        includePropertyTypeCategory=True,
        includeSource=True,
        includeUser=True,
        includeUserGroup=True
    )
    results = search_api.search_entities(search_options)
    print("Search Results:", results)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.17 SourcesApi

```python
sources_api = cdb_api_factory.get_sources_api()
```

**Get Source List** (GET /api/Sources/all)

```python
try:
    sources = sources_api.get_source_list()
    print("Sources:", sources)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Source by ID** (GET /api/Sources/ById/{id})

```python
try:
    source = sources_api.get_source_by_id(1)
    print("Source by ID:", source)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Source by Name** (GET /api/Sources/ByName/{name})

```python
try:
    source = sources_api.get_source_by_name("SourceName")
    print("Source by Name:", source)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.18 TestApi

```python
test_api = cdb_api_factory.get_test_api()
```

**Verify Authentication** (GET /api/Test/Auth)

```python
try:
    auth_status = test_api.verify_authenticated_1()
    print("Authenticated Test:", auth_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Verify Connection (No-Auth)** (GET /api/Test/NoAuth)

```python
try:
    connection_status = test_api.verify_connection()
    print("No-Auth Test:", connection_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Sample Error Message** (GET /api/Test/SampleErrorMessage)

```python
try:
    error_message = test_api.get_sample_error_message()
    print("Sample Error Message:", error_message)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.19 UsersApi

```python
users_api = cdb_api_factory.get_users_api()
```

**Get All Users** (GET /api/Users/all)

```python
try:
    users = users_api.get_all_1()
    print("All Users:", users)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get User by Username** (GET /api/Users/ByUsername/{username})

```python
try:
    user = users_api.get_user_by_username("john_doe")
    print("User Info:", user)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get All Groups** (GET /api/Users/allGroups)

```python
try:
    groups = users_api.get_all_groups()
    print("All Groups:", groups)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

## 4. Fetching Supporting Classes

Many endpoints require references to **existing objects**, such as domain categories, item projects, item types, or user info. Below are some common ways to fetch them:

1. **Item Categories and Item Types**  
   - Use the **DomainApi** to fetch item categories or types.  
   - For example, `domain_api.get_item_category_by_id(10)` or `domain_api.get_domain_type_list(1)`.  
   - Then include these objects in the list passed to your new item.

2. **Entity Types**  
   - Use `domain_api.get_allowed_entity_type_list(domain_id)` to retrieve possible entity types for a given domain.  
   - Use these objects in calls such as creating new MAARC items or setting entity types for a domain object.

3. **Users and Groups**  
   - Use **UsersApi** to fetch user info (e.g. `users_api.get_user_by_username("john_doe")`) or a group (e.g. `users_api.get_group_by_name("Admins")`).  
   - Pass these as `ownerUser` or `ownerGroup` in advanced item creation (e.g. MAARC items).

4. **Projects**  
   - Use **ItemApi** or **DomainApi** to find items that represent projects (or `search_api.search_entities(...)` if your CDB is configured that way).  
   - The results can then be included in a `projectId` list (e.g. `itemProjectIds=[...]`).

5. **Connector Types**  
   - Use **ConnectorTypesApi** to fetch all connector types: `get_connector_type_list()`.  
   - This is useful if you need to specify a connector in a cable or machine design.

6. **Property Types**  
   - Use **PropertyTypeApi** to fetch property types: `property_type_api.get_all()`, or by ID with `get_property_type_by_id(...)`.  
   - Also, you can add allowed values with `add_allowed_value(...)`.

These references allow you to supply the correct IDs or object references when creating or modifying items through the various endpoints. In short, if an endpoint requires something like “list of category objects,” you can retrieve them first via DomainApi or SearchApi.

---

## 5. Error Handling

All API methods raise exceptions of type **OpenAPIException**. Use the factory’s utility function to parse these exceptions. For example:

```python
from cdbApi import OpenAPIException

try:
    result = cdb_api_factory.get_item_api().some_method(...)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

This approach standardizes error messages and facilitates easier debugging.

---

## 6. Additional Notes

Below is a quick snippet showing **how to generate** a date string in Python using the format `%a %b %d 00:00:00 CDT %Y`, which is requested for certain fields like `effectiveFromDate`:

```python
import datetime

# Create a date object (example: March 1, 2025)
dt = datetime.datetime(2025, 3, 1)

# Format the date string
date_string = dt.strftime('%a %b %d 00:00:00 CDT %Y')
print(date_string)
# Example output: Sat Mar 01 00:00:00 CDT 2025
```

- **Image Scaling Values:** When calling endpoints like `get_image(imageName, scaling)`, the allowed scaling values are `"scaled"`, `"thumbnail"`, or `"original"`.  
- **Method and Model Naming:** Method names (e.g., `create_app`, `get_item_by_id`) and model class names (e.g., `NewInventoryInformation`, `ItemDomainMachineDesign`) are generated from the OpenAPI definition, providing an abstraction over raw HTTP calls.  
- **Customization:** The generated client is fully customizable. You can extend models, add request interceptors, or modify the configuration as needed.  
- **Reference:** For a full list of endpoints and model details, refer to your local OpenAPI document or the compiled specification for **version 3.16.1.dev1**.

---

This **complete guide** reflects the newest updates: it uses the date format `%a %b %d 00:00:00 CDT %Y`, includes a snippet on generating that string, clarifies the allowed values for image scaling, and **explains how to fetch supporting classes** (domains, categories, item types, etc.) needed in various endpoints.