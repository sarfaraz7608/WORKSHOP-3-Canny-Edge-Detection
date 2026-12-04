# WORKSHOP 3 – Canny Edge Detection
# NAME : SARFARAZ I
# REG NO : 212225230252
# Aim
To detect edges in an image using the Canny Edge Detection technique with OpenCV and display both the original image and the detected edges.
# Requirements
- Python
- Jupyter Notebook
- OpenCV (cv2)
- Matplotlib
- Input image (me.jpeg)
# Steps
1. Open Jupyter Notebook.
2. Import the required libraries, OpenCV and Matplotlib.
3. Read the input image (me.jpeg) in grayscale format.
4. Apply Gaussian Blur to the image to reduce noise.
5. Apply the Canny Edge Detection algorithm using threshold values of 50 and 150.
6. Display the original grayscale image.
7. Display the detected edges.
# Algorithm
Input Image
     ↓
Convert Image to Grayscale
     ↓
Apply Gaussian Blur
     ↓
Canny Edge Detection
     ↓
Display Original Image
     ↓
Display Detected Edges
# PROGRAM
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('3.jpeg', cv2.IMREAD_GRAYSCALE)

blurred = cv2.GaussianBlur(img, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10, 5))
plt.subplot(121), plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')

plt.subplot(122), plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')

plt.show()
```
# OUTPUT

**Original Image**

<img width="353" height="485" alt="image" src="https://github.com/user-attachments/assets/0737cc4e-94ac-46da-87f2-b94c9c3d21ff" />

**Detected Edges**

<img width="362" height="484" alt="image" src="https://github.com/user-attachments/assets/b248b622-3d6b-4f0e-9a13-01b8620a8555" />


# RESULT
THUS, the edges in the input image were successfully detected using the Canny Edge Detection technique with OpenCV.
