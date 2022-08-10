## Welcome to the Leiden Longevity Study (LLS)-FAIRification wiki!
In this wiki you can find more information about the FAIRification process, our experiences, and tools we used (see the sidebar on the right). More information about LLS, the semantic model and related code itself can be found in the [Github repository](https://github.com/LUMC-DCC/LLS-FAIRification).

## General considerations: FAIRification as a service?
On the wiki-pages you will find FAIRification-step-specific considerations. On this home page we summarize more general considerations. A sub goal of this pilot project was to explore what is necessary to be able to offer a FAIRification as a service to LUMC researchers / research teams. Here, by FAIRification as a service we mean that:
* A researcher or research team (i.e., the client) would like to go, for some reason, from a not so FAIR (meta)data situation to a more FAIR (meta)data situation;
* For this the client can go to some research support or service desk to ask for help, advice or support;
* Result is a more FAIR and 'actionable' (meta)data situation (i.e., the client can work with the more FAIR (meta)data).

By FAIRification as a service we don't mean:
* FAIR training or exchange of knowledge (as the main goal of the service);
* A Proof of Concept as a result.

### Consideration 1. Client
to do

### Consideration 2. Scope (1)
1. It would probably take several rounds of FAIRification to cover all FAIR (sub)principles. So the goal of FAIRification is not necessarily to reach complete FAIRness, but to reach a more FAIR status that is line with the FAIRification objective. For LLS we focused on the I(nteroperability) of the data; we did not spend time on the metadata, Findability, Accessibility or Reusability principles. Therefore, the data may be more interoperable but not yet findable and we still rely on (human-readable) documentation or agreements to know more about data access and reuse.
2. Studies often generate much more data than can be FAIRified at once. For LLS we FAIRified between around 5 relatively 'simple' variables (e.g., sex and age of a participant); in total the LLS OPAL data warehouse contains [1000+ variables](https://dw.clinicalresearch.nl/pub/study/lls). Either the research team should have a clear picture of the queries/analyses planned and focus on these variables, or it may make more sense for a FAIRification workflow to focus primarily on the metadata.

### Consideration 3. Scope (2)
If the objective is to be interoperable with data sources from other groups, departments or organizations that are not FAIR yet, then obviously it makes most sense to set up a collaboration project with one or more of these parties to go through the FAIRification together (if time and budget allow). For LLS interoperability was the main goal, so it would have been logical to involve other parties. Since it was a pilot with limited time and budget we decided to keep it small. During the pilot project a national effort for harmonization / interoperability of cohort studies (NCC, National Cohort Consortium) was proposed.

### Consideration 4. Time investment and pay-off
to do

### Consideration 5. IT
1. Step 6 of the FAIRification workflow involves hosting the ontologized (meta)data at for example a FAIR Data Point or triple store. This step presumes that such IT-services of the department, community or organization are in place. And thus that step 6 is just a matter of uploading the ontologized (meta)data. For LLS this was not the case: neither the department nor the LUMC has a managed, production environment to host sensitive ontologized data.
2. Even if a hosting environment would have been available, this still 'just' concerns the back-end or middleware, and not the front-end user interface so that the data are actually 'actionable' or reusable for the researcher.   

### Consideration 6. Expertise
to do

### Consideration 7. FAIR enough
to do

