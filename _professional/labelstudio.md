---
layout: post
title: "Tutorial: importing already annotated data on Label Studio"
date: 2026-12-23
categories: [professional]
---

<head>
<link rel="stylesheet" href="{{ '/css/custom.css' | relative_url }}">
<link rel="icon" type="image/x-icon" href="{{'assets/ppassciiart.png' | relative_url}}">
</head>

This tutorial is linked to the [IN-SHS](https://www.inshs.cnrs.fr/fr) formation for research engineer in humanities with this [gitlab repository](https://gitlab.com/Anarchiviste/Cnrs-formation-vision) that will evolve and change.

# Downloading a little dataset using IIIF and AIKON

In the `Cnrs_formation_vision` directory that you have cloned, we will retrieve an astronomical manuscript using the code developed during the IIIF tutorial:
```
python -m venv .venv
source .venv/bin/activate
```
```
pip install -r requirement.txt
```
```
python aikoncli.py https://eida.obspm.fr/eida/iiif/wit404_pdf553/manifest.json ./
```
```
deactivate
```
This will result in a small dataset in YOLO format, saved in the `test/wit404_pdf553` directory.

# Installing and Importing Projects in Label Studio

[Official Label Studio Documentation](https://labelstud.io/guide/quick_start)

Developed by HumanSignal, Label Studio is a highly popular open-source data annotation application. Modular and programmable, it is ideal for prototyping any task related to creating datasets for the digital humanities, while remaining simple enough for individual use by researchers, engineers, or students who do not have access to complex technical infrastructure.

Label Studio supports annotation environments for a wide range of machine learning tasks:

- **Computer vision** (classification, detection, tracking, segmentation)

- **Natural language processing** (OCR/HTR, named entity recognition, sentiment analysis, contextual response)

- **Audio and speech processing** (transcription, speech recognition, emotion recognition)

- **Multimodal processing** (audio-text or image-text)

- **Evaluation and optimization** for all types of models.

## 1. Installing Label Studio with Python

There are several ways to install and set up a Label Studio environment; here, we will use the Python version available via PIP.

1. In a terminal, create a `labelstudio` directory:

```
mkdir -p labelstudio/subdirectory
cd labelstudio/
```
2. Create a Python virtual environment and activate it:

```
python -m venv labelstudioenv
source labelstudioenv/bin/activate
```
3. Install Label Studio within the virtual environment:

```
pip install label-studio
```
4. Configure storage access (this step must be repeated each time the virtual environment is reactivated):

```
export LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED=true
```
```
export LABEL_STUDIO_LOCAL_FILES_DOCUMENT_ROOT=/home/user/labelstudio/
```

5. Launch Label Studio:

```
label-studio
```
The application should open automatically in your default web browser on port 8080: [http://localhost:8080/](http://localhost:8080/)

You must create a Label Studio user, even when using a local system.

## 2. Getting Started with Label Studio

1. Click on the `Create Project` menu and give your project a name. Skip the `Data Import` menu and go directly to the `Labeling Setup` menu.

2. Under the `Computer Vision` category, select `Object Detection with Bounding Boxes`.

3. You will be redirected to a graphical user interface (GUI) for configuring the annotation environment. Switch to `Code` mode and copy-paste the following pseudo-code snippet:

```
<View>

<Image name="image" value="$image"/>

<RectangleLabels name="label" toName="image">

<Label value="Illustration" background="#FF0052"/><Label value="Finger" background="#00C68D"/><Label value="Table" background="#0055DA"/></RectangleLabels>

</View>

```

Finally, don't forget to click `Save`.

## 3. Connecting External Storage

We now have a project with an annotation interface, but no data has been imported yet. Although Label Studio allows for importing items one by one, it is more convenient to perform bulk imports by folder.

1. To do this, click the blue `Connect Cloud Storage` button and select `Local Files`.

2. Enter a name for the storage (e.g., "Training Data") and provide the absolute local path to the `subdirectory` folder.

```
/home/user/labelstudio/subdirectory
```
Then, click `Verify Connection`, followed by `Next`.

3. In the `Import Settings & Preview` menu, under `Import Method`, select the option `Files - Automatically creates a task for each storage object`. You can skip the `File Name Filter` option; then click `Next` and `Save & Sync`.

If you modify the files in the folder, you can return to the `Cloud Storage` menu and use `Sync Storage` to import the new images.

4. Add images to your subdirectory and click `Sync Storage` so that they appear as "tasks" within your annotation environment.

## 4: Label Studio Annotation Environment

The provided pseudo-code defines a simple environment with three classes:

- Illustration
- Finger
- Table

Within the Label Studio project interface, you can adjust annotation project settings, organize your tasks, and access the annotation environment by clicking the `Label All Tasks` button.

The annotation environment displays your image. You can draw bounding boxes and assign them to specific classes using the number keys. Once the boxes have been drawn (or if there are no objects to annotate), click the `Submit` button to save your work in Label Studio. If an image is invalid and should be excluded from the dataset, you can use the `Skip` button.

You can zoom in or out on images using the `CTRL +` and `CTRL -` shortcuts. The left sidebar provides several tools, including an action history and information regarding classes and their relationships (for hierarchical ontologies).

## 5: Importing a Pre-annotated Dataset for Modification and Correction

Below is the structure of our `labelstudio/` directory, which is required to import a pre-annotated dataset in YOLO format into Label Studio.

```
labelstudio
└── subdirectory
├── classes.txt
├── images
├── 1.jpg
├── 2.jpg
└── n.jpg
└── labels
├── 1.txt
├── 2.txt
└── n.txt
```

### 5.1 The `classes.txt` File

An annotation in YOLO format is structured as follows: `class center_x center_y width height`, with coordinates normalized between 0 and 1 and limited to 6 decimal places.

```
0 0.41880 0.28368 0.34066 0.32192
```

YOLO notation represents classes using a number ranging from 0 to *n*. The `classes.txt` file contains the list of classes, organized according to the numerical order used in the dataset being processed.

```
Illustration
Finger
Painting
```
Images and their corresponding labels must have the exact same filename; during annotation, any image without a corresponding `.txt` file will be treated as unannotated during training.

### 5.2 Converting a YOLO Task to JSON

After closing Label Studio (using `CTRL+C` without deactivating the virtual environment), you can use the built-in YOLO-to-JSON task conversion utility with the following command:

```
label-studio-converter import yolo -i /home/user/labelstudio/subdirectory -o output.json --image-root-url "/data/local-files/?d=subdirectory/images"
```

If the conversion is successful, two new files should appear in the directory tree. 

```
labelstudio
├── output.json
├── output.label_config.xml
└── subdirectory
├── classes.txt
├── images
├── 1.jpg
├── 2.jpg
└── n.jpg
└── labels
├── 1.txt
├── 2.txt
└── n.txt
```

You can open the JSON file in your browser to verify that the annotations have been correctly converted into the Label Studio format. For your annotations to be functional, ensure that they contain an "annotations" section that includes the x, y, width, and height parameters, as well as a "rectanglelabels" element.

```json
{
   "data":{
      "image":"/data/local-files/?d=one/images/4283.jpg"
   },
   "annotations":[
      {
         "result":[
            {
               "id":"306500c114",
               "type":"rectanglelabels",
               "value":{
                  "x":30.419921875,
                  "y":36.8326334733053,
                  "width":58.49609375,
                  "height":33.9532093581284,
                  "rotation":0,
                  "rectanglelabels":[
                     "Illustration"
                  ]
               }
            }
         ]
      }
   ]
}
```

### 5.3 Importing the converted images and annotations

Restart Label Studio, navigate to your project, then select the `Import` menu and the `Upload Files` button.

## 6: Exporting a dataset from Label Studio

To export a project from Label Studio, simply use the `Export` button and select one of the export formats offered by the software (COCO, YOLO, or Pascal VOC XML). The exported file will be compressed in .zip format. You can also export directly in JSON TASK format to feed into a conversion pipeline, should Label Studio not support your specific requirements.