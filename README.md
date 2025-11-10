# SImple-Motion_Detection
 A computer vision–based motion detection system built with OpenCV that identifies and tracks moving vehicles in video footage. The system compares consecutive frames to detect motion, applies image processing techniques like blurring, thresholding and outlines detected moving vehicles with bounding boxes for clear visualization. 

This project identifies and tracks moving vehicles in video footage by comparing consecutive frames and highlighting areas of motion.
It then applies a series of image processing techniques to enhance detection accuracy, minimize noise, and outline motion regions with bounding boxes.
The motion detection process begins by capturing consecutive frames from the input video. The system then computes the absolute difference between these frames to identify regions where movement has occurred. This difference image is converted to grayscale and smoothed using a Gaussian blur to minimize noise and small variations. Next, thresholding is applied to separate moving regions from the static background, producing a binary image where motion areas appear white. To further enhance these regions, dilation is used to fill small gaps and strengthen object boundaries. Finally, contours are detected from the processed image, and bounding boxes are drawn around the moving objects to clearly highlight motion within the video.

Techniques Implemented

1. Frame Differencing
Purpose: Detects motion by comparing consecutive video frames.
2. Grayscale Conversion
Purpose: Simplifies image data by removing color information and focusing only on intensity.
3. Gaussian Blur
Purpose: Reduces image noise and smooths intensity variations to minimize false detections.
4. Thresholding
Purpose: Converts the grayscale image into a binary image to clearly separate motion regions from the background.
5. Contour Detection
Purpose: Identifies and outlines the detected motion areas to locate and track moving objects.

Libararies Requirement
1. OpenCV (cv2) – A powerful computer vision library used for video processing, frame differencing, contour detection, and motion tracking.
2. Google Colab Patches (google.colab.patches) – Provides the cv2_imshow function to display images and video frames directly within Google Colab notebooks.



                                       

