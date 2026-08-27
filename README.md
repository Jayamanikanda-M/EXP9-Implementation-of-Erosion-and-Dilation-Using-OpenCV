# EXP9-Implementation-of-Erosion-and-Dilation-Using-OpenCV

# Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

Image Erosion

Image Dilation

# Software Used
. Anaconda – Python 3.7

. Jupyter Notebook / VS Code

. OpenCV (cv2)

. NumPy

. Matplotlib

# Algorithm
Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Create a blank image using NumPy.

Step 3:
Insert text onto the image using OpenCV's text drawing function.

Step 4:
Display the original image.

Step 5:
Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion
Apply the erosion operation using the created kernel. Remove pixels from the boundaries of foreground objects. Display the eroded image.

Step 7: Image Dilation
Apply the dilation operation using the same kernel. Add pixels to the boundaries of foreground objects. Display the dilated image.

Step 8:
Compare the original, eroded, and dilated images.

# Program
# Developed By Name: JAYAMANIKANDA M 
# Register No: 212225230113

ORIGINAL IMAGE
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Happy   life', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

```
ERODED IMAGE
```
kernel = np.ones((3, 3), np.uint8)
eroded_image = cv2.erode(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')
```
DILATED IMAGE
```
dilated_image = cv2.dilate(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')
```

# Output:
Original Image

<img width="561" height="435" alt="image" src="https://github.com/user-attachments/assets/80ff8bdb-a119-4d96-bd40-686c444da024" />


A text image containing characters is displayed. The image serves as the input for morphological processing.

Erosion

<img width="556" height="447" alt="image" src="https://github.com/user-attachments/assets/d146c1c5-c031-4c63-8b3d-db7e1ed85467" />


Original image is displayed. Eroded image is displayed. The thickness of the characters is reduced. Object boundaries shrink inward.

Dilation

<img width="562" height="452" alt="image" src="https://github.com/user-attachments/assets/9d4658fa-4a5a-47d4-bcce-02f754d958a1" />


Original image is displayed. Dilated image is displayed. The thickness of the characters increases. Object boundaries expand outward.

# Result:

Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
