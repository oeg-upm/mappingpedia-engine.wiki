In this page we provide some information that should be useful for users who want to install and make use of morph-RDB from a linux command line.

##Installing mappingpedia-engine
1. Create a new directory for the mappingpedia-engine files

    `mkdir mappingpedia-engine`

    `cd mappingpedia-engine`
2. Download the library files used by mappingpedia-engine and unzip it

    `wget https://github.com/oeg-upm/mappingpedia-engine/releases/download/v0.0.1/lib.zip`

    `unzip lib.zip`

3. Download the latest mappingpedia-engine jar file and rename it to mappingpedia-engine.jar

    `wget https://github.com/oeg-upm/mappingpedia-engine/releases/download/v0.0.1/mappingpedia-r2rml-0.0.1-SNAPSHOT.jar`

    `unlink mappingpedia-engine.jar` 

    `ln -s mappingpedia-r2rml-0.0.1-SNAPSHOT.jar mappingpedia-r2rml.jar`

4. Download the example files

    `wget https://github.com/oeg-upm/mappingpedia-engine/releases/download/v0.0.1/manifest.ttl`

    `wget https://github.com/oeg-upm/mappingpedia-engine/releases/download/v0.0.1/r2rml.ttl`

5. Download the batch file and run it

    `wget https://github.com/oeg-upm/mappingpedia-engine/releases/download/v0.0.1/run.sh`

    `chmod +x run.sh`

    `./run.sh`







