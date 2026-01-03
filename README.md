# Finding The Meme

**Finding the Meme** is a lightweight computer vision application that detects a human face through a webcam feed and displays a randomly selected meme image in real time. The project is designed to demonstrate basic face detection using OpenCV while providing an interactive and entertaining user experience. The application continuously monitors the webcam input and detects faces using computer vision techniques. Once a face is identified, a random meme image is selected from a predefined directory and displayed alongside the live video feed. Each detected face triggers a new meme, creating an engaging and dynamic interaction.

<img width="1365" height="725" alt="image" src="https://github.com/user-attachments/assets/e94070b4-bb1e-4bbb-a47b-9526b1ce0661" />
<img width="1365" height="727" alt="image" src="https://github.com/user-attachments/assets/d398ebc1-cfad-4687-bb4d-b1fc0e5f3e22" />
<img width="1363" height="726" alt="image" src="https://github.com/user-attachments/assets/ac9d92bd-3137-44b5-899b-4894bf4aa1a9" />
<img width="1365" height="725" alt="image" src="https://github.com/user-attachments/assets/706f3dd4-3246-4531-819a-781bc8f7b087" />
<img width="1365" height="725" alt="image" src="https://github.com/user-attachments/assets/085ae4db-075e-4f8b-9c77-ae220d997b60" />

## System Requirements

* Python **3.11 or later**
* A functional webcam
* Supported operating systems: Windows, macOS, or Linux


## Installation and Execution

Follow the steps below to run the application:

1. Ensure that Python 3.11 or a newer version is installed on your system.
2. Install the required dependencies by running the following command in the project directory:

   ```
   pip install opencv-contrib-python numpy
   ```
3. Start the application using:

   ```
   python main.py
   ```
4. Grant webcam access when prompted.
5. When a face is detected, a random meme image will appear next to the webcam feed.
6. Press **`q`** to safely exit the application.


## Adding Additional Memes

You can easily extend the meme collection:

* Add JPG or PNG images to the `memes/` directory.
* The image filename (excluding the file extension) will be used as the meme title.
* There is no limit to the number of memes supported.
* Restart the application after adding new images to apply the changes.


## Conclusion

**Finding the Meme** is a simple yet effective demonstration of real-time face detection using OpenCV. It serves as an excellent beginner-friendly project for learning computer vision concepts while maintaining a fun and interactive outcome.

## 👤 Author

**HOSEN ARAFAT**  

**Software Engineer, China**  

**GitHub:** https://github.com/arafathosense

**Researcher: Artificial Intelligence, Machine Learning, Deep Learning, Computer Vision, Image Processing**
