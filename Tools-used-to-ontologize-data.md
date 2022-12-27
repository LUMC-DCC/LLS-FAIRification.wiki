Here we visualize and describe the Extract-Transform-Load (ETL) process of the LLS FAIRification workflow and provide more details and tools that were used for it. In the LLS project, we transformed tabular data into "ontologized" data represented in RDF by applying a self-developed application ontology. The below given schema shows the process of generating an RDF graph from tabular data.
![alt text](https://github.com/LUMC-DCC/LLS-FAIRification/blob/main/figures/opal-ontop-graphdb.JPG "Figure 1")

From Figure 1, we can see that the data has been extracted and processed to apply ontologies to it so that RDF data can be generated from it. Data is stored in OPAL and retrieved from it through a script and connected to Ontop-Protege to build “ontologized” data. By “ontologized” data, we mean that the data is built according to the Subject-Predicate-Object logic and ontologies are applied to them. Then this data is exported and subsequently manually imported into GraphDB to be able to query the data via SPARQL.

## OPAL
[OPAL](https://www.obiba.org/pages/products/opal/) is a data warehouse application from the [OBiBa](https://www.obiba.org/pages/products/opal/) software suite. Within Opal all necessary tools can be found to import, validate, request, report, analyse and export data via integration with R. Other functionalities of Opal are:
* linking [resources](https://opaldoc.obiba.org/en/latest/resources.html) in Opal
* integration with [DataSHIELD](https://www.obiba.org/pages/products/datashield/) (this makes pooled statistical analyses at an individual level possible without actually combining data from several sources)
* integration with PowerBI (extended dashboard tool) 
In order to make a direct connection between OPAL and Ontop, the backend database of OPAL was transformed from MongoDB into MySQL. See [here](https://dw.clinicalresearch.nl/pub/study/lls) the data catalogue (Mica) for the Leiden Longevity Study OPAL data.

## Ontop   
[Ontop](https://ontop-vkg.org/) is a platform that builds logic of triples with application ontologies and can be used as a stand-alone application or as a plug-in for [Protégé](https://protege.stanford.edu/) as a reasoner/query engine capable of responding to SPARQL queries. It can connect to a Relational Database Management System (RDBMs), in this case OPAL, through OWL/RDFs ontologies. For the LLS project, we used Ontop-Protégé for designing and testing 'ontologized' data. The current version of the triples is stored at a local Datasafe folder.
 
## GraphDB
[GraphDB](https://www.ontotext.com/products/graphdb/) is an RDF database (or triplestore, or semantic graph database) for knowledge graphs. It allows you to link diverse data, index it for semantic search and enrich it via text analysis to build big knowledge graphs.
