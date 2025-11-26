This area contains information on the West Coast Informatics Automap service.

### Basic Information

* Reference Deployment: https://automap.terminology.tools
* Reference UI: https://automap-ui.terminology.tools
* API Documentation: https://automap.terminology.tools/swagger-ui/swagger-ui/index.html
* Latest Docker Image: https://hub.docker.com/repository/docker/wcinformatics/wci-mapping-service/tags/latest

### General Information

This section lays out some general concept about the service and the parameters and models that it uses and approaches to things like auditing and other related information.

* Tasks and Terms
* Auditing
* Performance
* Batch Requests

### Reference Implementation

The core Automap product is built to serve a set of use cases around normalization of healthcare data in the US.  However, it is fundamentally a "pipeline" to perform terminology linking for a variety of different contexts.  This means the core platform can be easily tuned and configured for other use cases like terminology linking of entities found within clinical notes,  indexing of content from academic publications or journal articles, linking to research/life sciences instead of clinical terminologies (HPO or MedDRA instead of ICD10CM or SNOMEDCT), or processing FHIR resources to recode the "codable concept" fields.



For the reference use case, we define a set of "entity types" that are supported by the configuration.
* allergy: codes resolved to SNOMEDCT, RXNORM.
* bodyPart: codes resolved to SNOMEDCT (used for example in bodySite of a condition resource)
* condition: codes resolved to SNOMEDCT, ICD10CM
* immunization: codes resolved to CVX
* [labResult](Entity-Type-‐-Lab-Result): codes resolved to LOINC
* medication: codes resolved to RXNORM
* procedure: codes resolved to SNOMEDCT, ICD10PCS, and CPT (where appropriate)
* vitalSign: codes resolved to LOINC

### Deployment Information

Deploying Automap requires a build of the underlying database and indexes


