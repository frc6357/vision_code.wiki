# Image Cap

## Description 
This object captures and stores the initial image taken from the camera.

<br>

## Methods:

<br>

* `ImageCap(int port)`
    - Constructor
        - `int port`: Port number of camera
<br>

* `capImage(int port)`
    - Captures an image from the specified camera
        - `int port`: Port number of camera

<br>

* `writeImage(Mat image, String filename, String path = "./")`
    - Writes image to specified path with file name
        - `Mat image`: image object
        - `String filename`: name of written file
        - `String path`: Path to save image at, or defaults to project directory