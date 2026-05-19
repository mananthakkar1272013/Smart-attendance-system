
🤖 AI Face Recognition Attendance System
A smart attendance system that automatically detects faces using a webcam and marks attendance on a website in real-time.
This project replaces manual attendance registers with an AI-powered automated solution.

Example folder structure:

images/
   demo1.png
   demo2.png
🚀 Features
Real-time face detection using webcam
Face recognition using stored images
Automatic attendance marking
Prevents proxy attendance
Saves attendance with date & time
Displays recognized names on screen
Updates attendance on website/database
Works completely automatically
❗ Problem This Solves
Traditional attendance methods:
Take time ⏱️
Can be faked ❌
Need manual work 📋
This system:
Saves time
Improves accuracy
Fully automates attendance
Perfect for:
Schools
Coaching classes
Offices
Colleges
🧠 How It Works
1️⃣ The webcam captures live video.
2️⃣ Stored images of authorized people are encoded.
3️⃣ AI compares live faces with stored faces.
4️⃣ If a match is found → attendance is marked.
5️⃣ Name + time is saved to the system/website.
6️⃣ Unknown faces are ignored.
🛠️ Tech Stack
Software
Python 🐍
OpenCV 👁️
face_recognition library
NumPy
CSV / Database for attendance storage
Hardware
Laptop / PC
Webcam
💻 Installation & Setup
1️⃣ Clone the repository
Bash
git clone https://github.com/yourusername/face-attendance-system.git
cd face-attendance-system
2️⃣ Install required libraries
Bash
pip install -r requirements.txt
3️⃣ Add face images
Add images of people inside the ImagesAttendance folder.
Example:

ImagesAttendance/
   Manan.jpg
   Rahul.jpg
   Priya.jpg
Image file name = Person name.
4️⃣ Run the program
Bash
python face_attendance.py
The webcam will start and attendance will be marked automatically.
📂 Project Structure

face-attendance-system/
│
├── ImagesAttendance/
├── Attendance.csv
├── face_attendance.py
├── requirements.txt
└── README.md
🎯 Future Improvements
Cloud database integration ☁️
Mobile app dashboard 📱
Email/SMS notifications 📩
Multi-camera support 📷
Live attendance analytics 📊
Mask detection support 😷
📈 Real World Applications
Smart classrooms
Office employee tracking
Event entry systems
Secure building access
This project can be converted into a real product for companies.
🙋‍♂️ Author
Manan Thakkar
Student • AI & Robotics Enthusiast 🤖
I love building AI projects and automation systems.
⭐ Support
If you like this project, give it a ⭐ on GitHub!
