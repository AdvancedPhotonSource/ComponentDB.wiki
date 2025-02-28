Below is the reorganized Section 3 of the documentation. In each subsection we list every function call (i.e. every endpoint) provided by that API class, with a brief example wrapped in try/except using the factory’s exception parser. (For brevity, many examples use dummy values; adjust these as needed for your environment.)

---

## 3. Using the API Endpoints

The generated Python client organizes endpoints into separate API classes. Each subsection below corresponds to one API class (for example, `AppItemsApi`, `ItemApi`, `PropertyTypeApi`, etc.) and includes example calls for every function exposed by that API. All calls are made after successful authentication via the factory.

---

### 3.1 AppItemsApi

- **create_app(new_app)**  
  *Endpoint:* `PUT /api/AppItems/create`  
  *Example:*

```python
from cdbApi import NewAppInformation

new_app = NewAppInformation(
    name="My New App",
    description="A sample application",
    technicalSystemList=[],  # List of ItemCategory objects
    typeList=[]              # List of ItemType objects
)

try:
    created_app = cdb_api_factory.get_app_items_api().create_app(new_app)
    print("Created App Item:", created_app)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.2 CableCatalogItemsApi

- **get_cable_catalog_item_list()**  
  *Endpoint:* `GET /api/CableCatalogItems/all`

```python
try:
    catalog_list = cdb_api_factory.get_cable_catalog_items_api().get_cable_catalog_item_list()
    print("Cable Catalog Item List:", catalog_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_catalog_item_by_id(id)**  
  *Endpoint:* `GET /api/CableCatalogItems/ById/{id}`

```python
try:
    catalog_item = cdb_api_factory.get_cable_catalog_items_api().get_cable_catalog_item_by_id(100)
    print("Cable Catalog Item by ID:", catalog_item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_catalog_item_by_name(name)**  
  *Endpoint:* `GET /api/CableCatalogItems/ByName/{name}`

```python
try:
    catalog_item = cdb_api_factory.get_cable_catalog_items_api().get_cable_catalog_item_by_name("CableName")
    print("Cable Catalog Item by Name:", catalog_item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.3 CableDesignItemsApi

- **add_or_update_cable_design(...params...)**  
  *Endpoint:* `POST /api/CableDesignItems/CableDesignAddUpdate`  
  *(Pass query parameters as arguments.)*

```python
try:
    # Example call with dummy parameters.
    cable_design = cdb_api_factory.get_cable_design_items_api().add_or_update_cable_design(
        id=0, name="Design A", alternateName="Alt A", description="Sample cable design",
        itemProjectIds=[101, 102], technicalSystemIds=[201], cableTypeId=1,
        end1MachineDesignId=301, end1DevicePortName="DP1", end1ConnectorName="C1",
        end2MachineDesignId=302, end2DevicePortName="DP2", end2ConnectorName="C2"
    )
    print("Cable Design:", cable_design)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_metadata(cableDesignId)**  
  *Endpoint:* `GET /api/CableDesignItems/CableDesignMetadata/{cableDesignId}`

```python
try:
    metadata = cdb_api_factory.get_cable_design_items_api().get_cable_design_metadata(10)
    print("Cable Design Metadata:", metadata)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_cable_design_metadata(metadata_instance)**  
  *Endpoint:* `POST /api/CableDesignItems/CableDesignMetadataUpdate`

```python
try:
    # Assume metadata_instance is an instance of ItemDomainCableDesignMetadata.
    updated_metadata = cdb_api_factory.get_cable_design_items_api().update_cable_design_metadata(metadata_instance)
    print("Updated Cable Design Metadata:", updated_metadata)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_cable_type_id(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/UpdateCableTypeId`

```python
try:
    # Assume cable_design_assigned_item_info is properly created.
    result = cdb_api_factory.get_cable_design_items_api().update_cable_type_id(cable_design_assigned_item_info)
    print("Updated Cable Type ID:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **clear_cable_type(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/ClearCableType`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().clear_cable_type(cable_design_assigned_item_info)
    print("Cleared Cable Type:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_assigned_inventory_name(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/UpdateAssignedInventoryName`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().update_assigned_inventory_name(cable_design_assigned_item_info)
    print("Updated Assigned Inventory Name:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_assigned_inventory_id(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/UpdateAssignedInventoryId`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().update_assigned_inventory_id(cable_design_assigned_item_info)
    print("Updated Assigned Inventory ID:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **clear_assigned_inventory(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/ClearAssignedInventory`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().clear_assigned_inventory(cable_design_assigned_item_info)
    print("Cleared Assigned Inventory:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_installation_status(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/UpdateInstallationStatus`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().update_installation_status(cable_design_assigned_item_info)
    print("Updated Installation Status:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_connection_list(cableDesignId)**  
  *Endpoint:* `GET /api/CableDesignItems/ConnectionList/{cableDesignId}`

```python
try:
    connection_list = cdb_api_factory.get_cable_design_items_api().get_cable_design_connection_list(10)
    print("Cable Design Connection List:", connection_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_item_list(includeConnections=False)**  
  *Endpoint:* `GET /api/CableDesignItems/all`

```python
try:
    design_list = cdb_api_factory.get_cable_design_items_api().get_cable_design_item_list(includeConnections=False)
    print("Cable Design Item List:", design_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_item_by_id(id)**  
  *Endpoint:* `GET /api/CableDesignItems/ById/{id}`

```python
try:
    design_item = cdb_api_factory.get_cable_design_items_api().get_cable_design_item_by_id(20)
    print("Cable Design Item by ID:", design_item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_item_by_name(name)**  
  *Endpoint:* `GET /api/CableDesignItems/ByName/{name}`

```python
try:
    design_item = cdb_api_factory.get_cable_design_items_api().get_cable_design_item_by_name("DesignName")
    print("Cable Design Item by Name:", design_item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_design_id_list(request_obj)**  
  *Endpoint:* `POST /api/CableDesignItems/IdList`

```python
try:
    # Assume request_obj is an instance of ItemDomainCableDesignIdListRequest.
    id_list = cdb_api_factory.get_cable_design_items_api().get_cable_design_id_list(request_obj)
    print("Cable Design ID List:", id_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_cable_type_name(cable_design_assigned_item_info)**  
  *Endpoint:* `POST /api/CableDesignItems/UpdateCableTypeName`

```python
try:
    result = cdb_api_factory.get_cable_design_items_api().update_cable_type_name(cable_design_assigned_item_info)
    print("Updated Cable Type Name:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.4 ComponentCatalogItemsApi

- **add_catalog_element(catalogItemId, new_catalog_element_info)**  
  *Endpoint:* `PUT /api/ComponentCatalogItems/createElement/{catalogItemId}`

```python
try:
    # Assume new_catalog_element_info is an instance of NewCatalogElementInformation.
    element = cdb_api_factory.get_component_catalog_items_api().add_catalog_element(123, new_catalog_element_info)
    print("Catalog Element Added:", element)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **create_catalog(new_catalog_info)**  
  *Endpoint:* `PUT /api/ComponentCatalogItems/create`

```python
try:
    # Assume new_catalog_info is an instance of NewCatalogInformation.
    catalog = cdb_api_factory.get_component_catalog_items_api().create_catalog(new_catalog_info)
    print("Catalog Item Created:", catalog)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.5 ComponentInventoryItemsApi

- **create_inventory(new_inventory)**  
  *Endpoint:* `PUT /api/ComponentInventoryItems/create`

*(Example provided in section 3.3 above.)*

---

### 3.6 ConnectorTypesApi

- **get_connector_type_list()**  
  *Endpoint:* `GET /api/ConnectorTypes/all`

*(Example provided in section 3.4 above.)*

- **get_connector_type_by_id(id)**  
  *Endpoint:* `GET /api/ConnectorTypes/ById/{id}`

```python
try:
    connector = cdb_api_factory.get_connector_types_api().get_connector_type_by_id(5)
    print("Connector Type by ID:", connector)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_connector_type_by_name(name)**  
  *Endpoint:* `GET /api/ConnectorTypes/ByName/{name}`

```python
try:
    connector = cdb_api_factory.get_connector_types_api().get_connector_type_by_name("TypeName")
    print("Connector Type by Name:", connector)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_connector_type_id_list(request_obj)**  
  *Endpoint:* `POST /api/ConnectorTypes/IdList`

```python
try:
    # Assume request_obj is an instance of ConnectorTypeIdListRequest.
    id_list = cdb_api_factory.get_connector_types_api().get_connector_type_id_list(request_obj)
    print("Connector Type ID List:", id_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.7 DomainApi

- **get_allowed_entity_type_list(id)**  
  *Endpoint:* `GET /api/Domains/ById/{id}/EntityTypes`

```python
try:
    allowed_types = cdb_api_factory.get_domain_api().get_allowed_entity_type_list(1)
    print("Allowed Entity Types:", allowed_types)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_domain_type_list(id)**  
  *Endpoint:* `GET /api/Domains/ById/{id}/Types`

```python
try:
    domain_types = cdb_api_factory.get_domain_api().get_domain_type_list(1)
    print("Domain Types:", domain_types)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_item_category_by_id(id)**  
  *Endpoint:* `GET /api/Domains/Category/ById/{id}`

```python
try:
    category = cdb_api_factory.get_domain_api().get_item_category_by_id(10)
    print("Item Category by ID:", category)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_item_category_allowed_types(id)**  
  *Endpoint:* `GET /api/Domains/Category/ById/{id}/Types`

```python
try:
    allowed_categories = cdb_api_factory.get_domain_api().get_item_category_allowed_types(10)
    print("Allowed Categories for Item Category:", allowed_categories)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_item_type_by_id(id)**  
  *Endpoint:* `GET /api/Domains/Type/ById/{id}`

```python
try:
    item_type = cdb_api_factory.get_domain_api().get_item_type_by_id(20)
    print("Item Type by ID:", item_type)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_item_type_allowed_types(id)**  
  *Endpoint:* `GET /api/Domains/Type/ById/{id}/Categories`

```python
try:
    allowed_item_types = cdb_api_factory.get_domain_api().get_item_type_allowed_types(20)
    print("Allowed Categories for Item Type:", allowed_item_types)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_domain_list()**  
  *Endpoint:* `GET /api/Domains/all`

```python
try:
    domains = cdb_api_factory.get_domain_api().get_domain_list()
    print("Domain List:", domains)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_domain_by_id(id)**  
  *Endpoint:* `GET /api/Domains/ById/{id}`

```python
try:
    domain = cdb_api_factory.get_domain_api().get_domain_by_id(1)
    print("Domain by ID:", domain)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_domain_by_name(name)**  
  *Endpoint:* `GET /api/Domains/ByName/{name}`

```python
try:
    domain = cdb_api_factory.get_domain_api().get_domain_by_name("DomainName")
    print("Domain by Name:", domain)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_domain_category_list(id)**  
  *Endpoint:* `GET /api/Domains/ById/{id}/Categories`

```python
try:
    domain_categories = cdb_api_factory.get_domain_api().get_domain_category_list(1)
    print("Domain Category List:", domain_categories)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.8 DownloadsApi (Additional Function)

- **get_download_by_property_value_id(propertyValueId)**  
  *Endpoint:* `GET /api/Downloads/PropertyValue/{propertyValueId}`

```python
try:
    file_data = cdb_api_factory.get_downloads_api().get_download_by_property_value_id(50)
    print("Downloaded File Data:", file_data)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.9 ItemApi

*(Only a subset of the numerous functions is shown below. In a complete implementation, refer to the generated client for every function.)*

- **get_item_by_id(id)**  
  *Endpoint:* `GET /api/Items/ById/{itemId}`

```python
try:
    item = cdb_api_factory.get_item_api().get_item_by_id(123)
    print("Item Details:", item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_item_status(id, status_update)**  
  *Endpoint:* `POST /api/Items/UpdateStatus/{itemId}`

```python
from cdbApi import ItemStatusBasicObject

status_update = ItemStatusBasicObject(
    status="Active",
    effectiveFromDate="2025-03-01T00:00:00Z"
)
try:
    updated_status = cdb_api_factory.get_item_api().update_item_status(123, status_update)
    print("Updated Status:", updated_status)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **delete_item_by_id(id)**  
  *Endpoint:* `DELETE /api/Items/DeleteById/{itemId}`

```python
try:
    cdb_api_factory.get_item_api().delete_item_by_id(123)
    print("Item deleted successfully.")
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **upload_document(itemId, file_upload_obj)**  
  *Endpoint:* `POST /api/Items/uploadDocument/{itemId}`

```python
# Assume file_upload_obj is an instance of FileUploadObject.
try:
    result = cdb_api_factory.get_item_api().upload_document(123, file_upload_obj)
    print("Document Uploaded:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **upload_image(itemId, file_upload_obj)**  
  *Endpoint:* `POST /api/Items/uploadImage/{itemId}`

```python
try:
    result = cdb_api_factory.get_item_api().upload_image(123, file_upload_obj)
    print("Image Uploaded:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

*(Other functions such as getItemHierarchy, getItemPermissions, updateItemDetails, etc., follow a similar pattern.)*

---

### 3.10 LocationItemsApi

- **get_location_items_by_name(name)**  
  *Endpoint:* `GET /api/LocationItems/ByName/{name}`

```python
try:
    locations = cdb_api_factory.get_location_items_api().get_location_items_by_name("Warehouse")
    print("Location Items:", locations)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_location_parent(locationItemId, newParentId)**  
  *Endpoint:* `POST /api/LocationItems/UpdateLocationParent/{locationItemId}/{newParentId}`

```python
try:
    updated_location = cdb_api_factory.get_location_items_api().update_location_parent(10, 20)
    print("Updated Location Parent:", updated_location)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_location_item_list()**  
  *Endpoint:* `GET /api/LocationItems/all`

```python
try:
    loc_list = cdb_api_factory.get_location_items_api().get_location_item_list()
    print("Location Item List:", loc_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_inventory_located_here(locationId)**  
  *Endpoint:* `GET /api/LocationItems/InventoryHere/{locationId}`

```python
try:
    inventory_here = cdb_api_factory.get_location_items_api().get_inventory_located_here(5)
    print("Inventory Located Here:", inventory_here)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.11 LogApi

- **get_successful_login_log()**  
  *Endpoint:* `GET /api/Logs/System/LoginInfo`

```python
try:
    logs = cdb_api_factory.get_log_api().get_successful_login_log()
    print("Successful Login Logs:", logs)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_unsuccessful_login_log()**  
  *Endpoint:* `GET /api/Logs/System/LoginWarning`

```python
try:
    warnings = cdb_api_factory.get_log_api().get_unsuccessful_login_log()
    print("Unsuccessful Login Logs:", warnings)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

*(Additional log functions such as getSuccessfulEntityUpdateLog, etc., follow a similar pattern.)*

---

### 3.12 MAARCItemsApi

- **get_maarc_item_by_name(name)**  
  *Endpoint:* `GET /api/MAARCItems/ByName/{name}`

```python
try:
    item = cdb_api_factory.get_maarc_items_api().get_maarc_item_by_name("UniqueItemName")
    print("MAARC Item:", item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **create_maarc_relationship(maarcID, relatedItemId)**  
  *Endpoint:* `PUT /api/MAARCItems/createRelationship/{maarcID}/{relatedItemId}`

```python
try:
    relationship = cdb_api_factory.get_maarc_items_api().create_maarc_relationship(100, 200)
    print("MAARC Relationship Created:", relationship)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_maarc_connection_relationship_list(maarcID)**  
  *Endpoint:* `GET /api/MAARCItems/getMaarcRelationshipList/{maarcID}`

```python
try:
    relationships = cdb_api_factory.get_maarc_items_api().get_maarc_connection_relationship_list(100)
    print("MAARC Connection Relationship List:", relationships)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_maarc_item_by_unique_attributes(name, experimentName, experimentFilePath)**  
  *Endpoint:* `GET /api/MAARCItems/ByUniqueAttributes/{name}/{experimentName}/{experimentFilePath}`

```python
try:
    item = cdb_api_factory.get_maarc_items_api().get_maarc_item_by_unique_attributes("Name", "ExpName", "/path/to/file")
    print("MAARC Item by Unique Attributes:", item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_maarc_item_by_id(id)**  
  *Endpoint:* `GET /api/MAARCItems/ById/{id}`

```python
try:
    item = cdb_api_factory.get_maarc_items_api().get_maarc_item_by_id(100)
    print("MAARC Item by ID:", item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
``}

- **create_maarc(new_maarc_info)**  
  *Endpoint:* `PUT /api/MAARCItems/create`

```python
# Assume new_maarc_info is an instance of NewMAARCInformation.
try:
    created_maarc = cdb_api_factory.get_maarc_items_api().create(new_maarc_info)
    print("Created MAARC Item:", created_maarc)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.13 MachineDesignItemsApi

- **get_machine_design_connector_list(machineId)**  
  *Endpoint:* `GET /api/MachineDesignItems/ConnectorListForMachine/{machineId}`

```python
try:
    connectors = cdb_api_factory.get_machine_design_items_api().get_machine_design_connector_list(10)
    print("Machine Design Connector List:", connectors)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_machine_design_item_list()**  
  *Endpoint:* `GET /api/MachineDesignItems/all`

```python
try:
    design_list = cdb_api_factory.get_machine_design_items_api().get_machine_design_item_list()
    print("Machine Design Item List:", design_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_machine_design_item_by_id(id)**  
  *Endpoint:* `GET /api/MachineDesignItems/ById/{id}`

```python
try:
    design_item = cdb_api_factory.get_machine_design_items_api().get_machine_design_item_by_id(10)
    print("Machine Design Item by ID:", design_item)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **move_machine(mdId, newParentId)**  
  *Endpoint:* `POST /api/MachineDesignItems/moveMachine/{mdId}/{newParentId}`

```python
try:
    result = cdb_api_factory.get_machine_design_items_api().move_machine(10, 20)
    print("Moved Machine:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **create_control_element(new_machine_placeholder_options)**  
  *Endpoint:* `PUT /api/MachineDesignItems/createControlElement`

```python
from cdbApi import NewMachinePlaceholderOptions

new_control = NewMachinePlaceholderOptions(
    name="Control Element",
    alternateName="Ctrl-01",
    description="Control element description",
    projectId=202
)

try:
    control_element = cdb_api_factory.get_machine_design_items_api().create_control_element(new_control)
    print("Created Control Element:", control_element)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **create_control_relationship(new_control_relationship_info)**  
  *Endpoint:* `PUT /api/MachineDesignItems/createControlRelationship`

```python
# Assume new_control_relationship_info is an instance of NewControlRelationshipInformation.
try:
    relationship = cdb_api_factory.get_machine_design_items_api().create_control_relationship(new_control_relationship_info)
    print("Created Control Relationship:", relationship)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_control_hierarchy_for_machine_element(machineId)**  
  *Endpoint:* `GET /api/MachineDesignItems/controlRelationshipHierarchyForMachine/{machineId}`

```python
try:
    hierarchy = cdb_api_factory.get_machine_design_items_api().get_control_hierarchy_for_machine_element(10)
    print("Control Hierarchy:", hierarchy)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_machine_design_items_by_name(name)**  
  *Endpoint:* `GET /api/MachineDesignItems/ByName/{name}`

```python
try:
    items = cdb_api_factory.get_machine_design_items_api().get_machine_design_items_by_name("MachineName")
    print("Machine Design Items by Name:", items)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_machine_design_items_by_name_pattern(namePattern)**  
  *Endpoint:* `GET /api/MachineDesignItems/ByNamePattern/{namePattern}`

```python
try:
    items = cdb_api_factory.get_machine_design_items_api().get_machine_design_items_by_name_pattern("Pattern")
    print("Machine Design Items by Name Pattern:", items)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_housing_hierarchy_by_id(itemId)**  
  *Endpoint:* `GET /api/MachineDesignItems/ById/{itemId}/HousingHierarchy`

```python
try:
    hierarchy = cdb_api_factory.get_machine_design_items_api().get_housing_hierarchy_by_id(10)
    print("Housing Hierarchy:", hierarchy)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_detailed_md_search_results(searchText)**  
  *Endpoint:* `GET /api/MachineDesignItems/DetailedMachineDesignSearch/{searchText}`

```python
try:
    results = cdb_api_factory.get_machine_design_items_api().get_detailed_md_search_results("search text")
    print("Detailed MD Search Results:", results)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **promote_assembly_element_to_machine(promote_info)**  
  *Endpoint:* `POST /api/MachineDesignItems/PromoteMachineElement`

```python
# Assume promote_info is an instance of PromoteMachineElementInformation.
try:
    result = cdb_api_factory.get_machine_design_items_api().promote_assembly_element_to_machine(promote_info)
    print("Promoted Assembly Element:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_representing_assembly_element_for_machine(update_info)**  
  *Endpoint:* `POST /api/MachineDesignItems/UpdateRepresentingAssemblyElementForMachine`

```python
# Assume update_info is an instance of RepresentingAssemblyElementForMachineInformation.
try:
    result = cdb_api_factory.get_machine_design_items_api().update_representing_assembly_element_for_machine(update_info)
    print("Updated Representing Assembly Element:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **unassign_template_from_machine_element(machineId)**  
  *Endpoint:* `POST /api/MachineDesignItems/unassignTemplateFromMachineElement/{machineId}`

```python
try:
    result = cdb_api_factory.get_machine_design_items_api().unassign_template_from_machine_element(10)
    print("Unassigned Template from Machine Element:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **update_assigned_item(update_info)**  
  *Endpoint:* `POST /api/MachineDesignItems/UpdateAssignedItem`

```python
# Assume update_info is an instance of UpdateMachineAssignedItemInformation.
try:
    result = cdb_api_factory.get_machine_design_items_api().update_assigned_item(update_info)
    print("Updated Assigned Item:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **clear_assigned_item(mdItemId)**  
  *Endpoint:* `POST /api/MachineDesignItems/ClearAssignedItem/{mdItemId}`

```python
try:
    result = cdb_api_factory.get_machine_design_items_api().clear_assigned_item(10)
    print("Cleared Assigned Item:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.14 PropertyTypeApi

- **get_all()**  
  *Endpoint:* `GET /api/PropertyTypes/all`

```python
try:
    types = cdb_api_factory.get_property_type_api().get_all()
    print("All Property Types:", types)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_inventory_status_property_type()**  
  *Endpoint:* `GET /api/PropertyTypes/inventoryStatusPropertyType`

```python
try:
    inv_status = cdb_api_factory.get_property_type_api().get_inventory_status_property_type()
    print("Inventory Status Property Type:", inv_status)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **add_allowed_value(id, allowed_value)**  
  *Endpoint:* `PUT /api/PropertyTypes/ById/{id}/AllowedValue`

```python
# Assume allowed_value is an instance of AllowedPropertyValue.
try:
    result = cdb_api_factory.get_property_type_api().add_allowed_value(1, allowed_value)
    print("Added Allowed Value:", result)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_type_by_id(id)**  
  *Endpoint:* `GET /api/PropertyTypes/ById/{id}`

```python
try:
    prop_type = cdb_api_factory.get_property_type_api().get_property_type_by_id(1)
    print("Property Type by ID:", prop_type)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_cable_inventory_status_property_type()**  
  *Endpoint:* `GET /api/PropertyTypes/cableInventoryStatusPropertyType`

```python
try:
    cable_status = cdb_api_factory.get_property_type_api().get_cable_inventory_status_property_type()
    print("Cable Inventory Status Property Type:", cable_status)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_control_interface_to_parent_property_type()**  
  *Endpoint:* `GET /api/PropertyTypes/controlInterfaceToParentPropertyType`

```python
try:
    control_prop = cdb_api_factory.get_property_type_api().get_control_interface_to_parent_property_type()
    print("Control Interface to Parent Property Type:", control_prop)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_type_by_name(name)**  
  *Endpoint:* `GET /api/PropertyTypes/ByName/{name}`

```python
try:
    prop_type = cdb_api_factory.get_property_type_api().get_property_type_by_name("Status")
    print("Property Type by Name:", prop_type)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.15 PropertyValueApi

- **get_property_values_by_property_type_id(propertyTypeId)**  
  *Endpoint:* `GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId}`

```python
try:
    values = cdb_api_factory.get_property_value_api().get_property_values_by_property_type_id(1)
    print("Property Values by Type ID:", values)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_values_by_property_type_id_and_value(propertyTypeId, propertyValue)**  
  *Endpoint:* `GET /api/PropertyValues/ByPropertyTypeId/{propertyTypeId}/AndValue/{propertyValue}`

```python
try:
    values = cdb_api_factory.get_property_value_api().get_property_values_by_property_type_id_and_value(1, "Active")
    print("Property Values by Type ID and Value:", values)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_value_history(id)**  
  *Endpoint:* `GET /api/PropertyValues/ById/{id}/History`

```python
try:
    history = cdb_api_factory.get_property_value_api().get_property_value_history(5)
    print("Property Value History:", history)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_value_metadata(id)**  
  *Endpoint:* `GET /api/PropertyValues/ById/{id}/Metadata`

```python
try:
    metadata = cdb_api_factory.get_property_value_api().get_property_value_metadata(5)
    print("Property Value Metadata:", metadata)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **delete_property_by_id(propertyValueId)**  
  *Endpoint:* `DELETE /api/PropertyValues/DeleteById/{propertyValueId}`

```python
try:
    cdb_api_factory.get_property_value_api().delete_property_by_id(5)
    print("Property Value deleted successfully.")
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **add_or_update_property_value_metadata_by_map(id, metadata_map)**  
  *Endpoint:* `POST /api/PropertyValues/ById/{id}/AddUpdateMetadata`

```python
try:
    # metadata_map is a dictionary of key/value pairs.
    metadata_list = cdb_api_factory.get_property_value_api().add_or_update_property_value_metadata_by_map(5, {"key": "value"})
    print("Updated Metadata:", metadata_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_property_value(id)**  
  *Endpoint:* `GET /api/PropertyValues/ById/{id}`

```python
try:
    prop_val = cdb_api_factory.get_property_value_api().get_property_value(5)
    print("Property Value:", prop_val)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.16 SearchApi

- **search_entities(search_options)**  
  *Endpoint:* `POST /api/Search/Entities`

```python
from cdbApi import SearchEntitiesOptions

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

try:
    results = cdb_api_factory.get_search_api().search_entities(search_options)
    print("Search Results:", results)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.17 SourcesApi

- **get_source_list()**  
  *Endpoint:* `GET /api/Sources/all`

```python
try:
    sources = cdb_api_factory.get_sources_api().get_source_list()
    print("Sources:", sources)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_source_by_id(id)**  
  *Endpoint:* `GET /api/Sources/ById/{id}`

```python
try:
    source = cdb_api_factory.get_sources_api().get_source_by_id(1)
    print("Source by ID:", source)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_source_by_name(name)**  
  *Endpoint:* `GET /api/Sources/ByName/{name}`

```python
try:
    source = cdb_api_factory.get_sources_api().get_source_by_name("SourceName")
    print("Source by Name:", source)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_source_id_list(request_obj)**  
  *Endpoint:* `POST /api/Sources/IdList`

```python
try:
    # Assume request_obj is an instance of SourceIdListRequest.
    id_list = cdb_api_factory.get_sources_api().get_source_id_list(request_obj)
    print("Source ID List:", id_list)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.18 TestApi

- **verify_authenticated_1()**  
  *Endpoint:* `GET /api/Test/Auth`

```python
try:
    auth_status = cdb_api_factory.get_test_api().verify_authenticated_1()
    print("Authenticated Test:", auth_status)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **verify_connection()**  
  *Endpoint:* `GET /api/Test/NoAuth`

```python
try:
    connection_status = cdb_api_factory.get_test_api().verify_connection()
    print("No-Auth Test:", connection_status)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_sample_error_message()**  
  *Endpoint:* `GET /api/Test/SampleErrorMessage`

```python
try:
    error_message = cdb_api_factory.get_test_api().get_sample_error_message()
    print("Sample Error Message:", error_message)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

### 3.19 UsersApi

- **get_all_1()**  
  *Endpoint:* `GET /api/Users/all`

```python
try:
    users = cdb_api_factory.get_users_api().get_all_1()
    print("All Users:", users)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_user_by_username(username)**  
  *Endpoint:* `GET /api/Users/ByUsername/{username}`

```python
try:
    user = cdb_api_factory.get_users_api().get_user_by_username("john_doe")
    print("User Info:", user)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_all_groups()**  
  *Endpoint:* `GET /api/Users/allGroups`

```python
try:
    groups = cdb_api_factory.get_users_api().get_all_groups()
    print("All Groups:", groups)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

- **get_group_by_name(groupName)**  
  *Endpoint:* `GET /api/Users/ByGroupName/{groupName}`

```python
try:
    group = cdb_api_factory.get_users_api().get_group_by_name("Admins")
    print("Group Info:", group)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

---

## 4. Error Handling

All API methods raise exceptions that can be parsed using the factory’s utility function. Use the following pattern for error handling:

```python
try:
    result = cdb_api_factory.get_item_api().some_method(...)
except Exception as e:
    print(cdb_api_factory.parseApiException(e))
```

This approach standardizes error messages and facilitates easier debugging.

---

## 5. Additional Notes

- **Method and Model Naming:** Method names (e.g., `create_app`, `get_item_by_id`) and model class names (e.g., `NewInventoryInformation`, `ItemDomainMachineDesign`) are generated from the OpenAPI definition, providing an abstraction over raw HTTP calls.
- **Customization:** The generated client is fully customizable. You can extend models, add request interceptors, or modify the configuration as needed.
- **Reference:** For a full list of endpoints and model details, refer to the OpenAPI document (cdb-openapi-def.yaml citeturn1file0).

---

This documentation serves as a starting guide for developers integrating with the Component Database API using the generated Python client. Adjust and extend these examples as necessary for your project’s specific requirements.