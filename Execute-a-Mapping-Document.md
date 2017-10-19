**`{$BASE_URI}/executions2`**  
Required parameters:
* `mappingURL`
* `datasetDistributionURL`

Recommended parameters (CKAN needs this information)
* `organizationId`
* `datasetId`

1. Execute mapping document (`mappingURL`)
2. Store mapping execution result on GitHub
3. Store mapping execution result on CKAN
    * As a new resource of the package `datasetId`

Propose next steps:
* _Generate a manifest for the mapping execution result and relate it with PROV ontology?_
* _Retrieve mapping execution result from GitHub or CKAN for mapping documents that have been executed and the dataset and mapping document haven't been changed_