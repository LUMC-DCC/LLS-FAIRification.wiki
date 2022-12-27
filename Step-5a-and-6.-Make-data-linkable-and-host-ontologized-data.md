## What we did
1. Once we had our semantic model for the different demography variables conceptually ready, we had to transform the tabular data in OPAL to linked 'ontologized' data in a so-called triple store.
2. The process and tools are visualized and described [here](https://github.com/LUMC-DCC/LLS-FAIRification/wiki/Tools-used-to-ontologize-data).
3. We tested with a local version of GraphDB at an 'LUMC data safe' only accessible for the research team because we are dealing with privacy-sensitive data.

## Considerations
1. Making the data linkable is a technical step, and the least time-consuming one.
2. Step 6 (hosting the ontologized data) presumes that the IT-infrastructure necessary to do so is in place, but this is often not the case. Ideally, when you want to offer FAIRification as a service to research teams, you want the FAIR data 'to work'. Several options exist: a) a working FAIR IT infrastructure is a prerequisite for starting a FAIRification workflow; b) a working FAIR IT infrastructure is an integral part of the FAIRification project; c) from the start it is clear to everyone that the max is a Proof of Concept of how FAIR data might work for the research team.
3. Developing and hosting the model and ontologized data is one thing; future technical management, maintenance and support another. It should be clear how this will be managed. 
