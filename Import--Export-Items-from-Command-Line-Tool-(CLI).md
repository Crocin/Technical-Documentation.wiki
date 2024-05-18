# Import/Export Items from Command Line Tool (CLI)
Developers with Admin privileges import/export items using the Backbase CLI Tools.

## Table of contents
- [Log In as Administrator] (#Log In as Administrator)
- [Installation of the CLI Tool](#)
- [Import Items From a Widget](#)
- [Commands to Import/Export Items](#)
- [Glossary](#)

# Log In as Administrator
## To login as an Administrator refer the below sections:
* Overview of Backbase CXP.
* Configuration Guide to install the different modules of Backbase CXP.
* Development Guide to customize the different Backbase CXP modules and CXP Web Client.
* Installation Guide to install the different Backbase CXP modules.
* CXP Manager Guide User Guide for CXP Manager targeted to an audience of business users.
* References for Backbase CXP in tabular form.

# Installation of the CLI Tool
To install the Tool developers, need the jar file.

`importer-5.6.0-SNAPSHOT-jar-with-dependencies.jar file`

Refer to the Backbase CXP 5,6.0-SNAPSHOT topic for package instructions.



# Import Items From A Widget

To import a single item, developers run the command from the class path:

`java -jar {importertoolfilename} {command} -a {path/archivefilename.zip} -s {serverurl} -u {username} -p {password} -P {portalname1,portalname2}`

**Mandatory and Optional Parameters**

`P            Optional parameter. List the portal names or item names separated by comma (,)`

 `a            Mandatory parameter. a indicates the path to the archive imported.`
 
 `s            Mandatory parameter. s indicates the URL of the server performing the import or export.`
 
 `u and p      Mandatory parameters. u and p indicate the credentials `

The command works when the mandatory parameters are present. The order of the parameters is irrelevant.


# Commands To Import/Export Items 

* Export Portal
Exports the Portal with Content

* Export Portal Model
Exports the model XML of the portal.

* Export Page
Exports a Master page.

* Export Widget
Exports a widget

* Export Layout
Exports a layout or container

* Import Portal Model
Imports a portal XML model

* Import Archive
Imports an archive. The archive contains any of the elements as portal, page, and so on that developers want to export.



# Glossary
Refer the Glossary of the Backbase CXP 5.6.0SNAPSHOT document.













