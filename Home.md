Welcome to the com.castsoftware.labs.tools.for.ibm.i wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provides tooling for application running on IBM i, especially when RPG, COBOL and DDS are involved.   

<a name="situation"></a>
# In what situation should you install this extension?
a) When your application contains COBOL programs running on IBM i (aka AS/400, System i), and CL program + DDS400 source code is delivered too.  
Sample source code delivery:   
![Sample COBOL , CL and DDS400 source code delivered](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/source_files_delivered.png)   
b) When your application contains RPG IV source code, and willing to capture more links than official release 2.0.6 and 2.0.7.   The provided patch fixes for several critical issues related to link creation.    


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions 8.3.3 and above. And will be also in future versions.   
It has been tested with AIP 8.3.29 and AIP 8.3.33.   
It is compatible with **RPG Analyzers 2.0.x**
It is _not yet compatible RPG Analyzers 3.1.x_, because the LF and PF and now managed by SQL Analyzer, leading to different object types (Db2 for i Table and Db2 for i View).
It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.  

This configuration is not plug-and-play. 
For CL to COBOL links create a dependency between the 2 Analysis Units : RPG Analyzers (5 metamodels) analysis unit calls the Mainframe Analysis Unit COBOL programs as follow:   

Add manually a dependency from RPG analysis unit to Mainframe analysis unit.   
![Manual dependency set for External link engine](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/CL%20to%20MAINFRAME%20dependency.png)

For COBOL to DDS links, this is automatic (does not require a dependency).      
For RPG patch installation, **copy** the file `RPG400LanguagePattern.xml` delivered in `com.castsoftware.labs.tools.for.ibm.i\9. RPG Analyzers patches\2.0.8-beta3` to `C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.rpg.2.0.7\Configuration\Languages\RPG400`   .

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers analysis for the COBOL part.   
Perform a normal IBM RPG Analyzer analysis (Product extension) for the CL400 and DDS400 part.   

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (Mainframe analyzer and RPG Universal Analyzer + any other analysis unit will have already run), the Extension point End Application is launched.   
There the com.castsoftware.labs.tools.foribm.i extension will link CL and called COBOL programs, as well as COBOL File links and DDS400  objects of same name.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error   (Python Traceback) 
     this log is stored in Log folder, along with the RPG and Mainframe jobs logs 

Application Extension log location (when run from CMS):
![CMS execute Analysis task dialog](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/Run_analysis_pointer_to_log.png)

![Sample log with correct execution and links found](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/ApplicationExtensions_log_OK.png)


<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| matchLink       | COBOL Program  |  DDS400 LF and PF |  Match link (X) is used since caller and callee are the same object                |
| useLink         | CL400 Program  |  COBOL Program    |  Created as unsure link (to be reviewed in DLM) by a dependency to be set manually |

<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample graphical view showing the CL to COBOL link (Use) and COBOL to DDS400 links (Match)](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/E2E%20view%20with%203%20metamodels.png)

The extension is responsible for the useLink (U) from CL400 Program to COBOL Program (top of graphical view).
It also creates the matchLink (X) from COBOL Program to DDS400 LF and PF (bottom of graphical view).

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- The CLOC report does identify **a lot of commented code, especially for RPG400 and CL400**. Consider this is code, and so make the sum comment + code to have an idea of the size of the code.   
This is a known limitation from CLOC tool itself : See [Limitations](http://cloc.sourceforge.net/#Limitations).  
Limitation persists even after addition of new command line parameter `--strip-str-comments` with cloc-1.88. It gives same LoC count as current config.      

<a name="Limitations"></a>
# Limitations and potential enhancements

- CL to COBOL : Pattern for CALL MY_LIB/MY_PROG not supported by standard dependency ? TO BE INVESTIGATED
      However, a assured Calllink would be better than the unsure Uselink created by RPG AU to Mainframe AU dependency  
- COBOL to DDS400 : other types of files (Printer file not supported in v1.1.0 --> TO DO in next release.   
- SQL Analyzer objects : when using RPG Analyzer 3.1 branch, the SQL Analyzer must be used for DDS/DDL analysis: supported since Version 1.4.2     
- Add bookmark to the link created : create_link('matchLink', cobol_FileLink, lf_or_pf)  allow now a last parameter : Bookmark   

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version   

## Version 1.1.0 Release Notes
* Added CLOC IBM i configuration : all file extensions of IBM RPG Analyzer and COBOL ones are recognized   

## Version 1.2.0 Release Notes
* Brings a patch for RPG400 Language Pattern XML file of 2.0.7. It fixes a number of important issues in CALL links and CRUD links identification.    
  * RPG-703 - RPG400 : missing callTransacLink to subroutine for CASxx (Conditionally Invoke Subroutine)  
  * RPG-661 - RPG400: Missing all AccessLink for Operations (chain, delete, reade, readpe, setgt, setll) using a List of Key Fields as Search argument  
  * RPG-677 - Missing accessLink for chain (kcust:kord) ordh (Free-Form syntax with search-args)
  * RPG-706 - RPG400 - Missing accessLink for traditional CRUD statement with Search arg. Regression versus RG300 parsing. 

## Version 1.3.0 Release Notes
* Brings a patch for RPG300 Language Pattern XML file + RPG300 Information Tracking; Benefit : better link resolution in RPG300 UA profile.   
  * RPG-647 - RPG300 : missing callTransacLink to subroutine for CASxx (Conditionally Invoke Subroutine)
  * RPG-650 - RPG300 File Disc mixup - tons of wrong AccessLinks - must keep the scope local
  * RPG-695 - CL400: missing link to WRCLISPDF for CALL PGM(&BIBPRO/WRCLISPDF) - regexp fixed

## Version 1.4.0 Release Notes
KO for Download
* Powershell script to count all file extensions recursively (usefull to control the file extensions delivered).   

## Version 1.4.2 Release Notes
* Fix previous issue preventing correct Download / Installation of release 1.2.0 till 1.4.1 : removed ALL features but the linking.   
* Adapted to SQL Analyzer object types for COBOL to DDS (analyzed by SQL Analyer) linking.  
