Below is the full documentation with updates. In each update API call, any field whose name is exactly "id" is omitted for new items. For update objects (or fields whose names include "id" as a suffix such as cableDesignId, cdItemId, etc.), a random value is generated (using Python’s random module) to illustrate how one might provide a unique identifier. For new items, do not include any "id" field.

---

# Component Database API Python Client Documentation

**Package Name:** ComponentDB-API  
**API Version:** 3.15.8  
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
4. [Error Handling](#error-handling)
5. [Additional Notes](#additional-notes)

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

After authentication, retrieve each API interface using one‑line calls. For example:

```python
app_api = cdb_api_factory.get_app_items_api()
inventory_api = cdb_api_factory.get_component_inventory_items_api()
connector_api = cdb_api_factory.get_connector_types_api()
domain_api = cdb_api_factory.get_domain_api()
```

---

## 2. Installation and Setup

Install the client package from PyPI using pip:

```bash
pip install ComponentDB-API
```

Since authentication is performed via the factory’s interface, simply supply your API's base URL when creating the factory instance.

---

## 3. Using the API Endpoints

Below are examples for each API class. In each section, the first code block stores the API instance in a variable, and subsequent examples create the input object and immediately pass it to the API call. When creating new items, do not provide a field named exactly "id". For update calls, fields with names ending in "Id" (such as cableDesignId, cdItemId, etc.) are given random sample values using Python’s random.randint.

### 3.1 AppItemsApi

_First, obtain the AppItems API instance:_

```python
app_api = cdb_api_factory.get_app_items_api()
```

**Create App Item** (PUT /api/AppItems/create)  
*Input: NewAppInformation*  
- **name (str):** The name of the application.  
- **description (str):** A brief description.  
- **technicalSystemList (list):** List of associated technical system objects.  
- **typeList (list):** List of associated type objects.

```python
from cdbApi import NewAppInformation

try:
    new_app = NewAppInformation(
        name="My New App",
        description="A sample application",
        technicalSystemList=[],  # e.g., [system_obj1, system_obj2]
        typeList=[]              # e.g., [type_obj1, type_obj2]
    )
    created_app = app_api.create_app(new_app)
    print("Created App Item:", created_app)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.2 CableCatalogItemsApi

_First, obtain the CableCatalogItems API instance:_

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

_First, obtain the CableDesignItems API instance:_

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
*Input: Cable design parameters (for new items, do not pass any field named exactly "id")*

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
Fields such as `cableDesignId` are update fields; here we generate a random id.

```python
from cdbApi import ItemDomainCableDesignMetadata
import random

try:
    metadata_instance = ItemDomainCableDesignMetadata(
        cableDesignId=random.randint(1000, 9999),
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
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="New Cable Type",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="INV-5678",
        isInstalled=True
    )
    result = cable_design_api.update_cable_type_id(update_info)
    print("Updated Cable Type ID:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Clear Cable Type** (POST /api/CableDesignItems/ClearCableType)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="",
        isInstalled=False
    )
    result = cable_design_api.clear_cable_type(update_info)
    print("Cleared Cable Type:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Assigned Inventory Name** (POST /api/CableDesignItems/UpdateAssignedInventoryName)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="New Inventory Tag",
        isInstalled=True
    )
    result = cable_design_api.update_assigned_inventory_name(update_info)
    print("Updated Assigned Inventory Name:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Assigned Inventory ID** (POST /api/CableDesignItems/UpdateAssignedInventoryId)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="",
        isInstalled=True
    )
    result = cable_design_api.update_assigned_inventory_id(update_info)
    print("Updated Assigned Inventory ID:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Clear Assigned Inventory** (POST /api/CableDesignItems/ClearAssignedInventory)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="",
        isInstalled=False
    )
    result = cable_design_api.clear_assigned_inventory(update_info)
    print("Cleared Assigned Inventory:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Installation Status** (POST /api/CableDesignItems/UpdateInstallationStatus)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="",
        isInstalled=True
    )
    result = cable_design_api.update_installation_status(update_info)
    print("Updated Installation Status:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Cable Design ID List** (POST /api/CableDesignItems/IdList)

```python
from cdbApi import ItemDomainCableDesignIdListRequest

try:
    request_obj = ItemDomainCableDesignIdListRequest(nameList=["Design A", "Design B"])
    id_list = cable_design_api.get_cable_design_id_list(request_obj)
    print("Cable Design ID List:", id_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Cable Type Name** (POST /api/CableDesignItems/UpdateCableTypeName)

```python
from cdbApi import UpdateCableDesignAssignedItemInformation
import random

try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=random.randint(1000, 9999),
        cableTypeId=random.randint(1, 100),
        cableTypeName="Updated Cable Type Name",
        inventoryId=random.randint(1000, 9999),
        inventoryTag="",
        isInstalled=True
    )
    result = cable_design_api.update_cable_type_name(update_info)
    print("Updated Cable Type Name:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.4 ComponentCatalogItemsApi

_First, obtain the ComponentCatalogItems API instance:_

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
        technicalSystemList=[],  # List of technical system objects
        functionList=[],         # List of function (item type) objects
        itemProjectsList=[]      # List of project objects
    )
    catalog = catalog_items_api.create_catalog(new_catalog_info)
    print("Catalog Item Created:", catalog)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.5 ComponentInventoryItemsApi

_First, obtain the ComponentInventoryItems API instance:_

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

_First, obtain the ConnectorTypes API instance:_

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

**Get Connector Type ID List** (POST /api/ConnectorTypes/IdList)  
*Input: ConnectorTypeIdListRequest*

```python
from cdbApi import ConnectorTypeIdListRequest

try:
    request_obj = ConnectorTypeIdListRequest(nameList=["TypeName1", "TypeName2"])
    id_list = connector_api.get_connector_type_id_list(request_obj)
    print("Connector Type ID List:", id_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.7 DomainApi

_First, obtain the Domain API instance:_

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

**Get Allowed Categories for a Category** (GET /api/Domains/Category/ById/{id}/Types)

```python
try:
    allowed_categories = domain_api.get_item_category_allowed_types(10)
    print("Allowed Categories for Item Category:", allowed_categories)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Item Type by ID** (GET /api/Domains/Type/ById/{id})

```python
try:
    item_type = domain_api.get_item_type_by_id(20)
    print("Item Type by ID:", item_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Allowed Categories for an Item Type** (GET /api/Domains/Type/ById/{id}/Categories)

```python
try:
    allowed_item_types = domain_api.get_item_type_allowed_types(20)
    print("Allowed Categories for Item Type:", allowed_item_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Domain List** (GET /api/Domains/all)

```python
try:
    domains = domain_api.get_domain_list()
    print("Domain List:", domains)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Domain by ID** (GET /api/Domains/ById/{id})

```python
try:
    domain = domain_api.get_domain_by_id(1)
    print("Domain by ID:", domain)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Domain by Name** (GET /api/Domains/ByName/{name})

```python
try:
    domain = domain_api.get_domain_by_name("DomainName")
    print("Domain by Name:", domain)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Domain Category List** (GET /api/Domains/ById/{id}/Categories)

```python
try:
    domain_categories = domain_api.get_domain_category_list(1)
    print("Domain Category List:", domain_categories)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.8 DownloadsApi

_First, obtain the Downloads API instance:_

```python
downloads_api = cdb_api_factory.get_downloads_api()
```

**Get Image** (GET /api/Downloads/PropertyValue/Image/{imageName}/{scaling})

```python
try:
    image_data = downloads_api.get_image("sample_image.png", "medium")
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

_First, obtain the Item API instance:_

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
- **status (str):** The new status.  
- **effectiveFromDate (str):** ISO 8601 date-time string when the status becomes effective.

```python
from cdbApi import ItemStatusBasicObject

try:
    status_update = ItemStatusBasicObject(
        status="Active",
        effectiveFromDate="2025-03-01T00:00:00Z"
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

_First, obtain the LocationItems API instance:_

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

_First, obtain the Log API instance:_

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

_First, obtain the MAARCItems API instance:_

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

**Get MAARC Item by Unique Attributes** (GET /api/MAARCItems/ByUniqueAttributes/{name}/{experimentName}/{experimentFilePath})

```python
try:
    item = maarc_api.get_maarc_item_by_unique_attributes("Name", "ExpName", "/path/to/file")
    print("MAARC Item by Unique Attributes:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get MAARC Item by ID** (GET /api/MAARCItems/ById/{id})

```python
try:
    item = maarc_api.get_maarc_item_by_id(100)
    print("MAARC Item by ID:", item)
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
For new items, omit the field exactly named "id" (here, parentItemId is provided if needed).

```python
from cdbApi import NewMAARCInformation

try:
    new_maarc_info = NewMAARCInformation(
        name="MAARC Item X",
        description="Description for MAARC item X",
        entityTypeList=[],        # List of entity type objects
        itemProjectsList=[],        # List of project objects
        ownerUser=None,             # UserInfo object
        ownerGroup=None,            # UserGroup object
        parentItemId=123,           # Provided since this is a related field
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

_First, obtain the MachineDesignItems API instance:_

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

**Get Control Hierarchy for Machine Element** (GET /api/MachineDesignItems/controlRelationshipHierarchyForMachine/{machineId})

```python
try:
    hierarchy = machine_design_api.get_control_hierarchy_for_machine_element(10)
    print("Control Hierarchy:", hierarchy)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Machine Design Items by Name** (GET /api/MachineDesignItems/ByName/{name})

```python
try:
    items = machine_design_api.get_machine_design_items_by_name("MachineName")
    print("Machine Design Items by Name:", items)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Machine Design Items by Name Pattern** (GET /api/MachineDesignItems/ByNamePattern/{namePattern})

```python
try:
    items = machine_design_api.get_machine_design_items_by_name_pattern("Pattern")
    print("Machine Design Items by Name Pattern:", items)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Housing Hierarchy by ID** (GET /api/MachineDesignItems/ById/{itemId}/HousingHierarchy)

```python
try:
    hierarchy = machine_design_api.get_housing_hierarchy_by_id(10)
    print("Housing Hierarchy:", hierarchy)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Detailed MD Search Results** (GET /api/MachineDesignItems/DetailedMachineDesignSearch/{searchText})

```python
try:
    results = machine_design_api.get_detailed_md_search_results("search text")
    print("Detailed MD Search Results:", results)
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
        projectId=202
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

**Promote Assembly Element to Machine** (POST /api/MachineDesignItems/PromoteMachineElement)  
*Input: PromoteMachineElementInformation*  
Generate random values for update fields.

```python
from cdbApi import PromoteMachineElementInformation
import random

try:
    promote_info = PromoteMachineElementInformation(
        parentMdItemId=random.randint(1000, 9999),
        assemblyElementId=random.randint(1000, 9999),
        newName="Promoted Element"
    )
    result = machine_design_api.promote_assembly_element_to_machine(promote_info)
    print("Promoted Assembly Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Representing Assembly Element for Machine** (POST /api/MachineDesignItems/UpdateRepresentingAssemblyElementForMachine)  
*Input: RepresentingAssemblyElementForMachineInformation*

```python
from cdbApi import RepresentingAssemblyElementForMachineInformation
import random

try:
    update_info = RepresentingAssemblyElementForMachineInformation(
        machineId=random.randint(1000, 9999),
        assemblyElementId=random.randint(1000, 9999),
        templateMatchByNameForCustomBuild=True
    )
    result = machine_design_api.update_representing_assembly_element_for_machine(update_info)
    print("Updated Representing Assembly Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Unassign Template from Machine Element** (POST /api/MachineDesignItems/unassignTemplateFromMachineElement/{machineId})

```python
try:
    result = machine_design_api.unassign_template_from_machine_element(10)
    print("Unassigned Template from Machine Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Update Assigned Item** (POST /api/MachineDesignItems/UpdateAssignedItem)  
Reuse the update_info from the previous update call if applicable.

```python
from cdbApi import RepresentingAssemblyElementForMachineInformation
import random

try:
    update_info = RepresentingAssemblyElementForMachineInformation(
        machineId=random.randint(1000, 9999),
        assemblyElementId=random.randint(1000, 9999),
        templateMatchByNameForCustomBuild=True
    )
    result = machine_design_api.update_assigned_item(update_info)
    print("Updated Assigned Item:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Clear Assigned Item** (POST /api/MachineDesignItems/ClearAssignedItem/{mdItemId})

```python
try:
    result = machine_design_api.clear_assigned_item(10)
    print("Cleared Assigned Item:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.14 PropertyTypeApi

_First, obtain the PropertyType API instance:_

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

**Get Inventory Status Property Type** (GET /api/PropertyTypes/inventoryStatusPropertyType)

```python
try:
    inv_status = property_type_api.get_inventory_status_property_type()
    print("Inventory Status Property Type:", inv_status)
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

**Get Cable Inventory Status Property Type** (GET /api/PropertyTypes/cableInventoryStatusPropertyType)

```python
try:
    cable_status = property_type_api.get_cable_inventory_status_property_type()
    print("Cable Inventory Status Property Type:", cable_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Control Interface to Parent Property Type** (GET /api/PropertyTypes/controlInterfaceToParentPropertyType)

```python
try:
    control_prop = property_type_api.get_control_interface_to_parent_property_type()
    print("Control Interface to Parent Property Type:", control_prop)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Property Type by Name** (GET /api/PropertyTypes/ByName/{name})

```python
try:
    prop_type = property_type_api.get_property_type_by_name("Status")
    print("Property Type by Name:", prop_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Add Allowed Value** (PUT /api/PropertyTypes/ById/{id}/AllowedValue)  
*Input: AllowedPropertyValue (do not pass a field exactly named "id")*

```python
from cdbApi import AllowedPropertyValue
import random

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

_First, obtain the PropertyValue API instance:_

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

**Get Property Values by Type ID and Value** (GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId}/AndValue/{propertyValue})

```python
try:
    values = property_value_api.get_property_values_by_property_type_id_and_value(1, "Active")
    print("Property Values by Type ID and Value:", values)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Property Value History** (GET /api/PropertyValues/ById/{id}/History)

```python
try:
    history = property_value_api.get_property_value_history(5)
    print("Property Value History:", history)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get Property Value Metadata** (GET /api/PropertyValues/ById/{id}/Metadata)

```python
try:
    metadata = property_value_api.get_property_value_metadata(5)
    print("Property Value Metadata:", metadata)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

**Get a Property Value** (GET /api/PropertyValues/ById/{id})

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

**Add or Update Property Value Metadata by Map** (POST /api/PropertyValues/ById/{id}/AddUpdateMetadata)  
*Input: Dictionary mapping metadata keys to values.*

```python
try:
    metadata_list = property_value_api.add_or_update_property_value_metadata_by_map(5, {"key": "value"})
    print("Updated Metadata:", metadata_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.16 SearchApi

_First, obtain the Search API instance:_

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

_First, obtain the Sources API instance:_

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

**Get Source ID List** (POST /api/Sources/IdList)  
*Input: SourceIdListRequest*

```python
from cdbApi import SourceIdListRequest

try:
    request_obj = SourceIdListRequest(nameList=["Source1", "Source2"])
    id_list = sources_api.get_source_id_list(request_obj)
    print("Source ID List:", id_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.18 TestApi

_First, obtain the Test API instance:_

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

_First, obtain the Users API instance:_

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

**Get Group by Name** (GET /api/Users/ByGroupName/{groupName})

```python
try:
    group = users_api.get_group_by_name("Admins")
    print("Group Info:", group)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

## 4. Error Handling

All API methods raise exceptions of type OpenAPIException. Use the factory’s utility function to parse these exceptions. For example:

```python
from cdbApi import OpenAPIException

try:
    result = cdb_api_factory.get_item_api().some_method(...)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

This approach standardizes error messages and facilitates easier debugging.

---

## 5. Additional Notes

- **Method and Model Naming:** Method names (e.g., `create_app`, `get_item_by_id`) and model class names (e.g., `NewInventoryInformation`, `ItemDomainMachineDesign`) are generated from the OpenAPI definition, providing an abstraction over raw HTTP calls.
- **Customization:** The generated client is fully customizable. You can extend models, add request interceptors, or modify the configuration as needed.
- **Reference:** For a full list of endpoints and model details, refer to the local OpenAPI document.

---

This documentation serves as a starting guide for developers integrating with the Component Database API using the generated Python client. Adjust and extend these examples as necessary for your project’s specific requirements.