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
   - [Customization of SQL query](#Customization)
- [What results can you expect?](#expect)
  - [Dataflow quality rules enabled](#Dataflow) 
  - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release notes](#ReleaseNotes)

<a name="introduction"></a>
# Introduction 
This extension provides an automation for the creation of alternate input methods for applications using Apache Struts as presentation layer.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses **Apache Struts v1.x** as presentation layer, and you want to enable User Input Data Flow Security analyzer.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from **8.3.5** and above, but need **8.3.10** or above for full automation.    
8.3.5 (or above) is required for optimal behavior, because of custom extension blackbox loading feature is available in 8.3.5 onwards : the blackbox file is generated in a bufolder of the ByteCode folder.      
A degraded mode is available on lower 8.3.x releases : the blackbox file is generated in a the general 8.3 folder, that is **C:\ProgramData\CAST\CAST\8.3\blackboxes folder** (visible to all applications analyzed in the same server).          


<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 2.0 | CSS 3.0 | Oracle | Microsoft |
| -----------------------|:-------:|:-------:|:------:|:---------:|
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.     
However, the AIA is due to check and tune the SQL request responsible to list the input methods, for each application specific need.     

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
1) Check that the custom blackbox named **alternate_input_for_Struts_XYZ** has been loaded correctly  
around line 10 :       
2018-06-07 17:28:48,647 INFO  CastIL.Application **AddBlackbox Adding blackbox**  2018-06-22 22:38:17,983 INFO  SecurityAnalyzer.Processor LoadBlackboxesForApplication Load custom blackbox files     
2018-06-22 22:38:17,987 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\8.3\blackboxes\alternate_input_for_Struts_XYZ.blackbox.xml      
2018-06-22 22:38:17,997 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating alternate_input_for_Struts_XYZ**      
2018-06-07 17:28:48,713 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
...    

in other circumstance , the following message could also be found :
2018-06-07 15:12:52,755 DEBUG CastIL.Logger.LogWrapper DebugFormat **Adding document TOBE**    

2) Check in **ApplicationExtensions.log** that the extension processed correctly (no error) and that a decent number of methods have been defined as input.      

Typical successful log snippet as follow:     

 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.apache.struts...    
 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 00:15:47,276 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body	**Final summary : generated input blackboxes for 546 methods of 90 classes.**    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body     	********************************************************************************    
...    
 2018-06-22 00:15:47,388 	INFO	MODULMSG ; Body	Done running plugin com.castsoftware.labs.dataflow.for.apache.struts.    


Typical log with no method defined as input:   
 2018-06-22 13:21:55,200 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.apache.struts...    
 2018-06-22 13:21:55,201 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body	Final summary : generated input blackboxes for 0 methods of 0 classes.    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	 ********************************************************************************    
...     
 2018-06-22 13:21:55,361 	INFO	MODULMSG ; Body	Done running plugin     com.castsoftware.labs.dataflow.for.apache.struts.    

This is a problem, the application architecture need to be reviewed and the SQL query adapted to fetch some rows.    

<a name="Customization"></a>
## Customization of the SQL query

Depending on your Struts appplication, different pattern may be used.    
If the default configuration does not define any alternate input method, it is necessary to find alternate SQL query.    
Then, to take it into account, just duplicate it **sql_queries_for_struts_alternate_input** module.     
The active SQL query is the one returned by **get_input_method_mangling_query4() function.**

<a name="expect"></a>
# What results can you expect?

<a name="Dataflow"></a>
## Dataflow quality rules enabled

Flaw search will be enabled for JEE applications using Apache Struts as presentation layer.    
Without alternate input definition, the search (starting from resource access) cannot reach a caller of a input method, and thus the scope of Dataflow quality rules will be zero or limited to other input patterns.   

Defining alternate input definition with this extension, will allow the Dataflow engine reach input methods.
The total is "The number of methods calling user input methods". It will be populated thanks to this extension, provided the SQL query return rows.     

<a name="rules"></a>
## List of quality rules

none (this extension does not bring new QR, but it allow standard QRs computed by Dataflow to be accurate thanks to defined input methods).


<a name="KnownIssues"></a>
# Known issues

none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- Provided SQL query does not filter on application id : to be used on triplet with a single application    
**- Support Struts 1.x only**    
- only one pattern of Struts implementation is addressed. Other patterns just need you to adapt the SQL query where clauses, the rest of the extension remains unchanged.
- Blackbox file is generated in **C:\ProgramData\CAST\CAST\8.3\blackboxes folder**, which is valid for all applications running on the server. Generation in a custom extension blackbox, would be preferable (KO for now, see Jira SCRAIP-32754 and SCRAIP-32755).     
- limited testing / exposition to miscellaneous Struts patterns.    
- Implement a statistic check at after_snapshot extension point : identify the flaws found thanks to alternate input, versus the flaws found thanks to rest of input definition (predefined methods and on-the-fly blackboxing). This is a matter to check in dss_metric_results (TBC) which violations start with any of the generated input methods.    

<a name="ReleaseNotes"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial release - unpublished
* Generate blackboxes (input) for ActionForms getters

## Version 2.1.1 Release Notes
* Logging improvements - statistics for the AIA
* Move to SDK API kbobj.execute_query(aQuery) instead of SQLAlchemy

## Version 2.2.0 Release Notes
* Split original module in 2 modules: 1 for SQL queries, 1 for the generic processing
* Alternate destination folder, as custom extension blackbox folder is not yet taken into account by DataflowRunner (8.3.3, 8.3.4)

## Version 2.2.1 Release Notes
* Important fix - blackbox file was generated in 8.3 folder, _**but with no extension**_. As a result it generates a WARN in SecurityAnalyzer.log, and blackbox definitions are not loaded. Fixed in this release.     

## Version 2.2.2 Release Notes
* An empty blackbox file was generated in BytecodeFolder : com.castsoftware.labs.dataflow.for.apache.struts\alternate_input_for_Struts_XYZ.blackbox.xml
 This empty file is no more generated.     
Single blackbox file is generated in **C:\ProgramData\CAST\CAST\8.3\blackboxes folder**.    

## Version 2.2.3 Release Notes
* Exception management for FileNotFoundError
* Path for blackbox file folder: for 8.3.5+ blackbox is generated in subfolder of ByteCode folder.     
For 8.3.3 and 8.3.4, the blackbox file is generated in **C:\ProgramData\CAST\CAST\8.3\blackboxes folder**.     
*  Tested on 8.3.10, which fixes the CSV : the mangling is now always present (not the case in previous versions.    

## Version 2.3.0 Release Notes
* Some future enhancement TBD      

