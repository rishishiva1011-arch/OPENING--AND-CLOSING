# OPENING--AND-CLOSING
## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm:
### Step1:
Import the necessary packages


### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing operation

 
## Program:

### NAME : Rishikesh S
### REF NO : 212225240118
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Saveetha Engineering College', (50, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create structuring element
kernel = np.ones((5, 5), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Create structuring element
kernel = np.ones((5, 5), np.uint8)

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')


```
## Output:

### Display the input Image

<img width="1620" height="1326" alt="image" src="https://github.com/user-attachments/assets/15e81213-e166-4e67-b705-626397a21098" />


### Display the result of Opening

<img width="1638" height="1320" alt="image" src="https://github.com/user-attachments/assets/1d423570-e36c-481f-ae49-4b0014479253" />


### Display the result of Closing

<img width="1641" height="1308" alt="image" src="https://github.com/user-attachments/assets/e3a85417-8799-42ed-a693-cf67824f74e6" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
