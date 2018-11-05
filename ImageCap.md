# ImageCap

## Description 
This object captures and stores the initial image taken from the camera.

<br>

## Methods:

<br>

* `ImageCap(int port)`
    - Constructor
        - `int port`: Port number of camera
<br>

* `void capImage(int port)`
    - Captures an image from the specified camera
        - `int port`: Port number of camera

<br>

* `void writeImage(Mat image, String filename, String path = "./")`
    - Writes image to specified path with file name
        - `Mat image`: image object
        - `String filename`: name to write to the file
        - `String path`: Path to save image at, or defaults to project directory

<br>

* `void viewImage()`
    - Creates a new window and shows the image. Window waits for key press for window destroy

<br>

* `Mat getImage()`
    - Returns stored image as Mat object