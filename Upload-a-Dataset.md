**`$BASE_URI/datasets/{$organizationId}`**  
Required parameters:
* `datasetFile`
* `distributionDownloadURL`


1. Generate the manifest/metadata file of datasetFile. The manifest contains metadata of the dataset.
    * Organization (`$organizationId`) as an instance of `foaf:Agent`
    * Dataset (generated `datasetId`) as as as instance of `dcat:Dataset`
    * Distribution (`distributionDownloadURL`) as as instance of `dcat:Distribution`
2. Store datasetFile and manifest (as files) on GitHub (for evolution purpose)
3. Store manifest (as triples) in Virtuoso
4. Store datasetFile on CKAN
    * organization as `ckan:Organization`
    * dataset as `ckan:Package`
    * distribution as `ckan:Resource`


