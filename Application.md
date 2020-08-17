# IRCGN-head-compare application

## Table of contents

<!--ts-->
   * [Build with](#build-with)
   * [Getting Started](#getting-started)
     * [Dependencies Installation](#dependencies-installation)
       * [Libraries](#libraries)  
       * [Other dependencies](#other-dependencies)  
   * [Services](#services)
     * [All services](#all-services)
     * [Pipeline](#pipeline)
   * [Usage](#usage-of-the-services)
      * [Extract faces](#extract-faces)
      * [Get faces feature](#get-faces-feature)
        * [Lips opening](#lips-opening)
        * [Euler angles](#euler-angles)
        * [Expression](#expression)
        * [Masks](#masks)
      * [Transform all features to CSV](#transform-all-features-to-CSV)
      * [Train neural network](#train-neural-network)
      * [Generate image](#generate-image)
   * [Development and source code](#development-and-source-code)
      * [File structure](#file-structure)
      * [To improve](#to-improve)
<!--te-->

 ## Built with

  * [Python](https://www.python.org/) - Python is a programming language that lets you work quickly and is great for deep learning
  * [Tensorflow](https://www.tensorflow.org) - TensorFlow is an open source machine learning tool developed by Google
  * [Keras](https://keras.io/) - Keras is an open-source neural-network library written in Python, it is capable of running on top of Tensorflow
  * [OpenCV](https://keras.io/) - Keras is an open-source neural-network library written in Python, it is capable of running on top of Tensorflow
  * [Doxygen](https://www.doxygen.nl/index.html) - Doxygen is a free licensed documentation generator capable of producing software documentation from the source code of a program

## Getting started

### Dependencies installation

Python 3.5+ or Python 2.7 

#### Libraries
[Face-alignment](https://github.com/1adrianb/face-alignment) written by Bulat Adrian and Tzimiropoulos Georgios

`pip install face-alignment`

[Face-expression-recognition](https://github.com/WuJie1010/Facial-Expression-Recognition.Pytorch) written by Jie Wu

It doesn't need a specific installation except dependencies below (pytorch)

#### Other dependencies
opencv-python
PIL
pytorch (>=1.0)
matplotlib
numpy
panda
for optimal performance it is highly recommended to run the code using a CUDA enabled GPU.

## Services

Quick overview of all implemented services. Each services works on his own, so if you only want to extract faces of an input video, you can.

### All services

**Extract faces** : extract faces from a video
**Get faces feature** : get face orientation (Euler's angles), lips opening, expression and masks of each faces contained in a directory
**Transform all features to CSV** : put these feature into a CSV for neural network training purpose
**Train neural network** : train InfoGAN network
**Generate image** : generate an image with given parameter

### Pipeline

![Pipeline scheme](https://i.ibb.co/yqYzXjv/Pipeline.jpg)