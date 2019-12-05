Welcome to the com.castsoftware.uc.php.doctrine wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension provides a first level of coverage for the PHP Doctrine ORM framework.

<a name="situation"></a>
# In what situation should you install this extension?
When you have an application using PHP Symfony and/or PHP Doctrine ORM Framework

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with all AIP versions starting 8.3.3   

<a name="supporteddbms"></a>
# Supported DBMS servers
All

<a name="configuration"></a>
# Configuration instructions
No configuration is required for this extension

<a name="operation"></a>
# Operation instructions
N/A

<a name="expect"></a>
# What results can you expect?
Several links will be created by the extension, see Links section

<a name="links"></a>
## Links
- Links from PHP Class having Doctrine annotations to SQL or Oracle Tables, and to the repository class
- Link from PHP method to the PHP Symfony service
- Link from the PHP Symfony service to the corresponding PHP class
- Links from PHP artifacts to PHP classes when a namespace is used, in particular in using Doctrine Query Builder

<a name="rules"></a>
## List of quality rules
N/A

<a name="knownIssues"></a>
# Known issues
- none

<a name="limitations"></a>
# Limitations and potential enhancements
- The Doctrine ORM annotations (eg @ORM\Table or @ORM\Entity) are not created. Only links are created.
- Limited support for the QueryBuilder links to classes. All the cases might not be managed in this version
- Links to Symfony services are captured using a regexp like > [gG][eE][tT]\( followed by the name of the Symfony service. It's possible that it's not covering all the cases.

<a name="rn"></a>
# Release Notes
## Version 1.0.1
* Improvement in the QueryBuilder links
## Version 1.0.0
* Initial version published