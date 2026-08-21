# Exp-5--Record-Implementation-of-Filters-Completion-requirements
# EXNO.5 Record Implementation of Filters
# Aim
To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

The program performs the following operations: Read and display an input image Apply Averaging filter Apply Weighted Averaging filter Apply Gaussian filter Apply Median filter Apply Laplacian sharpening using kernel Apply Laplacian operator Display all outputs for comparison

# Software Used
Anaconda – Python 3.7 Jupyter Notebook / VS Code OpenCV (cv2) NumPy Matplotlib

# Algorithm
Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2: Read the input image (e.g., image.jpg).

Step 3: Convert the image from BGR to RGB format for display.

Step 4: Apply Averaging Filter using cv2.blur().

Step 5: Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D().

Step 6: Apply Gaussian Filter using cv2.GaussianBlur().

Step 7: Apply Median Filter using cv2.medianBlur().

Step 8: Apply Laplacian Sharpening using Kernel with cv2.filter2D().

Step 9: Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian().

Step 10: Display all filtered images using a grid layout for comparison.

# program
# NAME : Dhivyan S
# REG NO : 212224230067
```
import cv2
import matplotlib.pyplot as plt
import numpy as np
image1=cv2.imread("photo1.jpeg")
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
kernel=np.ones((11,11),np.float32)/169
image3=cv2.filter2D(image2,-1,kernel)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Average Filter Image")
plt.axis("off")
plt.show()

kernel1=np.array([[1,2,1],[2,4,2],[1,2,1]])/16
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
image3=cv2.filter2D(image2,-1,kernel1)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Weighted Average Filter Image")
plt.axis("off")
plt.show()

gaussian_blur=cv2.GaussianBlur(image2,(33,33),0,0)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(gaussian_blur)
plt.title("Gaussian Blur")
plt.axis("off")
plt.show()

median=cv2.medianBlur(image2,13)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(median)
plt.title("Median Blur")
plt.axis("off")
plt.show()

kernel2=np.array([[-1,-1,-1],[2,-2,1],[2,1,-1]])
image3=cv2.filter2D(image2,-1,kernel2)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()

laplacian=cv2.Laplacian(image2,cv2.CV_64F)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(laplacian)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()
```
# output
<img width="920" height="583" alt="image" src="https://github.com/user-attachments/assets/9a609c6f-a0f1-4383-ac6c-d93fdaf0e9cf" />
<img width="685" height="427" alt="image" src="https://github.com/user-attachments/assets/d54e8a04-2977-4d1a-80be-f0781168e478" />
<img width="677" height="423" alt="image" src="https://github.com/user-attachments/assets/4a89407e-7eec-4519-9400-e5bf37a35a77" />
<img width="932" height="571" alt="image" src="https://github.com/user-attachments/assets/1e7e995b-ba95-4fd3-8c2f-c51b0aac6554" />
<img width="662" height="437" alt="image" src="https://github.com/user-attachments/assets/a48bf67a-81c7-45ea-abf9-107362f860ce" />
<img width="678" height="425" alt="image" src="https://github.com/user-attachments/assets/90464339-b2c3-405f-a256-8774ba58f730" />

# Result
Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV. The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction. Result
