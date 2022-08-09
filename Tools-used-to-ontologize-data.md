Here we visualize and describe the Extract-Transform-Load (ETL) process of the LLS FAIRification workflow and provide more details and tools that were used for it. In the LLS project, we transformed tabular data into "ontologized" data represented in RDF by applying a self-developed application ontology. The below given schema shows the process of generating an RDF graph from tabular data.

Add figure 1.

From Figure 1, we can see that the data has been extracted and processed to apply ontologies to it so that RDF data can be generated from it. Data is stored in OPAL and retrieved from it through a script and connected to Ontop-Protege to build “ontologized” data. By “ontologized” data, we mean that the data is built according to the Subject-Predicate-Object logic and ontologies are applied to them. Then this data is exported and subsequently manually imported into GraphDB to be able to query the data via SPARQL.

## OPAL
[OPAL](https://dw.clinicalresearch.nl/pub/study/lls) is a data warehouse designed to integrate and store data under a standardized model in a central data repository. It gathers data from various resources and provides them in one place. Through web services, data within OPAL may be accessed and offers the following features: import/export, data vocabularies, projects, tables, resources, rights, users, etc. 

Add OPAL-script


## Ontop   
[Ontop](https://ontop-vkg.org/tutorial/basic/setup.html#ontop-protege-setup) is a platform for querying Relational Database Management System (RDBMs) through OWL/RDFs ontologies. It builds logic of triples with application ontologies and can be used as a stand-alone application or as a plug-in for Protégé as a reasoner/query engine capable of responding to SPARQL queries. For the LLS project, we used Ontop-Protégé for designing and testing “ontologized” data.

Add RDF-example
 
## GraphDB
[GraphDB](https://graphdb.ontotext.com/documentation/10.0/index.html) is a graph database and knowledge discovery tool that answers SPARQL queries. Data in GraphDB is stored in RDF so that researchers or data users can send queries to gain knowledge. 