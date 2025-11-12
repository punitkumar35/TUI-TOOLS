🌐 NetWatch: Real-Time TUI Network Analyzer

NetWatch is a cross-platform Terminal User Interface (TUI) application designed for real-time network monitoring and diagnostics. Built using Python and the Textual framework, it offers a single, clean dashboard inspired by modern network analyzer tools.

✨ Core Features

Component

Description

Visualization

Network Throughput

Displays current Download (DL) and Upload (UL) speeds in real-time, alongside total accumulated data transferred.

Numeric

Live Traffic Graph

A moving spectrum analyzer graph visualizing the DL (cyan) and UL (magenta) traffic history over the last 60 seconds. Includes dynamic scaling and reference markers.

Spectrum Line Graph

Primary Interface

Shows core details (Interface Name, IP Address, MAC Address, Status) for the active network adapter.

Minimalist Top Bar Status

Active Connections

Lists all established and listening TCP/UDP sockets (PID, Process Name, Local Address/Port, Remote Address/Port, Status).

Data Table

Interactive Filter

Allows immediate, real-time searching of the Connections Table by IP, Port, Process Name, or Status.

Input Field

🚀 Installation & Setup

NetWatch is designed to be platform-independent, working seamlessly on Windows, Linux (like Kali/Ubuntu), and macOS.

Prerequisites

Ensure you have Python 3.8+ installed.

Clone the Repository (or download the files):

git clone [your-repo-url]
cd netwatch


Create and Activate a Virtual Environment:
Using a virtual environment prevents conflicts with your system's Python packages.

# Linux/macOS
python3 -m venv venv
source venv/bin/activate

# Windows (Command Prompt)
python -m venv venv
.\venv\Scripts\activate


Install Dependencies:
The required packages (textual and psutil) are listed in requirements.txt.

pip install -r requirements.txt


▶️ Running NetWatch

Run the application directly from your activated virtual environment:

python net_watch.py


⌨️ User Interface and Controls

The application is split into two primary areas: the fixed Dashboard panels (top) and the interactive Connections Table (bottom).

Control

Key / Input

Action

Quit

q

Immediately exits the application.

Toggle Theme

d

Switches between the default dark theme and the light theme.

Filter Connection

[Type in filter box]

Enter any term (e.g., 192.168.1, chrome.exe, LISTEN, 443) to instantly filter the active connections list.

Focus Navigation

Tab

Cycles focus between the Filter Input field and the Data Table.

Table Scroll

Arrow Keys / Mouse

Use arrow keys or mouse scroll to navigate the active connections table.

🏗️ Project Structure

The project relies on a single Python file, net_watch.py, which leverages Textual for the TUI and psutil for platform-independent system data access.

File

Purpose

net_watch.py

Contains all application logic, widget definitions, worker threads, and CSS layout.

This documentation file.

requirements.txt

Lists core dependencies (textual, psutil).
