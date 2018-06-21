Welcome to the com.castsoftware.labs.dataflow.for.apache.struts wiki!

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
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides an automation for the creation of alternate input methods for applications using Apache Struts as presentation layer.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses Apache Struts as presentation layer, and you want to enable User input check Data flow analyzer.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **TOBE** has been loaded correctly         
2018-06-07 17:28:48,647 INFO  CastIL.Application **AddBlackbox Adding blackbox**  C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.slf4j.blackboxes.2.1.0\configuration\blackboxes\**SLF4J.blackbox.xml**    
2018-06-07 17:28:48,652 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating SLF4J.jar**    
2018-06-07 17:28:48,713 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
...    

in other circumstance , the following message could also be found :
2018-06-07 15:12:52,755 DEBUG CastIL.Logger.LogWrapper DebugFormat **Adding document TOBE**    

2) Check in ApplicationExtensions.log that XXXXXXXXXX


<a name="expect"></a>
# What results can you expect?

Flaw search  will be enabled for JEE applications using Apache Struts as presentation layer.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- hardcoded KB details
- only one pattern of Struts implementation is addressed. Other pattern just need you to adapt the SQL query where clauses, the rest of the extension remain unchanged.    

## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
* Generate methods for ActionForms

## Version 2.1.1 Release Notes
* Some future enhancement

