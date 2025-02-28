Below is an updated **Generated-Python-API.md** that:

1. **Improves the structure** for each API method, explicitly listing **REST method** and **endpoint** before the code snippet.  
2. **Removes the references** to logging and properties in section 5.  
3. **Shows using** `createFileUploadObject` from `cdb_api_factory` instead of manually encoding files in base64.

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

Before using any API endpoints, create a factory instance, authenticate, and import the exception type:

```python
from CdbApiFactory import CdbApiFactory
from cdbApi import OpenAPIException

# Create the factory instance with your API's base URL (HTTPS recommended).
cdb_api_factory = CdbApiFactory('https://cdb-url')

# Authenticate the user. Raises an OpenAPIException if authentication fails.
cdb_api_factory.authenticateUser(username="your_username", password="your_password")

# Verify the token is still valid (e.g., in long-running processes).
if cdb_api_factory.testAuthenticated():
    print("Authentication is still valid!")
else:
    print("Token may have expired. Re‑authenticate.")

# Log out the user when finished.
cdb_api_factory.logOutUser()
```

After authenticating, retrieve each API interface with one‑line calls. For example:

```python
app_api = cdb_api_factory.get_app_items_api()
inventory_api = cdb_api_factory.get_component_inventory_items_api()
domain_api = cdb_api_factory.get_domain_api()
...
```

---

## 2. Installation and Setup

Install the client package from PyPI using pip:

```bash
pip install ComponentDB-API
```

In your Python code, provide the base URL when creating the factory:

```python
cdb_api_factory = CdbApiFactory('https://cdb-url')
```

---

## 3. Using the API Endpoints

Each subsection explains how to obtain the API instance, lists the **REST method** and **endpoint**, and provides an example usage snippet. For **new items**, do not include a field named `id`. For **update** calls, fields ending in `Id` can be assigned literal sample values (e.g., 4321, 9876).

### 3.1 AppItemsApi

**API Instance:**
```python
app_api = cdb_api_factory.get_app_items_api()
```

#### Create App Item
- **REST Method:** `PUT /api/AppItems/create`
- **Input Model:** `NewAppInformation`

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

**API Instance:**
```python
catalog_api = cdb_api_factory.get_cable_catalog_items_api()
```

#### Get Cable Catalog Item List
- **REST Method:** `GET /api/CableCatalogItems/all`

```python
try:
    catalog_list = catalog_api.get_cable_catalog_item_list()
    print("Cable Catalog Item List:", catalog_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Catalog Item by ID
- **REST Method:** `GET /api/CableCatalogItems/ById/{id}`

```python
try:
    catalog_item = catalog_api.get_cable_catalog_item_by_id(100)
    print("Cable Catalog Item by ID:", catalog_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Catalog Item by Name
- **REST Method:** `GET /api/CableCatalogItems/ByName/{name}`

```python
try:
    catalog_item = catalog_api.get_cable_catalog_item_by_name("CableName")
    print("Cable Catalog Item by Name:", catalog_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.3 CableDesignItemsApi

**API Instance:**
```python
cable_design_api = cdb_api_factory.get_cable_design_items_api()
```

#### Get Cable Design Metadata
- **REST Method:** `GET /api/CableDesignItems/CableDesignMetadata/{cableDesignId}`

```python
try:
    metadata = cable_design_api.get_cable_design_metadata(10)
    print("Cable Design Metadata:", metadata)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Design Connection List
- **REST Method:** `GET /api/CableDesignItems/ConnectionList/{cableDesignId}`

```python
try:
    connection_list = cable_design_api.get_cable_design_connection_list(10)
    print("Cable Design Connection List:", connection_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Design Item List
- **REST Method:** `GET /api/CableDesignItems/all`

```python
try:
    design_list = cable_design_api.get_cable_design_item_list(includeConnections=False)
    print("Cable Design Item List:", design_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Design Item by ID
- **REST Method:** `GET /api/CableDesignItems/ById/{id}`

```python
try:
    design_item = cable_design_api.get_cable_design_item_by_id(20)
    print("Cable Design Item by ID:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Design Item by Name
- **REST Method:** `GET /api/CableDesignItems/ByName/{name}`

```python
try:
    design_item = cable_design_api.get_cable_design_item_by_name("DesignName")
    print("Cable Design Item by Name:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Add or Update Cable Design
- **REST Method:** `POST /api/CableDesignItems/CableDesignAddUpdate`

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

#### Update Cable Design Metadata
- **REST Method:** `POST /api/CableDesignItems/CableDesignMetadataUpdate`
- **Input Model:** `ItemDomainCableDesignMetadata`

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

#### Update Cable Type ID
- **REST Method:** `POST /api/CableDesignItems/UpdateCableTypeId`
- **Input Model:** `UpdateCableDesignAssignedItemInformation`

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

#### Clear Cable Type
- **REST Method:** `POST /api/CableDesignItems/ClearCableType`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="",
        inventoryId=8765,
        inventoryTag="",
        isInstalled=False
    )
    result = cable_design_api.clear_cable_type(update_info)
    print("Cleared Cable Type:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Assigned Inventory Name
- **REST Method:** `POST /api/CableDesignItems/UpdateAssignedInventoryName`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="",
        inventoryId=8765,
        inventoryTag="New Inventory Tag",
        isInstalled=True
    )
    result = cable_design_api.update_assigned_inventory_name(update_info)
    print("Updated Assigned Inventory Name:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Assigned Inventory ID
- **REST Method:** `POST /api/CableDesignItems/UpdateAssignedInventoryId`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="",
        inventoryId=8765,
        inventoryTag="",
        isInstalled=True
    )
    result = cable_design_api.update_assigned_inventory_id(update_info)
    print("Updated Assigned Inventory ID:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Clear Assigned Inventory
- **REST Method:** `POST /api/CableDesignItems/ClearAssignedInventory`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="",
        inventoryId=8765,
        inventoryTag="",
        isInstalled=False
    )
    result = cable_design_api.clear_assigned_inventory(update_info)
    print("Cleared Assigned Inventory:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Installation Status
- **REST Method:** `POST /api/CableDesignItems/UpdateInstallationStatus`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="",
        inventoryId=8765,
        inventoryTag="",
        isInstalled=True
    )
    result = cable_design_api.update_installation_status(update_info)
    print("Updated Installation Status:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Design ID List
- **REST Method:** `POST /api/CableDesignItems/IdList`
- **Input Model:** `ItemDomainCableDesignIdListRequest`

```python
from cdbApi import ItemDomainCableDesignIdListRequest

try:
    request_obj = ItemDomainCableDesignIdListRequest(nameList=["Design A", "Design B"])
    id_list = cable_design_api.get_cable_design_id_list(request_obj)
    print("Cable Design ID List:", id_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Cable Type Name
- **REST Method:** `POST /api/CableDesignItems/UpdateCableTypeName`

```python
try:
    update_info = UpdateCableDesignAssignedItemInformation(
        cdItemId=4321,
        cableTypeId=42,
        cableTypeName="Updated Cable Type Name",
        inventoryId=8765,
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

**API Instance:**
```python
catalog_items_api = cdb_api_factory.get_component_catalog_items_api()
```

#### Add Catalog Element
- **REST Method:** `PUT /api/ComponentCatalogItems/createElement/{catalogItemId}`
- **Input Model:** `NewCatalogElementInformation`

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

#### Create Catalog Item
- **REST Method:** `PUT /api/ComponentCatalogItems/create`
- **Input Model:** `NewCatalogInformation`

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

**API Instance:**
```python
inventory_api = cdb_api_factory.get_component_inventory_items_api()
```

#### Create Inventory Item
- **REST Method:** `PUT /api/ComponentInventoryItems/create`
- **Input Model:** `NewInventoryInformation`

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

**API Instance:**
```python
connector_api = cdb_api_factory.get_connector_types_api()
```

#### Get Connector Type List
- **REST Method:** `GET /api/ConnectorTypes/all`

```python
try:
    connector_types = connector_api.get_connector_type_list()
    print("Connector Types:", connector_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Connector Type by ID
- **REST Method:** `GET /api/ConnectorTypes/ById/{id}`

```python
try:
    connector = connector_api.get_connector_type_by_id(5)
    print("Connector Type by ID:", connector)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Connector Type by Name
- **REST Method:** `GET /api/ConnectorTypes/ByName/{name}`

```python
try:
    connector = connector_api.get_connector_type_by_name("TypeName")
    print("Connector Type by Name:", connector)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Connector Type ID List
- **REST Method:** `POST /api/ConnectorTypes/IdList`
- **Input Model:** `ConnectorTypeIdListRequest`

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

**API Instance:**
```python
domain_api = cdb_api_factory.get_domain_api()
```

#### Get Allowed Entity Type List
- **REST Method:** `GET /api/Domains/ById/{id}/EntityTypes`

```python
try:
    allowed_types = domain_api.get_allowed_entity_type_list(1)
    print("Allowed Entity Types:", allowed_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Domain Type List
- **REST Method:** `GET /api/Domains/ById/{id}/Types`

```python
try:
    domain_types = domain_api.get_domain_type_list(1)
    print("Domain Types:", domain_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Item Category by ID
- **REST Method:** `GET /api/Domains/Category/ById/{id}`

```python
try:
    category = domain_api.get_item_category_by_id(10)
    print("Item Category by ID:", category)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Allowed Categories for a Category
- **REST Method:** `GET /api/Domains/Category/ById/{id}/Types`

```python
try:
    allowed_categories = domain_api.get_item_category_allowed_types(10)
    print("Allowed Categories for Item Category:", allowed_categories)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Item Type by ID
- **REST Method:** `GET /api/Domains/Type/ById/{id}`

```python
try:
    item_type = domain_api.get_item_type_by_id(20)
    print("Item Type by ID:", item_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Allowed Categories for an Item Type
- **REST Method:** `GET /api/Domains/Type/ById/{id}/Categories`

```python
try:
    allowed_item_types = domain_api.get_item_type_allowed_types(20)
    print("Allowed Categories for Item Type:", allowed_item_types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Domain List
- **REST Method:** `GET /api/Domains/all`

```python
try:
    domains = domain_api.get_domain_list()
    print("Domain List:", domains)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Domain by ID
- **REST Method:** `GET /api/Domains/ById/{id}`

```python
try:
    domain = domain_api.get_domain_by_id(1)
    print("Domain by ID:", domain)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Domain by Name
- **REST Method:** `GET /api/Domains/ByName/{name}`

```python
try:
    domain = domain_api.get_domain_by_name("DomainName")
    print("Domain by Name:", domain)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Domain Category List
- **REST Method:** `GET /api/Domains/ById/{id}/Categories`

```python
try:
    domain_categories = domain_api.get_domain_category_list(1)
    print("Domain Category List:", domain_categories)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.8 DownloadsApi

**API Instance:**
```python
downloads_api = cdb_api_factory.get_downloads_api()
```

#### Get Image
- **REST Method:** `GET /api/Downloads/PropertyValue/Image/{imageName}/{scaling}`

```python
try:
    image_data = downloads_api.get_image("sample_image.png", "medium")
    print("Downloaded image data.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Download by Property Value ID
- **REST Method:** `GET /api/Downloads/PropertyValue/{propertyValueId}`

```python
try:
    file_data = downloads_api.get_download_by_property_value_id(50)
    print("Downloaded File Data:", file_data)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.9 ItemApi

**API Instance:**
```python
item_api = cdb_api_factory.get_item_api()
```

#### Get Item by ID
- **REST Method:** `GET /api/Items/ById/{itemId}`

```python
try:
    item = item_api.get_item_by_id(123)
    print("Item Details:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Item Details
- **REST Method:** `POST /api/Items/UpdateDetails`
- **Input Model:** `Item`

```python
from cdbApi import Item

try:
    existing_item = item_api.get_item_by_id(123)
    existing_item.description = "Updated Description"
    existing_item.name = "UpdatedName"

    updated_item = item_api.update_item_details(existing_item)
    print("Updated Item Details:", updated_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Item Status
- **REST Method:** `POST /api/Items/UpdateStatus/{itemId}`
- **Input Model:** `ItemStatusBasicObject`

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

#### Upload Document
- **REST Method:** `POST /api/Items/uploadDocument/{itemId}`

```python
try:
    # Instead of base64 encoding directly, use cdb_api_factory.createFileUploadObject
    upload_obj = cdb_api_factory.createFileUploadObject("example.pdf")
    result = item_api.upload_document(123, upload_obj)
    print("Document Uploaded:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Upload Image
- **REST Method:** `POST /api/Items/uploadImage/{itemId}`

```python
try:
    # Use factory method again
    upload_obj = cdb_api_factory.createFileUploadObject("example_image.png")
    result = item_api.upload_image(123, upload_obj)
    print("Image Uploaded:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Delete Item by ID
- **REST Method:** `DELETE /api/Items/DeleteById/{itemId}`

```python
try:
    item_api.delete_item_by_id(123)
    print("Item deleted successfully.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.10 LocationItemsApi

**API Instance:**
```python
location_api = cdb_api_factory.get_location_items_api()
```

#### Get Location Items by Name
- **REST Method:** `GET /api/LocationItems/ByName/{name}`

```python
try:
    locations = location_api.get_location_items_by_name("Warehouse")
    print("Location Items:", locations)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Full Location Item List
- **REST Method:** `GET /api/LocationItems/all`

```python
try:
    loc_list = location_api.get_location_item_list()
    print("Location Item List:", loc_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Inventory Located Here
- **REST Method:** `GET /api/LocationItems/InventoryHere/{locationId}`

```python
try:
    inventory_here = location_api.get_inventory_located_here(5)
    print("Inventory Located Here:", inventory_here)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Location Parent
- **REST Method:** `POST /api/LocationItems/UpdateLocationParent/{locationItemId}/{newParentId}`

```python
try:
    updated_location = location_api.update_location_parent(10, 20)
    print("Updated Location Parent:", updated_location)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.11 LogApi

**API Instance:**
```python
log_api = cdb_api_factory.get_log_api()
```

#### Get Successful Login Logs
- **REST Method:** `GET /api/Logs/System/LoginInfo`

```python
try:
    logs = log_api.get_successful_login_log()
    print("Successful Login Logs:", logs)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Unsuccessful Login Logs
- **REST Method:** `GET /api/Logs/System/LoginWarning`

```python
try:
    warnings = log_api.get_unsuccessful_login_log()
    print("Unsuccessful Login Logs:", warnings)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.12 MAARCItemsApi

**API Instance:**
```python
maarc_api = cdb_api_factory.get_maarc_items_api()
```

#### Get MAARC Item by Name
- **REST Method:** `GET /api/MAARCItems/ByName/{name}`

```python
try:
    item = maarc_api.get_maarc_item_by_name("UniqueItemName")
    print("MAARC Item:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get MAARC Connection Relationship List
- **REST Method:** `GET /api/MAARCItems/getMaarcRelationshipList/{maarcID}`

```python
try:
    relationships = maarc_api.get_maarc_connection_relationship_list(100)
    print("MAARC Connection Relationship List:", relationships)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get MAARC Item by Unique Attributes
- **REST Method:** `GET /api/MAARCItems/ByUniqueAttributes/{name}/{experimentName}/{experimentFilePath}`

```python
try:
    item = maarc_api.get_maarc_item_by_unique_attributes("Name", "ExpName", "/path/to/file")
    print("MAARC Item by Unique Attributes:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get MAARC Item by ID
- **REST Method:** `GET /api/MAARCItems/ById/{id}`

```python
try:
    item = maarc_api.get_maarc_item_by_id(100)
    print("MAARC Item by ID:", item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Create MAARC Relationship
- **REST Method:** `PUT /api/MAARCItems/createRelationship/{maarcID}/{relatedItemId}`

```python
try:
    relationship = maarc_api.create_maarc_relationship(100, 200)
    print("MAARC Relationship Created:", relationship)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Create MAARC Item
- **REST Method:** `PUT /api/MAARCItems/create`
- **Input Model:** `NewMAARCInformation`

```python
from cdbApi import NewMAARCInformation

try:
    new_maarc_info = NewMAARCInformation(
        name="MAARC Item X",
        description="Description for MAARC item X",
        entityTypeList=[],       # List of entity type objects
        itemProjectsList=[],     # List of project objects
        ownerUser=None,          # or a UserInfo object
        ownerGroup=None,         # or a UserGroup object
        parentItemId=123,        # Provide as a relation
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

**API Instance:**
```python
machine_design_api = cdb_api_factory.get_machine_design_items_api()
```

#### Get Machine Design Connector List
- **REST Method:** `GET /api/MachineDesignItems/ConnectorListForMachine/{machineId}`

```python
try:
    connectors = machine_design_api.get_machine_design_connector_list(10)
    print("Machine Design Connector List:", connectors)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Machine Design Item List
- **REST Method:** `GET /api/MachineDesignItems/all`

```python
try:
    design_list = machine_design_api.get_machine_design_item_list()
    print("Machine Design Item List:", design_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Machine Design Item by ID
- **REST Method:** `GET /api/MachineDesignItems/ById/{id}`

```python
try:
    design_item = machine_design_api.get_machine_design_item_by_id(10)
    print("Machine Design Item by ID:", design_item)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Control Hierarchy for Machine Element
- **REST Method:** `GET /api/MachineDesignItems/controlRelationshipHierarchyForMachine/{machineId}`

```python
try:
    hierarchy = machine_design_api.get_control_hierarchy_for_machine_element(10)
    print("Control Hierarchy:", hierarchy)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Machine Design Items by Name
- **REST Method:** `GET /api/MachineDesignItems/ByName/{name}`

```python
try:
    items = machine_design_api.get_machine_design_items_by_name("MachineName")
    print("Machine Design Items by Name:", items)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Machine Design Items by Name Pattern
- **REST Method:** `GET /api/MachineDesignItems/ByNamePattern/{namePattern}`

```python
try:
    items = machine_design_api.get_machine_design_items_by_name_pattern("Pattern")
    print("Machine Design Items by Name Pattern:", items)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Housing Hierarchy by ID
- **REST Method:** `GET /api/MachineDesignItems/ById/{itemId}/HousingHierarchy`

```python
try:
    hierarchy = machine_design_api.get_housing_hierarchy_by_id(10)
    print("Housing Hierarchy:", hierarchy)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Detailed MD Search Results
- **REST Method:** `GET /api/MachineDesignItems/DetailedMachineDesignSearch/{searchText}`

```python
try:
    results = machine_design_api.get_detailed_md_search_results("search text")
    print("Detailed MD Search Results:", results)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Create Control Element
- **REST Method:** `PUT /api/MachineDesignItems/createControlElement`
- **Input Model:** `NewMachinePlaceholderOptions`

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

#### Create Control Relationship
- **REST Method:** `PUT /api/MachineDesignItems/createControlRelationship`
- **Input Model:** `NewControlRelationshipInformation`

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

#### Promote Assembly Element to Machine
- **REST Method:** `POST /api/MachineDesignItems/PromoteMachineElement`
- **Input Model:** `PromoteMachineElementInformation`

```python
from cdbApi import PromoteMachineElementInformation

try:
    promote_info = PromoteMachineElementInformation(
        parentMdItemId=4321,
        assemblyElementId=9876,
        newName="Promoted Element"
    )
    result = machine_design_api.promote_assembly_element_to_machine(promote_info)
    print("Promoted Assembly Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Representing Assembly Element for Machine
- **REST Method:** `POST /api/MachineDesignItems/UpdateRepresentingAssemblyElementForMachine`
- **Input Model:** `RepresentingAssemblyElementForMachineInformation`

```python
from cdbApi import RepresentingAssemblyElementForMachineInformation

try:
    update_info = RepresentingAssemblyElementForMachineInformation(
        machineId=4321,
        assemblyElementId=9876,
        templateMatchByNameForCustomBuild=True
    )
    result = machine_design_api.update_representing_assembly_element_for_machine(update_info)
    print("Updated Representing Assembly Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Unassign Template from Machine Element
- **REST Method:** `POST /api/MachineDesignItems/unassignTemplateFromMachineElement/{machineId}`

```python
try:
    result = machine_design_api.unassign_template_from_machine_element(10)
    print("Unassigned Template from Machine Element:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Update Assigned Item
- **REST Method:** `POST /api/MachineDesignItems/UpdateAssignedItem`
- **Input Model:** `UpdateMachineAssignedItemInformation`

```python
from cdbApi import UpdateMachineAssignedItemInformation

try:
    update_info = UpdateMachineAssignedItemInformation(
        mdItemId=4321,
        assignedItemId=9876,
        isInstalled=True
    )
    result = machine_design_api.update_assigned_item(update_info)
    print("Updated Assigned Item:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Clear Assigned Item
- **REST Method:** `POST /api/MachineDesignItems/ClearAssignedItem/{mdItemId}`

```python
try:
    result = machine_design_api.clear_assigned_item(10)
    print("Cleared Assigned Item:", result)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.14 PropertyTypeApi

**API Instance:**
```python
property_type_api = cdb_api_factory.get_property_type_api()
```

#### Get All Property Types
- **REST Method:** `GET /api/PropertyTypes/all`

```python
try:
    types = property_type_api.get_all()
    print("All Property Types:", types)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Inventory Status Property Type
- **REST Method:** `GET /api/PropertyTypes/inventoryStatusPropertyType`

```python
try:
    inv_status = property_type_api.get_inventory_status_property_type()
    print("Inventory Status Property Type:", inv_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Property Type by ID
- **REST Method:** `GET /api/PropertyTypes/ById/{id}`

```python
try:
    prop_type = property_type_api.get_property_type_by_id(1)
    print("Property Type by ID:", prop_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Cable Inventory Status Property Type
- **REST Method:** `GET /api/PropertyTypes/cableInventoryStatusPropertyType`

```python
try:
    cable_status = property_type_api.get_cable_inventory_status_property_type()
    print("Cable Inventory Status Property Type:", cable_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Control Interface to Parent Property Type
- **REST Method:** `GET /api/PropertyTypes/controlInterfaceToParentPropertyType`

```python
try:
    control_prop = property_type_api.get_control_interface_to_parent_property_type()
    print("Control Interface to Parent Property Type:", control_prop)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Property Type by Name
- **REST Method:** `GET /api/PropertyTypes/ByName/{name}`

```python
try:
    prop_type = property_type_api.get_property_type_by_name("Status")
    print("Property Type by Name:", prop_type)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Add Allowed Value
- **REST Method:** `PUT /api/PropertyTypes/ById/{id}/AllowedValue`
- **Input Model:** `AllowedPropertyValue` (omit `id` for a new allowed value)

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

**API Instance:**
```python
property_value_api = cdb_api_factory.get_property_value_api()
```

#### Get Property Values by Property Type ID
- **REST Method:** `GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId}`

```python
try:
    values = property_value_api.get_property_values_by_property_type_id(1)
    print("Property Values by Type ID:", values)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Property Values by Type ID and Value
- **REST Method:** `GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId}/AndValue/{propertyValue}`

```python
try:
    values = property_value_api.get_property_values_by_property_type_id_and_value(1, "Active")
    print("Property Values by Type ID and Value:", values)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Property Value History
- **REST Method:** `GET /api/PropertyValues/ById/{id}/History`

```python
try:
    history = property_value_api.get_property_value_history(5)
    print("Property Value History:", history)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Property Value Metadata
- **REST Method:** `GET /api/PropertyValues/ById/{id}/Metadata`

```python
try:
    metadata = property_value_api.get_property_value_metadata(5)
    print("Property Value Metadata:", metadata)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get a Property Value
- **REST Method:** `GET /api/PropertyValues/ById/{id}`

```python
try:
    prop_val = property_value_api.get_property_value(5)
    print("Property Value:", prop_val)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Delete a Property Value
- **REST Method:** `DELETE /api/PropertyValues/DeleteById/{propertyValueId}`

```python
try:
    property_value_api.delete_property_by_id(5)
    print("Property Value deleted successfully.")
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Add or Update Property Value Metadata by Map
- **REST Method:** `POST /api/PropertyValues/ById/{id}/AddUpdateMetadata`

```python
try:
    metadata_list = property_value_api.add_or_update_property_value_metadata_by_map(
        5, {"key1": "value1", "key2": "value2"}
    )
    print("Updated Metadata:", metadata_list)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.16 SearchApi

**API Instance:**
```python
search_api = cdb_api_factory.get_search_api()
```

#### Search Entities
- **REST Method:** `POST /api/Search/Entities`
- **Input Model:** `SearchEntitiesOptions`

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

**API Instance:**
```python
sources_api = cdb_api_factory.get_sources_api()
```

#### Get Source List
- **REST Method:** `GET /api/Sources/all`

```python
try:
    sources = sources_api.get_source_list()
    print("Sources:", sources)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Source by ID
- **REST Method:** `GET /api/Sources/ById/{id}`

```python
try:
    source = sources_api.get_source_by_id(1)
    print("Source by ID:", source)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Source by Name
- **REST Method:** `GET /api/Sources/ByName/{name}`

```python
try:
    source = sources_api.get_source_by_name("SourceName")
    print("Source by Name:", source)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Source ID List
- **REST Method:** `POST /api/Sources/IdList`
- **Input Model:** `SourceIdListRequest`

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

**API Instance:**
```python
test_api = cdb_api_factory.get_test_api()
```

#### Verify Authentication
- **REST Method:** `GET /api/Test/Auth`

```python
try:
    auth_status = test_api.verify_authenticated_1()
    print("Authenticated Test:", auth_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Verify Connection (No-Auth)
- **REST Method:** `GET /api/Test/NoAuth`

```python
try:
    connection_status = test_api.verify_connection()
    print("No-Auth Test:", connection_status)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Sample Error Message
- **REST Method:** `GET /api/Test/SampleErrorMessage`

```python
try:
    error_message = test_api.get_sample_error_message()
    print("Sample Error Message:", error_message)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.19 UsersApi

**API Instance:**
```python
users_api = cdb_api_factory.get_users_api()
```

#### Get All Users
- **REST Method:** `GET /api/Users/all`

```python
try:
    users = users_api.get_all_1()
    print("All Users:", users)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get User by Username
- **REST Method:** `GET /api/Users/ByUsername/{username}`

```python
try:
    user = users_api.get_user_by_username("john_doe")
    print("User Info:", user)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get All Groups
- **REST Method:** `GET /api/Users/allGroups`

```python
try:
    groups = users_api.get_all_groups()
    print("All Groups:", groups)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

#### Get Group by Name
- **REST Method:** `GET /api/Users/ByGroupName/{groupName}`

```python
try:
    group = users_api.get_group_by_name("Admins")
    print("Group Info:", group)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

---

## 4. Error Handling

All API methods raise exceptions of type **OpenAPIException** if an error occurs. You can parse these exceptions using the factory’s utility function:

```python
from cdbApi import OpenAPIException

try:
    result = cdb_api_factory.get_item_api().some_method(...)
except OpenAPIException as e:
    print(cdb_api_factory.parseApiException(e))
```

This standardizes error messages and aids in debugging.

---

## 5. Additional Notes

- **New vs. Existing Items**  
  When creating new items, do **not** include a field named `id`. Use the relevant input object (for example, `NewInventoryInformation`), and the server will assign the new ID. For updates, you typically retrieve the existing object (e.g., via `get_item_by_id`), modify the fields, and call the update method.  

- **Authentication**  
  Most endpoints require authentication. `CdbApiFactory` manages the session token via a cookie named `token`. If your token expires, simply re-authenticate with `authenticateUser()`.

- **File Uploads**  
  Endpoints like `uploadDocument` or `uploadImage` accept a `FileUploadObject`. Create this object with `createFileUploadObject("filename.ext")` from the factory. This method automatically reads the file and encodes it for you.

- **Reference**  
  For a full list of endpoints and model details, refer to the local OpenAPI document or browse the source definitions. The client’s method names follow the OpenAPI `operationId`s.

This documentation is a starting guide for developers integrating with the Component Database API using the generated Python client. Adjust the examples as needed for your environment, replacing placeholder IDs and demonstration values with real data.