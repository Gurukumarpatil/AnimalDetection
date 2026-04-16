# 🌿 WildEye — Wildlife Detection Web App

WildEye is a browser-based application that uses **TensorFlow.js** to detect wildlife in real-time using your device’s camera. The entire inference runs on the client side — no backend required.

---

## 🚀 Features

* 🎥 Real-time wildlife detection using webcam
* 🧠 Pre-trained TensorFlow.js model
* ⚡ Runs entirely in the browser (no server needed)
* 📦 Lightweight React-based frontend
* 🌐 Works offline after initial load

---

## 🛠️ Tech Stack

* **Frontend:** React.js
* **Machine Learning:** TensorFlow.js
* **Language:** JavaScript
* **Tools:** Node.js, npm

---

## 📁 Project Structure

```
WildEye/
├── public/
│   ├── detection/        # Pre-trained model files
│   └── index.html
├── src/
│   ├── components/       # UI + detection logic
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/yourusername/WildEye.git
cd WildEye
```

### 2. Install dependencies

```
npm install
```

### 3. Run the app

```
npm start
```

Open in browser:

```
http://localhost:3000
```

---

## 🧠 How It Works

* The app loads a **pre-trained object detection model** from `/public/detection/`
* Webcam feed is captured using browser APIs
* Frames are passed into the model using TensorFlow.js
* Detected objects are displayed in real-time on the screen

---

## 📌 Notes

* No backend or API is used — everything runs on the client
* Model performance depends on browser and device capability
* First load may take time due to model loading

---

## 🚧 Limitations

* Detection accuracy depends on the pre-trained model
* Limited to classes included in the model
* Performance may drop on low-end devices

---

## 🔮 Future Improvements

* Improve model accuracy with custom training
* Add backend for model updates
* Save detection results (images/logs)
* Deploy as a progressive web app (PWA)

---


## 👨‍💻 Author

**Gurukumar Patil**
Full Stack Developer | AI Enthusiast

---
