**Deployment Document — Oscar’s Hobby Tracker**

This document explains how to download, run, and use the Hobby Tracker application on your computer. The steps below apply to the Version 1.0.0 release of the project.

**System Requirements**

To run the application, you need:

* OS: Windows

* Framework: .NET SDK V10

* Interface: Basic terminal or command line access

**How to Download the Application**

Follow these steps to download the released version of the software:

Step 1 — Go to the GitHub Repository

Navigate to [cwyatt393/CS690-FinalProject-OscarProjectTracker: CS690-FinalProject Hobby and Project Tracker Tool](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker)

Step 2 — Open the Releases Section

On the right side of the repository page, click Releases.

Step 3 — Download Version v1.0.0

Under the latest release:

1.	Find OscarsHobbyTracker.zip attached to the release

2.	Click Download

Step 4 — Extract the ZIP File

After downloading:

1.	Right click the ZIP file

2.	Select Extract All

3.	Choose a folder where you want the project to live

You should now see the project folder containing:

OscarProjectTracker.dll and other project files. 

3. How to Run the Application

Once the project is downloaded and extracted, follow these steps:

Step 1 — Navigate to the Project Folder where OscarProjectTracker.dll is stored 

Step 2 — Right click in the folder window and select “Open in Terminal”

If necessary, Use the cd command to move into the extracted folder.

Example:

cd Downloads/OscarProjectTracker 

Step 3 — Run the Application

Use the terminal to start the program by typing “dotnet OscarProjectTracker.dll” 

The application will launch and display the main menu:

=== Hobby Tracker === 

1. Add Hobby 

2. Add/Manage Projects 

3. Add Progress Notes 

4. View All Hobbies & Projects 

5. Exit 

You can now use the program normally.

**How to Use the Application**

Once running, you can:

* Add a hobby

* Create, edit, or delete projects

* Add progress notes

* View all hobbies, projects, and notes

For detailed instructions, see the User Documentation page.

**Troubleshooting**

“dotnet: command not found”

The correct version of .NET SDK V10.0 is not installed or not added to your PATH.

Download and install the correct version from:

https://dotnet.microsoft.com/en-us/download

“Could not find a part of the path”

Make sure you extracted the ZIP file before running the project.

The program closes immediately

Run it from a terminal instead of double clicking files.

**Version Information**

* Application: Oscar’s Hobby Tracker

* Version: v1.0.0

* Release Type: First functional iteration

* Functional Requirement Features Included:

* FR 1.1: Create a new hobby category

* FR 1.2: Create, edit, and delete projects within a hobby

* FR 2.1: Add progress notes to projects