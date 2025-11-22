🖐️ MediaPipe Computer Vision Projects






A collection of real-time Computer Vision projects built using MediaPipe, OpenCV, and Python.
This repository includes multiple working demos for:

🤚 Hand Tracking

👤 Face Mesh

🧍‍♂️ Full Body Pose & Holistic Tracking

⚡ Motion Tracking

🧠 MediaPipe 3D Face Transform

📦 3D Object Detection with Objectron

These projects showcase real-world CV applications used in AR/VR, gesture systems, AI tools, and motion analytics.

📁 Project Structure
mediapipe-computer-vision-projects/
│
├── Hand Tracking/
├── holistic_tracking/
├── motion_tracking/
├── objectron_3d_detection/
├── README.md
└── requirements.txt
🚀 Projects Included
1️⃣ Hand Tracking

Real-time hand landmark detection using MediaPipe Hands.
Tracks 21 keypoints per hand with high accuracy.

📂 Folder: Hand Tracking/
Use cases: Sign language, gesture control, AI mouse, gaming interaction.

2️⃣ Instant Motion Tracking

Optimized hands & body movement tracking for real-time gesture applications.

📂 Folder: motion_tracking/
Use cases: Interactive apps, AR effects, motion analysis.

3️⃣ Holistic Tracking (Face + Hands + Pose)

A complete AI pipeline using MediaPipe Holistic that detects:

468 face landmarks

21 hand landmarks

33 body pose points

📂 Folder: holistic_tracking/
Use cases: Fitness apps, Snapchat-style AR, dance/movement analysis.

4️⃣ Pose Landmark Detection

Pose detection using MediaPipe BlazePose on images and videos.

📂 Folder: holistic_tracking/ / motion_tracking/
Use cases: Human activity recognition, posture correction.

5️⃣ 3D Object Detection (Objectron)

Detects 3D objects using MediaPipe Objectron with 3D bounding boxes.

📂 Folder: objectron_3d_detection/
⚠️ Works only with Python 3.9 + MediaPipe 0.8.x

Use cases: AR/VR, 3D tracking, robotics.

🛠️ Technologies Used

🐍 Python

🎥 OpenCV

🤖 MediaPipe

🧮 NumPy

📊 Matplotlib

📦 Installation

Install the required dependencies:

pip install -r requirements.txt

▶️ Running Any Project

Generic format:

python folder_name/script_name.py


Example:

python Hand Tracking/hand_tracking.py


For Objectron (3D detection):

python objectron_3d_detection/3D_object_detection_objectron.py


⚠ Requires Python 3.9

⭐ Developer

Mirza Naveed Baig
BCA Final Year | Data Science Enthusiast
India 🇮🇳

🙌 Contribution

Feel free to fork the repo, add new CV projects, or improve existing ones!
PRs are welcome.
