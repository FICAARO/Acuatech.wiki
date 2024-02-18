# Progress

Nicolas did the circuit schematic and the code that monitors all the sensors. Currently he is making the connection with InfluxDB to store all the readings. 

Sara completed the mock-up of the website. Currently she is working on modifying the code we already had to fit this new design.

Victor has been adapting the back-end to fit the new requirements. Currently he is researching about SAM; a tool for AI-assisted health monitoring via pictures.

# Technologies

## InfluxDB

We chose to make use of InfluxDB mainly because we already had easy access to a server with this database, but also because its a recommended tool for storing micro controller data since it has a storage that keeps track of insertion time, which makes it ideal when working with sensors 

## SAM

**Image Classification:** Identifies the overall health status of a subject (healthy or diseased) based on visual features.

**Image Segmentation:** Isolates specific symptoms (lesions, discoloration) for a more precise diagnosis.

**Reason for Choosing Sam:** We believe Sam's advanced capabilities will make it an ideal tool for our project.