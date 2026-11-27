# Ex.No:07-Record-HOUGH TRANSFORM

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm 
### Step1:

Import all the necessary modules for the program.
### Step2:

Load a image using imread() from cv2 module.
### Step3:

Convert the image to grayscale.
### Step4:

Using Canny operator from cv2,detect the edges of the image.
### Step5:

Using the HoughLinesP(),detect line co-ordinates for every points in the images.Using For loop,draw the lines on the found co-ordinates.Display the image.
## Program 
##  Developed By
## Name:FRANKLIN
## Reg.No:212224240041

### Input image and grayscale image
```py
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread('WhatsApp Image 2026-10-24 at 3.32.56 PM.jpeg') 
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Result of Hough Transform")
plt.axis('off')
```
## output

<img width="371" height="517" alt="image" src="https://github.com/user-attachments/assets/7b30dc24-ebaa-4da3-a9f1-c940bd122c9e" />

<img width="377" height="502" alt="image" src="https://github.com/user-attachments/assets/0a7d2682-075b-4295-9995-65f696fd30df" />

<img width="367" height="500" alt="image" src="https://github.com/user-attachments/assets/7bc29c03-1f0b-4282-b9a1-35e372e8d64e" />

<img width="372" height="510" alt="image" src="https://github.com/user-attachments/assets/a771bd4b-36ab-40e1-8439-3f378297154e" />

<img width="365" height="526" alt="image" src="https://github.com/user-attachments/assets/01c41f7b-b0d6-48b9-96a3-25b34504ce39" />





## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.



