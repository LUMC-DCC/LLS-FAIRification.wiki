## Welcome to the Leiden Longevity Study (LLS)-FAIRification wiki!
In this wiki you can find more information about the FAIRification process, our experiences, and tools we used (see the sidebar on the right). More information about LLS, the semantic model and related code itself can be found in the [Github repository](https://github.com/LUMC-DCC/LLS-FAIRification).

## General considerations: FAIRification as a service?
A subgoal of this pilot project was to explore what is necessary to be able to offer a FAIRification as a service to LUMC researchers / research teams. On the wiki-pages you will find FAIRification-step-specific considerations. On this home page we summarize more general considerations.

To clarify, by FAIRification as a service we mean that:
* A researcher or research team (i.e., the client) would like to go, for some reason, from a not so FAIR (meta)data situation to a more FAIR (meta)data situation;
* For this the client can go to some research support or service desk to ask for help, advice or support;
* Result is a more FAIR and 'actionable' (meta)data situation (i.e., the client can work with the more FAIR (meta)data in a user-friendly way).

By FAIRification as a service we don't mean:
* FAIR training or exchange of knowledge (as the main goal of the service);
* A Proof of Concept as a result.

### Consideration 1. Client
If we would like to offer FAIRification as a service we have to make clear who is the service for and at which point in the data lifecycle it should be offered. We may have different 'types' of clients, for example a single PhD-student who is required by a funder or policy to make (meta)data related to a publication FAIR to some extent, a research team or consortium that would like to integrate several local data sources, or a patient registry that would like to make data reusable for secondary purposes. Different types of clients may be offered different types/levels of FAIRification services.

### Consideration 2. Scope (1)
1. It would probably take several iterations of FAIRification to cover all FAIR (sub)principles. The goal of FAIRification is not necessarily to reach complete FAIRness, but to reach a more FAIR status that is line with the FAIRification objective. For LLS we focused on the I(nteroperability) of the data; we did not spend time on the metadata, Findability, Accessibility or Reusability principles. Therefore, the data may be more interoperable but not yet findable and we still rely on (human-readable) documentation or agreements to know more about data access and reuse.
2. Studies often generate much more data than can be FAIRified at once. For LLS we FAIRified between around 5 relatively 'simple' variables (e.g., sex and age of a participant); in total the LLS OPAL data warehouse contains [1000+ variables](https://dw.clinicalresearch.nl/pub/study/lls). So up front the research and FAIRification team should discuss and decide what level of FAIRification is feasible and most valuable.

### Consideration 3. Scope (2)
If the objective is to be interoperable with data sources from other groups, departments or organizations that are not FAIR yet, then obviously it makes most sense to set up a collaboration project with one or more of these parties to go through the FAIRification together (if time and budget allow). For LLS interoperability was the main goal, so it would have been logical to involve other parties. Since it was a pilot with limited time and budget we decided to keep it small. As a follow-up with more parties involved, during the pilot project a national effort for harmonization / interoperability of cohort studies (NCC, National Cohort Consortium) was proposed.

### Consideration 4. IT
1. Step 6 of the FAIRification workflow involves hosting the ontologized (meta)data at for example a FAIR Data Point or triple store. This step presumes that such IT-services of the department, community or organization are in place. And thus that step 6 is just a matter of uploading the ontologized (meta)data. For LLS this was not the case: neither the department nor the LUMC has a managed, production environment to host sensitive ontologized data.
2. Even if a hosting environment would have been available, this still 'just' concerns the back-end or middleware, and not the front-end user interface so that the data are actually 'actionable' or reusable for the (LLS-)researcher.

## Evaluation
The FAIRification workflow in its current form is not suitable yet as a standard service to offer to research teams because 1) at each step questions remain about exact implementation; 2) the process takes a lot of time for a relatively small and simple set of data with a focus on the I of FAIR leaving untouched the F, A and R mostly. Therefore the workflow seems not suitable for upscaling to bigger data sets as of yet (bigger in terms of number of variables); 3) FAIR technical infrastructure is not in place yet at LUMC. 

The FAIRification workflow in its current form should be considered as an iterative design process. Domain experts and FAIR experts need to collaborate closely, whick worked quite well in this pilot project. The main added value is that we have semantically enriched (a small part of) the data extensively and that we came up with unambiguous, explicit definitions of the variables selected, based on open and widely used ontologies.