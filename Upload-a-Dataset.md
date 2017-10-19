**`$BASE_URI/datasets/{$organizationId}`**  
Required parameters:
* `datasetFile`
* `distributionDownloadURL`


1. Generate the manifest/metadata file of datasetFile. The manifest contains metadata of the dataset.
    * organization as `foaf:Agent`
    * dataset as `dcat:Dataset`
    * distribution as `dcat:Distribution`
2. Store datasetFile and manifest (as files) on GitHub (for evolution purpose)
3. Store manifest (as triples) in Virtuoso
4. Store datasetFile on CKAN
    * organization as `ckan:Organization`
    * dataset as `ckan:Package`
    * distribution as `ckan:Resource`


