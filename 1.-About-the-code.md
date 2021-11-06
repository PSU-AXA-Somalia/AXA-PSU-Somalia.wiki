Welcome to the AXA-PSU-Somalia wiki!

## What is this code designed to do?

This code allows a user to create a standardized database of satellite weather information.  Satellite weather data is often stored in different formats, each with their own quirks and characteristics.  This can lead to users having to "reinvent the wheel" when using meteorological remote sensing data, or having to reload repositories for each new research project.

The aim of this code is to create a standardised repository of meteorological satellite data, leading into an equally standardised framework to allow a custom suite of statistics to be generated at will. The code is designed specifically for Dr Helen Greatrex and her work/research partners, so for now I will not be able to support members of the public or other academics/students.    

For general users (for now), you might find the IRI Data library more user friendly - https://iridl.ldeo.columbia.edu/ .  There are many portals out there!

## Who funded it?

 - This work is part of the [AXA XL](https://axaxl.com/) funded project ['Measuring Hazard to Forecast Disaster'](https://sites.psu.edu/forecastsomalia/).

 - The expertise provided by a[Penn State RISE seed grant](https://www.icds.psu.edu/seed-grants-for-computational-data-science-expertise-open-to-all-faculty/). also enabled this system to happen.

      

## Specifically what does it do?

First, the code first creates a repository of all the data on your own computer in a standardised way. 

 - **Step 1: Automatically download and update the data from source**

     - *The full code currently runs on the Penn State servers. Working out a desktop version now (or an scp option)*
     - *2 years of sample data is preloaded into this repository*

 - **Step 2: Standardises the data, saving each to daily geoTifs with predefined filenames and a custom projections**

     - *Future feature: Standardised spatial grids*

 - **Step 3: Temporally sums the standardised data to a Pentadal (~5 days), Dekadal (~10 days) and Monthly timesteps**
  
     - *You control missing data amounts*

 - **Step 4: Create and save a "Runset" for a cropped region/shapefile of your choice**
  
     - *The runset will contain a child version of the core folder, containing an R project, updated meta data:*

       - *The standardised cropped data* 
       - *Automatically updated meta data and parameter files*
       - *A mini version of the folder structure containing pre-installed code that will make standardised (and custom) statistics and dashboards (code being added as it is debugged)*
       - *FUTURE: Its own github account that is a "child" of the core code.  As new functions/dashboards are written, you can automatically add them into your own runsets with the click of a button, or pull updated data.*
 
## What satellite data is currently included?

1. Currently here on github, the code can process

     - [NOAA ARC v2.0](https://oasishub.co/dataset/africa-african-rainfall-climatology-1983-to-present-climate-prediction-center-noaa)
     - [NOAA-RFE 2.0](https://www.cpc.ncep.noaa.gov/products/GIS/GIS_DATA/)
 
2. TO COME SOON: _Code exists, just tidying and putting it on github (future requests also welcome)_

     - *UCSB CHIRPS v2.0*
     - *TAMSAT v3.0*   
     - *IMERG v2.0*     
     - *TAMSAT Soil moisture (various parameters) v1.0*  
     - *CCI Soil moisture*
   
