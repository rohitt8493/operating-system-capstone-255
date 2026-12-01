# operating-system-capstone-rohit-255-
# 💻 OS Resource Management Simulator

### Operating System Capstone Project

A Python-based Operating System Resource Management Simulator that demonstrates major OS concepts, including CPU Scheduling, Memory Management, Deadlock Management, and Disk Scheduling.

## 👨‍🎓 Student Details

- **Name:** Rohit
- **Roll Number:** 2401010255
- **Course:** B.Tech CSE Core
- **Project Type:** Capstone Project
- **Technology:** Python
- **Platform:** Google Colab / Jupyter Notebook

---

## 📌 Project Overview

The OS Resource Management Simulator is designed to demonstrate how an operating system manages its resources.

This project provides a menu-driven application that allows users to explore different resource-management algorithms and understand their working through practical execution and output.

## 🚀 Features

### 1. CPU Scheduling
Implements four CPU scheduling algorithms:

- First Come First Serve (FCFS)
- Shortest Job First (SJF)
- Priority Scheduling
- Round Robin Scheduling

Calculates:
- Completion Time
- Waiting Time
- Turnaround Time
- Average Waiting Time
- Average Turnaround Time

### 2. Memory Management

Implements three memory allocation techniques:

- First Fit
- Best Fit
- Worst Fit

Displays memory allocation and remaining memory in each block.

### 3. Deadlock Management

Implements Banker's Algorithm to check whether the system is in a safe or unsafe state.

Features:
- Allocation Matrix
- Maximum Matrix
- Need Matrix
- Available Resources
- Safe Sequence Detection

### 4. Disk Scheduling

Implements four disk scheduling algorithms:

- FCFS (First Come First Serve)
- SSTF (Shortest Seek Time First)
- SCAN
- C-SCAN

Calculates total disk head movement for each algorithm.

---

## 🛠️ Technologies Used

- Python 3
- Google Colab
- Jupyter Notebook
- Python Functions
- Lists and Dictionaries
- Sorting Algorithms
- Operating System Algorithms

## 📂 Project Structure

```text
OS-Resource-Management-Simulator/
│
├── Rohit_os_capstone_.ipynb
│
└── README.md
```

## ⚙️ How to Run the Project

### Method 1: Google Colab

1. Open Google Colab.
2. Upload `Rohit_os_capstone_.ipynb`.
3. Open the notebook.
4. Run the code cell.
5. Select an option from the main menu.
6. View the results.

### Method 2: Jupyter Notebook

1. Install Python 3.
2. Install Jupyter Notebook:

```bash
pip install notebook
```

3. Open the terminal.
4. Navigate to the project folder.
5. Run:

```bash
jupyter notebook
```

6. Open the notebook and execute the code.

---

## 📊 Sample Output

```text
=======================================================
       OS RESOURCE MANAGEMENT SIMULATOR
=======================================================

MAIN MENU

1. CPU Scheduling
2. Memory Management
3. Deadlock Management
4. Disk Scheduling
5. Run Complete Demonstration
6. Exit

Enter your choice: 3

--- DEADLOCK MANAGEMENT ---

System is in SAFE STATE

Safe Sequence:
['P1', 'P3', 'P4', 'P0', 'P2']
```

### Disk Scheduling Sample Results

| Algorithm | Head Movement |
|---|---:|
| FCFS | 640 |
| SSTF | 236 |
| SCAN | 331 |
| C-SCAN | 382 |

## 🎯 Project Objectives

- Understand CPU scheduling algorithms.
- Learn different memory allocation techniques.
- Understand deadlock prevention and safe-state detection.
- Compare disk scheduling algorithms.
- Understand how operating systems manage resources.
- Develop practical programming skills using Python.

## 📚 Learning Outcomes

After completing this project, I learned:

- How CPU scheduling works.
- How memory is allocated to processes.
- How Banker's Algorithm identifies a safe sequence.
- How disk scheduling reduces head movement.
- How Python can simulate operating system concepts.

## 🔮 Future Improvements

- Add a graphical user interface (GUI).
- Allow users to enter custom process data.
- Add Gantt charts for CPU scheduling.
- Add graphical memory allocation visualization.
- Generate performance comparison charts.
- Add more operating system algorithms.

## 👨‍💻 Author

**Rohit**

B.Tech CSE Core  
Roll Number: 2401010255

---

⭐ If you find this project useful, feel free to star this repository!

**Thank You!**
