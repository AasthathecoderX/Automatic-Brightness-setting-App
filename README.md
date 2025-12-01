# 🌞 Automatic Brightness App

An Android application that automatically adjusts the device’s screen brightness based on real-time ambient light sensor readings.📱💡

---

## ✨ Features

- 🔄 Automatically adjusts screen brightness according to surrounding light levels using the device’s light sensor.
- 🔒 Requests and uses system permission to modify screen brightness safely.  
- ⚡ Runs in real time and reacts instantly to changes in ambient light.  
- 🎨 Minimal UI with only a simple logo screen, keeping the focus on core functionality.  

---

## 🏗️ Tech Stack

- 🤖 Android (Java)  
- 🧠 SensorManager & Light Sensor (TYPE_LIGHT) APIs for ambient light detection. 
- 🔧 System Settings APIs to control screen brightness programmatically.  

---

## 📲 Installation

1. Download the latest `APK` from the project’s releases or build it from source.  
2. Transfer the APK to your Android device (or use Android Studio’s install).  
3. Open the APK on your phone and follow the installation prompts.  
4. Launch the **Automatic Brightness App** from your app drawer.  

---

## 🚀 How It Works

1. On launch, the app requests permission to modify system brightness.  
2. The app registers a listener for the ambient light sensor and receives lux values in real time.[web:20][web:26]  
3. A brightness value is calculated from the sensor data and applied to the device’s screen brightness setting.[web:16][web:22]  
4. As the ambient light changes (e.g., moving from dark room to sunlight), the screen brightness is automatically updated.  

---

## 🧑‍💻 Project Structure

- `MainActivity.java` – Core logic: permission handling, sensor listener, brightness adjustment.  
- `activity_main.xml` – UI layout with a single logo view (no buttons or extra screens).  

---

## ✅ Permissions

The app uses the following key permission:

- `android.permission.WRITE_SETTINGS` – Required to change the system screen brightness level.  

You may need to manually grant this permission from the system settings screen the first time you run the app.



