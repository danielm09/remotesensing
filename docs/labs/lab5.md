# Lab 5

## Lab Overview

In this Lab, we will explore the basics of Google Earth Engine, analyze time series of satellite imagery and run change detection algorithms.

## Requirements

Access to [Google Earth Engine](https://code.earthengine.google.com/register).

If you wish to use the GEE Python API, you must have access to Google Colab.

---

## About Google Earth Engine (GEE)

Google Earth Engine is a cloud-based platform that allows processing and analzying geospatial data. It offers an extensive public data catalog and computing infrastructure to help scientists, researchers and developers analyze large amounts of remote sensing data without requiring advanced local hardware.

### Python and JavaScript APIs

GEE offers two APIs through which users can interact with the platform: Python and JavaScript.

Throughout this Lab, you can choose between the `Python` or `JavaScript` API in the subsequent sections.


## GEE Basics

This first part introduces the basic steps of image acquisition and pre-processing on GEE.

=== "Colab (Python)"

    Follow the instructions avaliable on the Google Colab Notebook below:

    [![Colab](assets/lab5/google_colab_logo.png){ width="18" } GEE Basics - Colab Notebook](https://colab.research.google.com/drive/1ml3p-fGOjNOez0ltdeomwjRV7azN6l8s?usp=sharing)


=== "Code Editor (JavaScript)"

    Check the script in the GEE Code editor, available in the links below:

    [![Gee_js](assets/lab5/gee_code_editor_logo.png){ width="18"} Part 1: GEE Basics](https://code.earthengine.google.com/536c7b405f6703a57fd8b3a62b942447)

    [![Gee_js](assets/lab5/gee_code_editor_logo.png){ width="18"} Part 2: Monthly Composite](https://code.earthengine.google.com/991ba40348008df695198e3dc45f0768)



## Time Series Analysis

In this part, learn how to visualize a time series of a given pixel or polygon.

=== "Colab (Python)"

    Follow the instructions in the notebook below:

    [![Colab](assets/lab5/google_colab_logo.png){ width="18" } GEE Time Series - Colab Notebook](https://colab.research.google.com/drive/1-WB9xu8m3xPA8s4QfroQotlpR_exVxOP?usp=sharing)

    

=== "Code Editor (JavaScript)"

    Check script in the GEE Code Editor available in the link below:

    [![Gee_js](assets/lab5/gee_code_editor_logo.png){ width="18"} Time Series](https://code.earthengine.google.com/8a7472b4b3b3f33720b34755c4ad0f8c)

    


## Change Detection with CCDC

In this last part, we are going to use the [Continuous Change Detection and Classification algorithm](https://developers.google.com/earth-engine/apidocs/ee-algorithms-temporalsegmentation-ccdc) on GEE and Sentinel-2 time series to identify changes in land cover.

The CCDC algorithm works by fitting a harmonic regression to a time series of observations. Whenever there is a significant deviation between the next observed values and the regression predictions, the algorithm identifies a break in the time series, thus indicating a change in land cover. 

![CCDC Algorithm](assets/lab5/ccdc.webp)



=== "Colab (Python)"

    Not available in Python :(

    

=== "Code Editor (JavaScript)"

    Check the script in the GEE Code Editor available below.

    [![Gee_js](assets/lab5/gee_code_editor_logo.png){ width="18"} Time Series](https://code.earthengine.google.com/01de65c93f0a5821ec76b25a931fafdd)


## Explore CCDC Further

Check this [Medium blog](https://medium.com/@moraesd90/detecting-change-with-ccdc-on-google-earth-engine-7125bfc1a6a) post and try this [GEE script](https://code.earthengine.google.com/9ba23664cec6eb88c582fab5bc3fc482) to create a map with the year of the last break.


<br><br>

:fontawesome-solid-graduation-cap: ==Congratulations, you reached the end of Lab 5.=={.green}