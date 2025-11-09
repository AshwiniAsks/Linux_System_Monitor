# 🖥️ System Monitor Tool

A console-based **System Monitoring** application built in **C++17** for **Linux**.  
It displays **real-time CPU, memory, uptime, and process information**, similar to the `top` command.

---

## 📜 Description
A lightweight terminal tool that monitors CPU and memory usage, system uptime, and active processes in real time using Linux `/proc` filesystem data. Built with modern C++17 and designed for simplicity and clarity.

---

## 🚀 Features
- Real-time CPU & Memory usage tracking  
- Displays system uptime and running processes  
- Shows PID, USER, CPU%, MEM%, RSS, and CMD  
- Adjustable auto-refresh interval  
- Simple terminal-based interface  

---

## 🧰 Technologies Used
- **C++17**
- **Linux System Programming**
- **/proc filesystem**
- **Makefile** for build automation

---
📋 Requirements
Linux OS
g++ compiler (C++17 or newer)

/proc filesystem enabled (default in Linux)

---

## 🗂️ Project Structure
SystemMonitor/
│
├── include/
│ ├── process.h
│ └── system_monitor.h
│
├── src/
│ ├── main.cpp
│ ├── system_monitor.cpp
│ └── process.cpp
│
├── bin/
│ └── system_monitor( binary)
│
└── README.md
---

## ⚙️ Steps to Run the Project

### **1️⃣ Navigate to the Project Folder**

1) Navigate to : cd ~/SystemMonitor
2) Create a bin Folder (if it doesn’t exist then skip this)  : mkdir -p bin
3) compile  it : g++ -std=c++17 -O2 -Iinclude src/*.cpp -o bin/system_monitor

4) Stop the Program   : Press Ctrl + C to exit.

---