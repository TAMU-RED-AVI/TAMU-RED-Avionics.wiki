# GitHub Desktop

GitHub Desktop simplifies the process of working with GitHub repositories on your local machine. This guide is intended for Windows users who are new to GitHub or GitHub Desktop and provides a walk-through for installation and basic usage.

---

## Table of Contents
1. [Installation](#installation)
2. [Setting Up GitHub Desktop](#setting-up-github-desktop)
3. [Cloning a Repository](#cloning-a-repository)
4. [Making Changes](#making-changes)
5. [Committing Changes](#committing-changes)
6. [Pushing Changes](#pushing-changes)
7. [Pulling Changes](#pulling-changes)

---

## Installation

1. **Download Installer**: Navigate to the [GitHub Desktop download page](https://desktop.github.com/) and download the installer for Windows.

2. **Run Installer**: Locate the downloaded `.exe` file, usually in your "Downloads" folder, and double-click to run it.

3. **Install**: Follow the on-screen instructions to install GitHub Desktop.

---

## Setting Up GitHub Desktop

1. **Open GitHub Desktop**: Once installation is complete, open the application.

2. **Sign In**: Click on the "Sign in to GitHub.com" button and enter your GitHub credentials.

3. **Configure Git**: After signing in, GitHub Desktop will ask for your name and email for commit messages. Make sure this information is correct and click "Continue."

4. **Finish Setup**: Review the settings and finish the setup.

---

## Cloning a Repository

1. **Open GitHub Desktop**: If it's not already open, start GitHub Desktop.

2. **File Menu**: Click on `File` in the menu and then select `Clone Repository`.

3. **Choose Repository**: You will see a list of available repositories. Choose the one you want to clone and then click on `Clone`.

4. **Select Folder**: Choose where you want to clone the repository on your local machine and click `OK`.

---

## Making Changes

1. **Open Local Repository**: Navigate to the cloned repository on your local machine using File Explorer.

2. **Edit Files**: Make changes to the files as needed using your preferred text editor or IDE.

---

## Committing Changes

1. **Review Changes**: Open GitHub Desktop and you'll see a list of changed files in the left pane.

2. **Stage Changes**: Click the checkbox next to each file you want to commit.

3. **Commit Message**: Write a concise and descriptive commit message detailing what changes were made.

4. **Commit**: Click the `Commit to main` button to commit the changes to the local `main` branch.

---

## Pushing Changes

1. **Push**: In GitHub Desktop, click the `Push origin` button to push the committed changes to the remote repository on GitHub.

---

## Pulling Changes

1. **Pull**: If there are changes in the remote repository that you don't have locally, click the `Pull origin` button in GitHub Desktop to update your local repository.

---

Congratulations, you've just installed GitHub Desktop, cloned a repository, made and committed changes, and learned how to push and pull changes.

# Arduino

Welcome to the Getting Started guide for Arduino! This page aims to provide you with all the basic information you need to get your Arduino up and running. Arduino is an open-source electronics platform based on easy-to-use hardware and software, and it's perfect for anyone new to electronics and programming.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installing Arduino IDE](#installing-arduino-ide)
3. [Connecting Your Arduino](#connecting-your-arduino)
4. [First Arduino Sketch](#first-arduino-sketch)
5. [Uploading the Code](#uploading-the-code)
6. [Understanding the Code](#understanding-the-code)
7. [Common Errors](#common-errors)
8. [Next Steps](#next-steps)
9. [Resources](#resources)

---

## Prerequisites

- An Arduino board (e.g., Arduino Uno, Arduino Mega)
- A USB cable (usually A to B for Arduino Uno)
- A computer with a compatible operating system (Windows/Mac/Linux)
- Basic understanding of programming concepts (optional but helpful)

---

## Installing Arduino IDE

1. **Download**: Visit the [Arduino website](https://www.arduino.cc/en/Main/Software) to download the Arduino IDE suited for your OS.
  
2. **Install**: Open the downloaded installer and follow the installation steps.

3. **Launch**: Open the Arduino IDE after installation is complete.

---

## Connecting Your Arduino

1. **Connect**: Plug in your Arduino board to your computer using the USB cable.

2. **Driver Installation**: For some boards, you might have to install drivers. Follow the on-screen instructions.

3. **Port Selection**: Go to `Tools > Port` and select the COM port that the Arduino is connected to.

---

## First Arduino Sketch

1. **Open**: In Arduino IDE, go to `File > Examples > 01.Basics > Blink`.

2. **Read**: Take a moment to read the comments in the code to understand what it does.

---

## Uploading the Code

1. **Verify**: Click on the "Check Mark" button at the top-left corner to compile your code.

2. **Upload**: Click on the "Right Arrow" button beside the verify button to upload your code to the Arduino board.

3. **Success**: You should see the onboard LED blinking if the upload was successful.

---

## Understanding the Code

- `setup()`: This function runs once when you power up or reset the Arduino.
  
- `loop()`: This function runs over and over again forever.

- `digitalWrite()`: This function sets the pin to HIGH or LOW (ON or OFF).

- `delay()`: Pauses the program for an amount of time, specified in milliseconds.

---

## Common Errors

1. **Port Not Selected**: Make sure you have selected the correct COM port.
  
2. **Incorrect Board**: Make sure the correct Arduino board is selected under `Tools > Board`.

3. **Upload Errors**: If you see any errors during upload, double-check your connections and drivers.

---

## Next Steps

- Experiment with different built-in examples.
- Try using different components like buttons, sensors, and motors.
- Create your own Arduino projects.

---

## Resources

- [Arduino Official Documentation](https://www.arduino.cc/en/Guide/HomePage)
- [Arduino Forum](https://forum.arduino.cc/)
- [Online Arduino Courses](https://www.coursera.org/courses?query=arduino)

---

Now you are ready to embark on your Arduino journey! Have fun experimenting and building!

---

# Visual Studio