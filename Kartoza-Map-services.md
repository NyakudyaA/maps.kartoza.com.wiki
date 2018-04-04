# Introduction
Kartoza is one of the leading giants in the provision of GIS Services in Africa and the world. Most of our work is centered on spatial data and we thrive by outsourcing open source data from public institutions and private companies. We sometimes encounter challenges in sourcing this data on demand due to :
   *  Public servers crashing and no immediate backups for data services when we need it.
   * Internet connectivity issues from the service providers.
   * Data quality is sometimes poor and does not meet our standards.
The list above is not exhaustive but it's an indication of the challenges we encounter when outsourcing data.

## Plan of action
we decided that we need to source the datasets we need most and store them locally so that they can be availed to our clients and the public in the future. We have always had a map gallery service where we showcase our artistic skills when designing maps. We have recently elevated this to a service that will be serving vector and raster data in accordance with the OGC standards.

## Software Stack
### Database
we utilize PostgreSQL and PostGIS to store our vector data. PostgreSQL has the ability to store large datasets and can be indexed allowed for fast access. Many web maps we build can interact directly with the spatial database and can render data in various formats eg Geojson.
### GIS Servers
In the open source GIS world, they are a lot of GIS servers and we decided on using two of the most popular services QGIS and Geoserver.
#### QGIS Server
QGIS server capabilities and usage have grown exponentially over the past couple of years. QGIS server is easy to use and is tightly integrated with QGIS Desktop and publishing maps is seamless. One limitation of using QGIS Server is the lack of a caching mechanism for its services.

#### GeoServer
GeoServer provides OGC services and has also inbuilt caching which allows it to render large data sets.

### Caching
Because QGIS Server does not have an inbuilt caching mechanism we will use Mapproxy which is a popular caching software and it also allows us to generate XYZ tiles.

## Deploying the stack
The above-mentioned software stack has been deployed with the rancher. Rancher allows us to scale our services on demand and it is tightly integrated with docker.

 
