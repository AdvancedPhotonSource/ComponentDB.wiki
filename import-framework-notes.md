# Import Framework Overview

The import framework provides a mechanism for creating, comparing, updating, and deleting CDB domain objects from Excel spreadsheets, and writing domain objects to Excel spreadsheets.  That includes "official" CDB domains like inventory, catalog, machine design and the cable analogs cable inventory, cable catalog, and cable design, as well as "supplemental" domains like locations and sources.

The framework includes generic view components for the import and export wizards, and Java controller classes that handle requests from the wizard views, processing the input Excel file and manipulating domain objects as specified by the wizard.  The view components and Java class framework are described in more detail below.

## Import/Export Wizard Views

The import and export wizard views live in the following locations:

* _views/item/private/importWizard/importWizard.xhtml_
* _views/item/private/exportWizard/exportWizard.xhtml_

Each wizard directory includes a "templates" subdirectory that includes the definition for of the wizard's tabs.  The tabs are pretty simple and self-explanatory.

### domain-specific view requirements

To use the import or export wizards for a particular domain, import.xhtml and export.xhtml files are created in the directory for the domains views.  For example, the cable design domain view directory views/itemDomainCableDesign contains those files for opening the corresponding wizard view for that domain.  This is covered in the task-oriented document link below [adding import support for a CDB domain](https://github.com/AdvancedPhotonSource/ComponentDB/wiki/adding-import-support-for-a-CDB-domain)

## Import/Export Java Class Framework

The wizard controller and import helper framework classes are in subdirectories of the base package gov.anl.aps.cdb.portal.import_export.  Here is a brief description of important classes and hierarchies:

* _ItemDomainImportWizard.java_ - This is a simple view controller for the import wizard gui.  It provides models for the view components, and its primary responsibility is dispatching actions to its import helper object, described in more detail below.

* _ItemDomainExportWizard.java_ - Similar to the import wizard controller, this is a simple view controller for the export wizard gui, providing models for view components and dispatching actions to its helper.

* _ImportHelperBase.java_ - This is the key class of the Java import framework.  It's a bit bloated, as the requirements have evolved, but it gets the job done.  It provides the "engine" for the import and export processes, reading/writing the Excel spreadsheet file and coordinating actions on the domain objects.  To provide a new import or export spreadsheet format for a particular domain, a new subclass of ImportHelperBase is created.  The main responsibilities of that subclass are described in more detail below.

* _ColumnSpec.java_ - One of the primary responsibilities of the helper subclass is to specify the columns utilized in the spreadsheet format.  To do this, the method override initColumnSpecs() returns a list of ColumnSpec objects, one for each column in the spreadsheet.  The column spec maps a column in the spreadsheet to a bean property (method) on the domain object.  This is the base class of a hierarchy which specialized subclasses for handling different types like boolean, float, integer, and string values, as well as an IdRefColumnSpec hierarchy for referring to objects in other domains by id or name.  A CustomColumnSpec base class allows new column spec implementations to be developed for specific purposes.

* _InputHandler.java_ - InputHandler subclasses handle the parsed value for a column.  The key methods in doing so are handleInput(), which is passed the Excel library row object, a map of cell values, and a map of named objects parsed for the row, and updateEntity(), which applies the parsed data to a domain object.  The InputHandler hierarchy mirrors the ColumnSpec hierarchy.  The ColumnSpec abstract method getInputHandler() returns the appropriate handler for the column.  Many InputHandler subclasses are derived from the intermediate base class SimpleInputHandler, which uses reflection in updateEntity() to invoke methods on the domain class (specified in the ColumnSpec definition) to apply values parsed from the input spreadsheet.

* _OutputHandler.java_ - Analogous to the InputHandler for importing data, the OutputHandler generates cell values in handleOutput() for spreadsheet columns.  Each ColumnSpec returns its OutputHandler via getOutputHandler().  The default output handler, SimpleOutputHandler, uses reflection in getColumnValue() to call a method (specified in the ColumnSpec definition) on the domain object to retrieve a value for the output column.

### domain-specific Java requirements


# Specific Import Framework Tasks

[[adding import support for a CDB domain]]

[[adding export, transfer, update, and delete support for a CDB domain]]

[[adding an additional import format for a CDB domain]] 

