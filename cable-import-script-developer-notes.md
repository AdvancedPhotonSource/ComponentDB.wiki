# Cable Import Script Overview

This page describes the Python script created to assist with importing cable plant data to CDB.  The script reads a "Kabel workbook", an Excel workbook created by the R&I team, performs validation, and generates an output workbook with multiple tabs for importing data to CDB (and comparing kabel workbook data to items that already exist in CDB).  The R&I team is creating many of these workbooks, each containing a subset of the cables for a particular technical system.  Dam Stasic is the kabel workbook owner/expert.

The code is contained in a single Python file for simplicity.  As requirements have evolved, the number of classes has grown and it is fairly large.  It could be broken out into separate modules if we wanted to create other Python scripts with similar capabilities.

The main purpose of this document is not to give comprehensive documentation for the script, but it is intended to identify the import classes in the script and point a developer in the right direction for making some change in functionality.

# Script Location and Links

The script is located in the [ComponentDB github repo](https://github.com/AdvancedPhotonSource/ComponentDB/tree/master/tools/developer_tools/utilities/cable_import) in the directory _tools/developer_tools/utilities/cable_import_

This wiki also contains a couple of documents intended for script users.  The first gives details about running the script including command line parameters and config file options.  The second was created for Ned to describe how to set up a pycharm project for running the script.

* [running the preimport script](https://github.com/AdvancedPhotonSource/ComponentDB/wiki/running-the-preimport-script)
* [setting up pycharm project for preimport script](https://github.com/AdvancedPhotonSource/ComponentDB/wiki/setting-up-pycharm-project-for-preimport-script)

# Script Inputs, Processing, and Outputs

Before we dive into the script, it is important to say a bit more about the kabel workbook input file, how it is processed by the script, and the contents of the output workbook.

## Kabel Workbook Input File

Before we dive into the script, it would be good to give a brief overview of the kabel workbook input file.  It is an Excel (xlsx) file that contains multiple sheets

## Script Processing

## Output Workbook Contents

# Key Cable Import Script Concepts

As mentioned already, the requirements for the script changed radically from its inception to its current incarnation.  I'm sure there are simplifications that could be made, but hopefully this section will help a developer understand the key parts of the script.
