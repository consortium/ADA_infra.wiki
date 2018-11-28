Welcome to the ADA Infrastructure wiki!

## What is ADA Infrastructure?

* A FOSS software development project lead by TIB
* Advanced Document Architecture - CI tested inoperable document type for semantic document encoding
* A publishing microservices framework
* Automatic deployment and testing Infrastructure-as-code (IaaC)

## Work log

### To do
1. ADA_infra testing: duplication and documentation by TIB of ADA_infra as of 19.11.2018 (WP01)
2. Fidus Writer manual install on TIB dev server and documentation to Fidus Writer > 19.11.2018 (WP01)
3. Fidus Writer functionality testing with 'test publication', with full published report on test > 19.11.2018 (WP01)
4. Fidus Writer 'test publication' document export and reading from MySQL to Mongo DB (WP01)
4. Fidus Writer Docker testing / improvement, QA validation, and ADA_infra integration (WP01)
5. Fidus Writer successful integration on ADA_infra for GCP with a FQDN and full documentation for public replication (WP01)
### Done

## Workpackages

### WP01

This is our initial testing of three parts: 

1. Fidus Writer manual install, 

  1. Install on local machine 

1. Fidus Writer functionality, 
1. exporting and reading Fidus Writer data into a DB such as Mongo DB, 
1. automated deployment of Fidus Writer to GCP as a Docker image using ADA_infra. 

A full report will be published of this phase.

Outputs: 
1. Improve and validate Fidus Writer manual installation guide 
1. List and record testing of Fidus Writer functionality, with any comments on issues arising 
1. Provide two test documents for the Fidus Writer functionality testing a) A copy of the FOSTER Open Science sprint book b) A benchmark typesetting and encoding engineering document from the older tests with the 'Typesetr' software. 
1. Report on the benchmark tests of these documents 
1. Report on the export and import of Fidus Writer benchmark documents to an external DB, in this case Mongo DB 
1. Publish the ADA_infra software and documentation as a 'proof of concept' prototype with validated instructions for installation 
1. Publish 'software paper' for ADA_infa WP01.