# Lab 4

## Lab Overview

In this Lab, we will continue to explore the land cover classification of our study area. This time, using a Deep Learning model and Geospatial Embeddings.

This practical session is divided into 3 parts:

- **Part 1**: Create Random Forest Baseline
- **Part 2**: Deep Learning: Training and Classification
- **Part 3**: Classification with Geospatial Embeddings

## Requirements

Deep Learning frameworks installed on ArcGIS Pro.

Installation instructions available [here](https://github.com/Esri/deep-learning-frameworks).

---

## Create ArcGIS Pro Project

Using the folder structure used so far, create a *New Project* named `Lab_4` inside the `RemoteSensing` folder.

## Download Materials

- Download the [Lab_4 materials](https://liveeduisegiunl-my.sharepoint.com/:f:/g/personal/dmoraes_novaims_unl_pt/IgCAGsj0dGYkQJKiz9nlc9yaAWF_tk5hRFcpK4lFdXL3gx8?e=m6kQLl)
- Copy the materials to the `Lab_4` folder


---

## Create Random Forest Baseline

In the previous Lab, the Random Forest classifier was used to create a land cover map of the study area. Such map is going to be used as the baseline for this Lab.

1. Start by loading the `Map_RF_Baseline.tif` on ArcGIS.

2. Also load both `training_set_stratified` and `test_set_stratified` shapefiles


### Accuracy Assessment

Compute the accuracy of the Random Forest baseline classification.

1. Run the ==Compute Accuracy For Pixel Classification=={.blue} tool with the following inputs/settings:
    - *Input Raster*: `Map_RF_Baseline.tif`
    - *Ground Truth Data*: `test_set_stratified`
    - *Output Confusion Matrix*: `CM_RF_Baseline`
    - *Number of Random Points*: `1,000`
    - Run the tool

2. Inspect the confusion matrix under *Standalone Tables*.


## Deep Learning: Training and Classification

### Reorder Bands and Standardize Pixel Values

Neural networks work best with standardized inputs, so large-magnitude features don't skew learning and gradients stay balanced for faster training.

In addition, when using a pre-trained backbone, the input image channel order must match the channel order used during pre-training. In this Lab, a ResNet backbone is going to be used. Since it expects the inputs channels as Red (1), Green (2), Blue (3), the composite bands should be reordered.

??? note "About standardization"

    Standardization rescales each spectral band so it has a mean of zero and a standard deviation of one, putting bands with different radiometric ranges on a common scale without changing their distribution shape.
    
    For any pixel value $x$ in a band with scene mean $\mu$ and standard deviation $\sigma$, the standardized value is:
    
    $$z = \frac{x - \mu}{\sigma}$$
    

1. Open the `Composite_Baseline.tif` on ArcGIS.

2. Under the ==Lab4_Toolbox=={.blue}, open the ==Standardize Composite Lab4=={.blue} tool.

3. Run the tool with the following inputs
    - *Raster Dataset*: `Composite_Baseline.tif`
    - *Output Standardized Composite*: `Composite_std`
    - *Bands*: Click on the *Add Many* arrow and add all 4 bands. Then, order the bands as in:
        - 3
        - 2
        - 1
        - 4
    

The composite will be created and added to the map. Note that it exhibits a true color visualization without the need to change symbology, since now the RBG bands are assigned to the correct RBG channels.

### Export Training Data for Deep Learning

In addition to standardization, Deep Learning models require tranining data in a different format than other models such as Random Forest.

For pixel-level classification (i.e. segmentation) with Deep Learning, training data should be provided as **image chips** (e.g. 32 x 32, 64 x 64). Image chips should contain the pixel values (classification features) and the class labels.


![Image Chips](assets/lab4/image_chips.svg)


To export training data for Deep Learning on ArcGIS, follow the steps below.

1. Search for and open the ==Export Training Data for Deep Learning=={.blue} tool.

2. Use the following settings:
    - *Input Raster*: `Composite_std`
    - *Output Folder*: Create a new folder named `training_chips`; select this folder
    - *Input Feature Class Or Classified Raster Or Table*: `train_set_stratified`
    - *Class Value Field*: `classvalue`
    - *Image Format*: `TIFF format`
    - *Tile Size X*: `64`
    - *Tile Size Y*: `64`
    - *Stride X*: `64`
    - *Stride Y*: `64`
    - *Metadata Format*: `Classified Tiles`

3. Run the tool.

After completion, two folders will be created: **images**, containing the chips with classification features (bands), and **labels** containing the chips with the class labels.


### Train Deep Learning Model

In this section, the training data exported above will be used to train a deep learning model.

1. Search for and open the ==Train Deep Learning Model=={.blue} tool.

2. Use the settings below:
    - *Input Training Data*: select the `training_chips` folder
    - *Output Folder*: create a folder named `model` and select it
    - *Max Epochs*: `20`
    - *Model Type*: `U-Net`
    - *Model Arguments*:
        - *ignore_classes*: `0` 
    - *Advanced*
        - *Backbone Model*: `ResNet-18`
        - *Stop when model stops improving*: `Unchecked`
        - *Freeze Model*: `Unchecked`

3. Click on *Run* to start the training.

The progress bar will show the training epochs. When the training has finished, inspect the `model` folder to see the model metrics.

!!! info "Training Deep Learning models is faster on a GPU."

### Classify Pixels Using Deep Learning

With the training completed, the model can be used to make predictions and create the classification map.

1. Search for and open the ==Classify Pixels Using Deep Learning=={.blue} tool.

2. Use the inputs below:
    - *Input Raster*: `Composite_std`
    - *Model Definition*: select the `model.emd` file inside the `model` folder

3. Press *Run* to create the map.

!!! question "Inspect the map. Does it look good? Conduct an accuracy assessment. How does it compare to Random Forest?"


Although deep learning often outperforms traditional classifiers like Random Forest, finding an effective architecture and hyperparameter setup can take substantial effort and a huge amount of experimentation.


## Classification with Geospatial Embeddings

Geospatial embeddings compress satellite imagery, coordinates, and other geographic data into dense numerical vectors that capture the physical and spatial characteristics of a location. By placing nearby or functionally similar places close together in vector space, these representations give downstream models rich spatial context for tasks such as segmentation, object detection, and change detection.

![Alpha Earth Embeddings](assets/lab4/alphaearth_diagram.png)
/// caption
Alpha Earth Embeddings, by Google. 
///


In this part of the Lab, Geospatial Embeddings will be used as features for a land cover classification with Random Forest.

1. Load the `alphaearth_embeddings_2025.tif` into ArcGIS.

2. Inspect the image. AlphaEarth Embeddings have 64 dimensions. By default, ArcGIS will display a color composite with the first 3 dimensions.

3. Use the ==Principal Components=={.blue} tool to perform dimensionality reduction, transforming the AE Embeddings into 3 features.

    ??? note "Principal Components Analysis (PCA)"

        PCA is a technique that projects high-dimensional data onto perpendicular directions of maximum variation. This removes feature redundancy and simplifies datasets while retaining their core structure.

        ![PCA](assets/lab4/pca.svg)

    - *Input Raster Bands*: `alphaearth_embeddings_2025.tif`
    - *Output Multiband Raster*: `ae_pca3`
    - *Number of Principal Components*: `3`

4. Use the `ae_pca3` image as input to a Random Forest classification.

5. Inspect the resulting map and evaluate the accuracy of the classification. Compare it with the RF Baseline and DL model.



<br><br>

:checkered_flag: ==Congratulations, you reached the end of Lab 4.=={.green}