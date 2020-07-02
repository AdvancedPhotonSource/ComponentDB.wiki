The core metadata framework allows a metadata property type to be defined for a particular CDB domain class.  The idea is that the metadata property will contain common fields for that domain object, beyond the core attributes managed for CDB items like name, description, identifiers, etc.

For example, the core metadata property for the cable catalog domain includes fields like documentation URL, image URL, weight, diameter, heat limit, bend radius, etc.  We use the fields to capture information during the import process to further describe the cable catalog items.

The framework displays the core metadata fields and their values on the detailed item view page, and also allows the fields to be displayed as columns in the domain's list view.  

Most of the framework is provided in the ItemController class.

To add a core metadata property for a domain class, simply override the method initializeCoreMetadataPropertyInfo() in the controller class.  Here is an example from ItemDomainCableDesignController:
<pre>
    @Override
    protected ItemCoreMetadataPropertyInfo initializeCoreMetadataPropertyInfo() {
        ItemCoreMetadataPropertyInfo info = new ItemCoreMetadataPropertyInfo("Cable Design Metadata", CABLE_DESIGN_INTERNAL_PROPERTY_TYPE);
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_EXT_CABLE_NAME_KEY, "Ext Cable Name", "External cable name (e.g., from CAD or routing tool).", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_IMPORT_CABLE_ID_KEY, "Import Cable ID", "Import cable identifier.", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_ALT_CABLE_ID_KEY, "Alt Cable ID", "Alternate (e.g., group-specific) cable identifier.", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_LEGACY_QR_ID_KEY, "Legacy QR ID", "Legacy QR identifier, e.g., for cables that have already been assigned a QR code.", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_LAYING_KEY, "Laying", "Laying style e.g., S=single-layer, M=multi-layer, T=triangular, B=bundle", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_VOLTAGE_KEY, "Voltage", "Voltage aplication e.g., COM=communication, CTRL=control, IW=instrumentation, LV=low voltage, MV=medium voltage", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_ENDPOINT1_DESC_KEY, "Endpoint1 Desc", "Endpoint details useful for external editing.", ItemCoreMetadataFieldType.STRING, "");
        info.addField(ItemDomainCableDesign.CABLE_DESIGN_PROPERTY_ENDPOINT2_DESC_KEY, "Endpoint2 Desc", "Endpoint details useful for external editing.", ItemCoreMetadataFieldType.STRING, "");
        return info;
    }
</pre>


For each key, the key name, key field label, field description, and field type are specified in the constructor.  Supported fidld types include STRING, NUMERIC, and URL.  These are used for displaying and editing the field value.

Then, you can set and get the field values using set/getCoreMetadataPropertyFieldValue() in the domain class's accessor methods.  Here is an example from ItemDomainCableDesign:
<pre>
    public String getLaying() throws CdbException {
        if (laying == null) {
            laying = getCoreMetadataPropertyFieldValue(CABLE_DESIGN_PROPERTY_LAYING_KEY);
        }
        return laying;
    }

    public void setLaying(String l) throws CdbException {
        laying = l;
        setCoreMetadataPropertyFieldValue(CABLE_DESIGN_PROPERTY_LAYING_KEY, l);
    }
</pre>

Each core metadata field that you define MUST have settings keys added to the domain settings class and the corresponding settings database table.  This is unfortunately a messy, copy-paste endeavor.  Here are the individual items that must be added to the settings class for a given core metadata key.  This is an example from ItemDomainCableDesignSettings:

===display setting key constant===
This is the key for the display setting in the "setting_type" database table.
<pre>
private static final String DisplayLayingSettingTypeKey = "ItemDomainCableDesign.List.Display.Laying";
</pre>

===filter setting key constant===
This is the key for the filter setting in the "setting_type" database table.
<pre>
private static final String FilterLayingSettingTypeKey = "ItemDomainCableDesign.List.FilterBy.Laying";
</pre>

===instance variables to hold setting value===
These variables hold the display and filter settings selection for the key.
<pre>
protected Boolean layingDisplay = null;
protected String layingFilter = null;
</pre>

===accessor methods for each instance variable===
<pre>
    public boolean isLayingDisplay() {
        return layingDisplay;
    }

    public void setLayingDisplay(boolean layingDisplay) {
        this.layingDisplay = layingDisplay;
    }

    public String getLayingFilter() {
        return layingFilter;
    }

    public void setLayingFilter(String layingFilter) {
        this.layingFilter = layingFilter;
    }
</pre>

===handle display and filter keys in updateSettingsFromSettingTypeDefaults()===
<pre>
layingDisplay = Boolean.parseBoolean(settingTypeMap.get(DisplayLayingSettingTypeKey).getDefaultValue());
layingFilter = settingTypeMap.get(FilterLayingSettingTypeKey).getDefaultValue();
</pre>

===handle display and filter keys in updateSettingsFromSessionSettingEntity()===
<pre>
layingDisplay = settingEntity.getSettingValueAsBoolean(DisplayLayingSettingTypeKey, layingDisplay);
layingFilter = settingEntity.getSettingValueAsString(FilterLayingSettingTypeKey, layingFilter);
</pre>

===handle display and filter keys in saveSettingsForSessionSettingEntity()===
<pre>
settingEntity.setSettingValue(DisplayLayingSettingTypeKey, layingDisplay);
settingEntity.setSettingValue(FilterLayingSettingTypeKey, layingFilter);
</pre>