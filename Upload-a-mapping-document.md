**`$BASE_URI/mappings/{$organizationId}/{$datasetId}`**  
Required parameters:
* mappingFile

1. Generate manifest file of mappingFile. The manifest describes:
    * mappingFile as an instance of `dc:BibliographicResource`
    * Triples Maps specified in the mappingFile as instances of `rr:TriplesMap`
2. Store manifest on Virtuoso
3. Store mappingFile on GitHub