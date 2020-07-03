==overview==

The Python pre-import script transforms custom Excel spreadsheet formats to the standard CDB import formats for CDB domains.  It was developed to support the cable data collection process at APS, but might serve as a starting point for similar projects elsewhere.

The framework provides base classes that are overridden to provide pre-import support for a particular domain, PreImportHelper and OutputObject.  The steps to add support for a domain are:

1. create PreImportHelper subclass

2. create OutputObject subclass

Each is described in more detail below.

==1. create PreImportHelper subclass==

==2. create OutputObject subclass==