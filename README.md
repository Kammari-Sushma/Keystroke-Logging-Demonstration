# ⌨️ Keylogger Control Panel

⚠️ **Disclaimer:** *This project is strictly for educational purposes, authorized system auditing, and personal data backup. The developer assumes no liability and is not responsible for any misuse or damage caused by this program. Never use this software on a device or network without the explicit, informed consent of the owner.*

---

## 📖 Project Overview
The Keylogger Control Panel is a lightweight, locally hosted keystroke logging application featuring an interactive Graphical User Interface (GUI). Once initiated, it actively monitors and records all keyboard events (both presses and releases) in the background. Captured keystrokes are automatically formatted and stored locally in two separate files: a standard text file (`logs.txt`) for easy reading, and a structured JSON file (`logs.json`) for data serialization and programmatic analysis.

## ✨ Features
* **Modern GUI Dashboard:** A user-friendly interface to easily start and stop the monitoring process without interacting with the command line.
* **Dual-Format Logging:** Automatically saves captured data in both `.txt` (human-readable) and `.json` (structured data) formats.
* **Real-Time Capture:** Hooks into global keyboard events to accurately record keys as they are pressed and released.
* **Local Storage:** All data is kept securely on the local machine; no data is transmitted over the internet.

## 🛠️ Technology Stack
* **Language:** Python 3
* **GUI Framework:** Tkinter (Python standard library)
* **Keystroke Monitoring:** `pynput` library (`pynput.keyboard`)
* **Data Serialization:** `json` module (Python standard library)

## 👥 Target Audience & End Users
* **Cybersecurity Students:** To study spyware mechanisms, understand system vulnerabilities, and learn defensive programming.
* **System Administrators:** To audit local system usage or troubleshoot keyboard hardware issues.
* **Parents & Guardians:** To monitor local computer activity and promote safe digital habits.
* **General Users:** To act as a background fail-safe that logs typed text, helping recover unsaved work during application crashes.

