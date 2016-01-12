
Have you ever done a diagram on the whiteboard that you wanted to save online and edit later? That dream can become a reality. This application will take in a photo and output a diagram. It will do this using a Convolutional Neural Network.   

#### Upload image of diagram

![whiteboard diagram](http://s21.postimg.org/5x8g6schz/IMG_20160106_185158.jpg)

#### Classify the diagram components with a neural network

![Nuerons](http://www.unikaz.asia/sites/default/files/public/partners/photos/i-mozg/wallpaper-2870969.jpg)

#### Generate a digital copy of the diagram

![diagram in the cloud](http://s7.postimg.org/3s911txbf/Settlers_Conceptual_Model_New_Page.png)



## Implementation Details

* Collect a lot of data (Hand drawn diagrams)
* Use the [Tensorflow](https://www.tensorflow.org/) Convolutional Neural Network implementation to train a machine learning model that classifies diagram components in the images
* Server api
* Database
* Have a GUI to:
  * Upload Images
  * Mark components of generated diagram as correct or incorrect
  * "correct" generated diagram
  * View saved diagrams / data files
* GUI can be an app or website or both

## Previous Work

I have a proof of concept implementation using a Support Vector Machine and a Histogram of Oriented Gradients classifier. The problem with using the HOG detector is that it is built to detect 3-dimensional objects in 2-d images instead of 2-d objects in 2-d images. I also did not have enough data. The result of some rectangle classification can be seen below.

## Rectangle Classification
![Classified Rectangles](http://s13.postimg.org/aicyt3r07/spotteddiagram.jpg)
![Classified Rectangles](http://s14.postimg.org/vjo06v0u9/spotteddiagram_4.png)

## Interested Individuals

* Tyler Davis
* Danny North
* Steve Pulsipher
* Caleb Tonkinson
* Joshua Katuka
* Steven Carroll
* Jameson Saunders