# Oscar's Project TRACKER — USER DOCUMENTATION

This guide explains how to use all features in the initial version, including creating hobbies, add / managing projects, and adding progress notes.
This documentation covers the following implemented functional requirements:

FR 1.1: Create a new hobby category

FR 1.2: Create, edit, and delete projects within a hobby

FR 2.1: Add progress notes to projects

FR 2.2: Display most recent progress update  

FR 3.1: Attach external resources to projects  

FR 4.1: Provide a dashboard listing all active projects  

FR 5.1: Set reminders for hobbies and projects  

---

*GETTING STARTED*

When you run the application, you will see the main menu:

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option:<br>
 
Type the number of the option you want to use.

---

## FR 1.1 — CREATE A NEW HOBBY CATEGORY

This feature allows you to add a new hobby such as painting, guitar, woodworking, etc.

## How to Add a Hobby:
### 1.	Choose “1. Add Hobby” from the main menu by typing “1” and hitting ENTER, as shown below.

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 1
 
### 2.	Type the name of your hobby and hit ENTER.

Example:

Enter hobby name: Learn to program
 
### 3.	The hobby will be added to your list and will display:
Hobby added!

---

## FR 1.2 — CREATE, EDIT, AND DELETE PROJECTS WITHIN A HOBBY

Projects represent specific tasks or activities inside a hobby.
Examples:

Painting → “Paint figurine”

Guitar → “Practice chords”

Woodworking → “Build small shelf”

## How to Add / Manage Projects:
### 1.	Choose “2. Manage Projects” from the main menu by typing “2” and pressing ENTER as shown below.

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 2
 
A new project menu will then be displayed.

Select a hobby:<br>
1 Learn to Program<br>
Enter number:
 
### 2.	Select the hobby you want to manage.  
Example: 
Select “1. Learn to Program” by typing “1” and pressing ENTER, as shown below.

Select a hobby:<br>
1 Learn to Program<br>
Enter number: 1

A new Manage Project menu will be displayed as shown below.

Managing projects for: Learn to Program<br>
1 Add Project<br>
2 Edit Project<br>
3 Delete Project<br>
Choose an option:<br>
 
### 3.	Choose one of the following menu options:

Managing projects for: Learn to Program<br>
1 Add Project<br>
2 Edit Project<br>
3 Delete Project<br>
Choose an option:<br>

### Adding a Project:
### 1.	Choose “1. Add Project” by typing “1” and pressing ENTER.

Managing projects for: Learn to Program<br>
1 Add Project<br>
2 Edit Project<br>
3 Delete Project<br>
Choose an option: 1

### 2.	Enter the project name and press ENTER.
Enter project name: Learn C sharp

### 3.	The project will be added under the selected hobby and will display:
Project added!

### Editing a Project:
### 1. Choose “2. Edit Project” by typing “2” and pressing ENTER and a menu of projects will be displayed as shown:

Managing projects for: Learn to Program<br>
1 Add Project<br>
2 Edit Project<br>
3 Delete Project<br>
Choose an option: 2
 
### 2. Select the project you want to rename by entering only the number and pressing ENTER.

Select a project:<br>
1 Learn C sharp<br>
Enter number: 1

### 3. Enter the new name and press ENTER.  

Enter new project name: Learn C#

### 4. The new name will be stored and will display:
Project updated!

### Deleting a Project:
### 1.	Choose “3. Delete Project” by typing “3” and pressing ENTER and a menu of projects will be displayed as shown:

Managing projects for: Learn to Program<br>
1 Add Project<br>
2 Edit Project<br>
3 Delete Project<br>
Choose an option: 3
 
### 2.	Select the project you want to delete by typing the menu number and pressing ENTER.
Select a project:<br>
1 Learn C#<br>
Enter number: 1

### 3.	The project will be deleted and will display:
Project deleted!

---

## FR 2.1 — ADD PROGRESS NOTES TO PROJECTS

Progress notes let you record updates, thoughts, or steps completed for a project.

### How to Add Progress Notes:
### 1.	Choose “3. Add Progress Notes” from the main menu by typing “3” and pressing ENTER as shown below.

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 3
 
A Hobby menu will then be displayed.

### 2.	Select the hobby containing the project to add progress notes by typing the menu number only and pressing ENTER as shown below.

Select a hobby:<br>
1 Learn to Program<br>
Enter number: 1
 
A Project menu will then be displayed.

### 3.	Select the project by typing the menu number only and pressing ENTER as shown below.

Select a project:<br>
1 Learn C#<br>
Enter number: 1
 
### 4.	Enter your progress note and press ENTER and the progress note will be added and will display: 
Progress note added!

You can add as many notes as you want.

---

## FR 2.2 — View Most Recent Progress Update

The system automatically tracks the most recent progress note for every project.

### 1.	Choose “6. View Dashboard” from the main menu by typing “6” and pressing ENTER.

How It Works:

Every time you add a progress note, the project’s **Last Updated** timestamp is refreshed.

When viewing the Dashboard, the system displays the timestamp next to the progress note and will display.

=== PROJECT DASHBOARD ===<br>
[Learn to Program] Learn C# (Updated: 03/29/2026 15:09:57)

This helps you quickly remember where you left off without scrolling through everything shown in the View display (menu option 4). 

---

## VIEWING ALL HOBBIES, PROJECTS, AND NOTES

To see everything, added:
### 1.	Choose “4. View All Hobbies & Projects” from the main menu by typing “4” and pressing ENTER.

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 4

For example:

The system will display:

Hobby: Learn to Program<br>
  Project: Learn C#<br>
    Most Recent: Watched a 30 minute beginners tutorial<br>
    Resources:<br>
     - Tutorial: https://www.youtube.com/watch?v=gfkTfcpWqAY<br>
    Reminder: Reminder due 03/27/2026: Don't forget to watch a tutorial<br>

---

## FR 3.1 — Add External Resources to a Project

You can attach helpful links, files, or references to any project.  
Examples include:

- YouTube tutorials  
- PDF guides  
- Websites  
- File paths  

### How to Add a Resource:

### 1 Choose **“5. Add Resource to Project”** from the main menu by entering "5" as shown

=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 5

### 2 Select the hobby.

Select a hobby:<br>
1 Learn to Program<br>
Enter number: 1

### 3 Select the project.

Select a project:<br>
1 Learn C#<br>
Enter number: 1

### 4 Enter a **resource label** (a short name like “Beginner C# Tutorial”).

Enter resource label: Beginner C# tutorial

### 5 Enter the **URL or file path**.

Enter URL or file path: https://www.youtube.com/watch?v=gfkTfcpWqAY

The resource will be saved under the project and displayed when viewing all hobbies and projects.

---

## FR 4.1: Provide a dashboard listing all active projects

To see all projects:
### 1.	Choose “6. View Dashboard” from the main menu by typing “6” and pressing ENTER.
=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 6

For example:

The system will display:

=== PROJECT DASHBOARD ===<br>
[Lear to Program] Learn C# (Updated: 03/29/2026 15:31:07)
---

FR 5.1: Set reminders for hobbies and projects
=== Hobby Tracker ===<br>
1 Add Hobby<br>
2 Manage Projects<br>
3 Add Progress Notes<br>
4 View All Hobbies & Projects<br>
5 Add Resource to Project<br>
6 View Dashboard<br>
7 Set Reminder<br>
8 Exit<br>
Choose an option: 7

A Hobby menu will then be displayed.

### 2.	Select the hobby containing the project to add reminder by typing the menu number only and pressing ENTER as shown below.

Select a hobby:<br>
1 Learn to Program<br>
Enter number: 1
 
A Project menu will then be displayed.

### 3.	Select the project by typing the menu number only and pressing ENTER as shown below.

Select a project:<br>
1 Learn C#<br>
Enter number: 1
 
### 4.	Enter your reminder and press ENTER
for example:

Enter reminder message: Watch Tutorial

### 5.	Enter your reminder due date and press ENTER
for example:
Enter due date (YYYY-MM-DD): 2026-12-01

The progress note will be added and will display: 
Reminder set!

You can add as many reminders as you want.


**Version Information**

* Application: Oscar’s Hobby Tracker  

* Version: v2.0.0  

* Release Type: Second functional iteration  

**SUMMARY OF VERSION 2 FEATURES (New in v2.0.0)**

In Version 2, you can now also:

* Display most recent progress update  

* Attach external resources to projects  

* View a dashboard listing all active projects  

* Set reminders for hobbies and projects  

All information is stored  

**SUMMARY OF VERSION 1 FEATURES (V1.0.0)**

In Version 1, you can:

* Create hobby categories

* Create, edit, and delete projects inside each hobby

* Add progress notes to any project

* View all hobbies, projects, and notes in one place

These features make the application functional and meaningful even after just iteration 1.
 