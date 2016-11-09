The hybris Connector solution can be divided into two main conceptual components:
* **File exporter**: responsible for generating and exporting the CSV files to Fredhopper.
* **Query engine**: responsible for querying the Fredhopper online index.

Each component is covered in its own section below.

## File exporter
The exporter works as a converter between the hybris data model and the Fredhopper input data model. Additionally, it uploads of the resulting zip file to the Fredhopper's cloud indexing service.
To achieve these aims, the process is divided into multiple parts:

* The gathering of the relevant service layer data models in hybris.
* The conversion of these service layer data model objects into Fredhopper DTOs.
* The translation to and generation of CSV files out of the populated DTOs.
* The upload of a zip file containing these CSV files to the Fredhopper cloud.
* Triggering an index update.

This diagram illustrates the concept:

[[images/Exporter_process.png]]

## Query engine
Integrating the querying process into hybris consists of three steps:
* Querying the Fredhopper engine
* Parsing the response
* Transforming Fredhopper's response into the Solr response objects that came with hybris