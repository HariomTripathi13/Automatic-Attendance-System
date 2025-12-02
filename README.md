# 👁️‍🗨️ Automatic Attendance System using Face Recognition

This project is an AI-powered automatic attendance system that uses real-time face detection and recognition to mark attendance efficiently. It utilizes **OpenCV** and the **face_recognition** library to verify identities via a webcam and logs attendance into a CSV file.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)

---

## 📌 Features

- 🔍 **Real-time Face Detection:** Detects faces instantly using webcam feed.
- 🧠 **Accurate Recognition:** Uses 128-d face encodings for high-accuracy matching.
- 🗂️ **Automated Logging:** Saves name and timestamp to a CSV file automatically.
- 🛡️ **Duplicate Prevention:** Ensures attendance is marked only once per session (logic can be customized).
- 📸 **Dynamic Loading:** Automatically loads and encodes images from the `photos/` folder on startup.

---

## 📁 Project Structure

```text
Automatic-Attendance-System/
├── photos/                     # Folder containing images of known people
│   ├── Bill_Gates.jpg
│   └── Elon_Musk.jpg
├── main.py                     # Main Python script
├── requirements.txt            # List of dependencies
├── attendance.csv              # Output log (auto-generated)
└── README.md                   # Project documentation
````

-----

## 🛠️ Installation & Setup

### Prerequisites

  * Python 3.7+ installed.
  * **For Windows Users:** You likely need **Visual Studio C++ Build Tools** installed to compile the `dlib` dependency. You can download them [here](https://www.google.com/search?q=https://visualstudio.microsoft.com/visual-cpp-build-tools/).

### Step 1: Clone the Repository

```bash
git clone [https://github.com/YOUR-USERNAME/Automatic-Attendance-System.git](https://github.com/YOUR-USERNAME/Automatic-Attendance-System.git)
cd Automatic-Attendance-System
```

### Step 2: Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies

This project relies on `cmake`, `dlib`, and `face_recognition`.

**Windows Users:** Run this first to ensure dlib installs correctly:

```bash
pip install cmake
pip install dlib
```

**Then install the rest of the requirements:**

```bash
pip install -r requirements.txt
```

> **Note:** If `pip install dlib` fails, ensure you have the C++ Build Tools installed and restart your terminal.

-----

## 🚀 How to Run

1.  **Add Photos:**
    Place images of the people you want to recognize in the `photos/` folder.

      * *Filename format:* The filename becomes the person's name (e.g., `John Doe.jpg` → Name: "John Doe").

2.  **Run the Script:**

    ```bash
    python main.py
    ```

3.  **Operation:**

      * The webcam will open.
      * When a known face is detected, a green box will appear, and the name will be displayed.
      * Attendance is logged immediately in the background.
      * Press **'q'** to quit the program.

4.  **Check Output:**
    Open `attendance.csv` to view the logged records.

-----

## ⚠️ Troubleshooting

  * **"CMake must be installed to build dlib":** Run `pip install cmake` and try again.
  * **"No module named 'face\_recognition'":** Ensure you ran `pip install -r requirements.txt` inside your virtual environment.
  * **Webcam not opening:** Check if another app (like Zoom or Teams) is using the camera.

-----

## 📜 License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).