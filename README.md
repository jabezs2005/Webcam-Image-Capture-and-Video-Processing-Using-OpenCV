# Image Capture and Video Processing Using OpenCV

## Aim

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

1. Write the frame as a JPG file.
2. Display the video.
3. Display the video by resizing the window.
4. Rotate and display the video.

---

## 🛠️ Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (`cv2`)
- NumPy

### Install Required Libraries

```bash
pip install opencv-python numpy
```

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam using `cap.read()`.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame using `cv2.resize()` and display the resized video.

### Step 6:
Rotate the video by 90 degrees clockwise using `cv2.rotate()`.

### Step 7:
Release the webcam and close all OpenCV windows using `cap.release()` and `cv2.destroyAllWindows()`.

---

## 💻 Program

### Developed By: JABEZ S
**Name:** 212223040070

### Register No:
____________________________

---

### 1. Import the Required Libraries

```python
import cv2
import numpy as np
```

### 2. Write the Frame as a JPG Image

```python
import cv2

# Initialize webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Cannot access webcam")

else:
    print("Webcam started successfully")
    print("Press SPACE to capture the image")
    print("Press ESC to exit")

    while True:
        ret, frame = cap.read()

        if not ret:
            print("Failed to capture frame")
            break

        # Display webcam video
        cv2.imshow("Webcam Capture", frame)

        key = cv2.waitKey(1) & 0xFF

        # Capture image when SPACE is pressed
        if key == 32:
            cv2.imwrite("captured_image.jpg", frame)
            print("Image saved as captured_image.jpg")
            break

        # Exit when ESC is pressed
        elif key == 27:
            break

# Release webcam
cap.release()
cv2.destroyAllWindows()
```

**Output:** The captured image is saved as `captured_image.jpg` in the current working directory.

### 3. Display the Live Video

```python
import cv2

# Initialize webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Cannot access webcam")

else:
    print("Live video started")
    print("Press Q to stop the video")

    while True:
        ret, frame = cap.read()

        if not ret:
            print("Failed to capture video")
            break

        # Display live video
        cv2.imshow("Live Webcam Video", frame)

        # Exit when Q is pressed
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

# Release webcam
cap.release()
cv2.destroyAllWindows()
```

**Output:** The live webcam video is displayed continuously in a separate window.

### 4. Display the Video by Resizing the Window

```python
import cv2

# Initialize webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Cannot access webcam")

else:
    print("Resized video started")
    print("Press Q to stop the video")

    while True:
        ret, frame = cap.read()

        if not ret:
            print("Failed to capture video")
            break

        # Resize frame to 640 x 480
        resized_frame = cv2.resize(frame, (640, 480))

        # Display resized video
        cv2.imshow("Resized Video - 640x480", resized_frame)

        # Exit when Q is pressed
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

# Release webcam
cap.release()
cv2.destroyAllWindows()
```

**Output:** The live webcam video is displayed at a resolution of 640 × 480 pixels.

### 5. Rotate and Display the Video

```python
import cv2

# Initialize webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Cannot access webcam")

else:
    print("Rotated video started")
    print("Press Q to stop the video")

    while True:
        ret, frame = cap.read()

        if not ret:
            print("Failed to capture video")
            break

        # Rotate frame 90 degrees clockwise
        rotated_frame = cv2.rotate(
            frame,
            cv2.ROTATE_90_CLOCKWISE
        )

        # Display rotated video
        cv2.imshow("Rotated Video - 90 Degrees Clockwise", rotated_frame)

        # Exit when Q is pressed
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

# Release webcam
cap.release()
cv2.destroyAllWindows()
```

**Output:** The live webcam video is rotated by 90 degrees clockwise and displayed.

---

## 📸 Output

### i) Write the Frame as JPG Image

The webcam captures an image and saves it as `captured_image.jpg`.

<!-- Add captured_image.jpg screenshot here -->
<img width="1512" height="982" alt="Screenshot 2026-12-08 at 8 22 32 AM" src="https://github.com/user-attachments/assets/353fbceb-96d4-480e-8ca0-22acf5030ddb" />



### ii) Display the Video

The live webcam video is displayed continuously.

<!-- Add live webcam screenshot here -->
<img width="1512" height="982" alt="Screenshot 2026-12-08 at 8 22 57 AM" src="https://github.com/user-attachments/assets/e386c72d-8127-4147-bcf1-2e28758b9bd3" />


Screenshot 2026-12-08 at 8.22.57 AM


### iii) Display the Video by Resizing the Window

The webcam video is resized to 640 × 480 resolution.

<!-- Add resized video screenshot here -->
<img width="1512" height="982" alt="Screenshot 2026-12-08 at 8 23 21 AM" src="https://github.com/user-attachments/assets/aa7eb99b-1f9d-4345-b5a9-e36b0956858f" />



### iv) Rotate and Display the Video

The webcam video is rotated by 90 degrees clockwise.

<!-- Add rotated video screenshot here -->
<img width="1512" height="982" alt="Screenshot 2026-12-08 at 8 23 46 AM" src="https://github.com/user-attachments/assets/96fc173d-2a68-4d25-bb97-cf6ee4e6bfaf" />

---

## Result

Thus, the image was successfully captured from the webcam and saved as a JPG file. Live video was displayed, resized to 640 × 480 resolution, and rotated by 90 degrees clockwise using Python and OpenCV.

**The experiment was completed successfully using OpenCV.**
