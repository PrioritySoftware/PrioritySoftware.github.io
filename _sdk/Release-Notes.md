---
title: Release Notes and Change Log
group: Release Notes
tags: 'Priority_SDK'
---

## SDK 26.1

### November 2026

- [Data privileges](Creating-your-Triggers#data-privileges-in-pre-form-triggers): a PRE-FORM trigger can now combine a form's data privilege conditions with OR instead of AND, using the `:$.DATAPRIVOR.T` variable. Available from version 26.0.
- [MAILMSG](Send-Mail) now supports a separate message number for the email subject line, instead of using the message body as the subject.
- [UPDATE with a subquery](Additions-to-SQL-Commands): the UPDATE command can now take its values from a subquery in the FROM clause, replacing the need for cursors when updating a table based on query results from other tables.

## SDK 26.0

### August 2026

- Clarified that [form interfaces](Interfaces) fire all relevant form triggers, simulating user data entry.

### June 2026

- Significantly expanded the [VSCode Extension](VSCode-Extension) documentation, with dedicated pages for [editing](VSCode-Editing), [development](VSCode-Development), [features](VSCode-Features), and [WINDBI](VSCode-WINDBI).
- Updated [SHELLEX](Interact-with-External-Systems) documentation to reflect v24.1 security restrictions: SHELLEX now only runs on files within Priority folders and no longer opens URLs in the browser.

### April 2026

- Added [WSCLIENT](WSCLIENT) examples for various HTTP request types, including multipart/form-data.
- Added a brief explanation of the CLIENT procedure step type in [Procedure Steps](Procedure-Steps).
- [CRPTUTIL](Encrypting-Data): Added warning that running *Reset Priority Connect Data* regenerates the encryption key, making previously encrypted data unrecoverable.

## SDK 25.1

### February 2026

- Updated documentation and examples of [interfaces](Execute-FormLoads) to indicate that the message file is optional and can be replaced with an empty string.

### January 2026

- Reworked documentation of [WINHTML](WINHTML) syntax: '-d' and '-dQ' are two distinct modes that support different syntax options.

### Version Release (December 2025)

- WSCLIENT can now receive responses in SOAP/xml format.
- [UPSERT](Additions-to-SQL-Commands) combines an attempt to UPDATE a record with a fallback of INSERTing it if it does not exist.
- [JSON exports](Load-XML-JSON) now follow the structure of parsed files. 

## SDK 25.0

### November 2025

- [Heavy Query Monitoring](Monitoring-Performance) provides a log of queries of exceptional length (minimum length determined by constant). Use it to monitor performance issues in the system.

### September 2025

- Fixed the example in [Dynamic Column Titles](Dynamic-Column-Titles) and added an explanation how to hide columns dynamically.

## SDK 24.1

### Decmeber 2024

- Moved external variables (mistakenly shown with WINRUN) to [WINACTIV/ACTIVATE/ACTIVATF](Run-Procedure-SQLI).
- Added example of how to use external variables when running a procedure, and restrucutred the page for better readibility.
- When reading XML, [XMLPARSE](XMLPARSE) now supports reading up to 45000 characters from a single tag in versions 23.1 and up.  
- Added an example of how you can convert a Base64 file encoded in text in JSON/XML after reading it using XMLPARSE.

## SDK 24.0

### September 2024

- Reorganized form columns with functionality dependent on keywords in the column name under [Keyword Columns](Form-Columns#Keyword-Columns). Added the keywords for URL and email columns.
- Clarified requirements for Priority Talk integration (bell icon). 
- Further expanded on working with files in [Priority Cloud](Priority-Cloud).
- To further support work in the cloud, replaced hardcoded file paths to system folders (e.g. '../../system/load) in code examples to using SYSPATH for creating these paths (e.g. <CODE>SYPATH('LOAD', 1)</CODE>).


### July 2024

- Added documentation for undocumented '-i' option for [interfaces](Execute-Formloads), which lets you run an interface directly on a file.
Also added additional examples of interfaces.

### June 2024

- Documentation: Split file-based interfaces between [plain text](Load-Plain-Text) and [XML/JSON](Load-XML-JSON) files.
- Additional information added on how XML tags are structured and used.
- Added information on how to record [revisions codes](Installing-Customizations#additional-information-for-specific-modification-codes) that are not added automatically - TAKEWORDTMPL and TAKEHELP.

## SDK 23.1

### April 2024

- Added an undocumented mathmatical function POW(m, n) to [Scalar Expressions](Scalar-Expressions). Use it to calculate exponents with REAL numbers.
- Added an explanation of current limitations when exporting with JSON interfaces.
- Added a warning that cursors cannot be used in combined (e.g. POST-UPD-INS) form triggers.
- Clarified that EXL2TXT only works on the first sheet in an Excel file.

### December 2023

- New subsection in [Form Columns](Form-Columns): Adding columns to a reconciliation (split) form.

### October 2023

- <del>New option to upload and download files from an external SFTP using [WSCLIENT](WSCLIENT) </del>
- <ins>New option to upload and download files from an external SFTP with the new [SFTPCLNT](SFTPCLNT) </ins>
- New [section](VSCode-Extension) on installing the new Priority VSCode extension.
- Documented options for running FILELIST against the STACK_ERR table, as well as on changes to how it works on the public cloud (AWS).
- Added a sub-page to release notes listing all entities removed from the system as part of a version upgrade. You can find it [here](Removed-Entities)



## SDK 23.0

### July 2023

- Documented a new option for DTOA parsing - 'WW' for outputting the week in the current year.

### June 2023

- Moved [Filters](Filters) to a separate section and organized them. Added documention of two additional filters - '-replacef' and '-replacestrbase64'.

### May 2023

- Moved the [Priority Web](Priority-Web) section to a stand-alone page. Added a short guide on how a programmer can access files they created via code in cases where the server machine is inaccessible.
{% if site.output == "web" %} - Added a PDF version of the contents of this website. You can find it [here](https://cdn.priority-software.com/docs/PrioritySDK.pdf).
{% endif %}


### April 2023

- New options when using form interfaces to export data to [XML files](Loading-from-File#working-with-the-parsed-xml-file). The documentation of form interfaces has undergone a significant rewrite as part of this.
- [Documents](Documents) now support using NFILE in the input.
- Referenced the new DEBUGRESTRICTED system constant in [Debug Tools](Debug-Tools)
- New page on development considerations when developing for [Priority Cloud](Priority-Cloud)

## SDK 22.1

### March 2023

- Added more information on the behavior of the CHANGECOUNT variable. 
- Added info on showing zero values in reports in cases where the entire column has null values.
- Clarified that the *Skip Lines* field in the report generator is only relevant for splitting groups into pages when used in a simple report (-1 value only). It can be used for more exact line spacing in Documents.

### February 2023

- Added information on server buffering of log writes to the documentation of the [JOURNAL](Debug-Tools#tabulaini-definitions) program.

### November 2022

- Reverted form limitation for number of participating tables back to 80.
- [ODBC](../ODBC) is now available. Added some more information regarding requirements surrounding the use of the module.

### October 2022

- Removed the sections on Oracle and SQL ODBC. Read about the new and improved ODBC [here](../ODBC).
- Added more information on working with XML/JSON interface files in the web interface.
- Several new options added to the [OAuth2 Defintions](WSCLIENT#authenticating-with-oauth2) form.
- Added a new [Setting Up](Setting-Up) page with information on initial setup of a new development environment. It also contains information on the new option for working as a developer without being assigned to the *tabula* user group.
- Added documentation of the [INSTAG](XMLPARSE#inserting-data-into-an-xml-tag) function for inserting data into an XML file.
- Added more examples for [WINHTML](WINHTML#executing-the-document) for outputting a single document.

## SDK 22.0

## September 2022

- Documented the following [SQL Functions](SQL-Functions-Variables) - SQL.CLOUDURL, SQL.REGNAME, SQL.HOSTING, SQL.ORACLE
- Clarification that the *unbase64* filter expects unicode input.
- Added the size limit of tags read by XMLPARSE.

### August 2022

- User identifcation via Priority Lite is now deprecated and was removed from the SDK.

### May 2022

- Clarified that decimal seperator used in JSON files must be a decimal point.
- Added a note that the WINHTML option [-format](WINHTML#winhtml-parameters) is only available when printing a single document with **-v**.

### April 2022

- Added [NEWATTACH](Scalar-Expressions#strings) - a function that returns a valid name for a new folder.
- Added support for encoding unicode text files as [QR Codes](Report-Columns#displaying-qr-codes).

## SDK 21.1 

### Feb 2022

- Added base64 encode and decode [filters](Filters#base64)
- Added **delnl** [filter](Filters#file-formatting)
- Some clarifications on the encoding of the infile used with [WSCLIENT](WSCLIENT)

### Jan 2022

- Published the SDK in the Developer Portal!
- Added site search (powered by Algolia).
- Major rewrite on [outputting documents](Documents), focusing on how to use the WINHTML program and its various parameters.
- Moved some topics from the Advanced Programming Tools into more fitting sections.
- Minor tweaks and corrections.