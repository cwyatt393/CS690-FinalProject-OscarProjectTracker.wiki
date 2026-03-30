**Development Document — Oscar’s Hobby Tracker**

This document describes the technical details of Oscar’s Hobby Tracker application, including the project structure, technologies used, how to build and run the application, and an overview of the implemented features for the initial implementation.

**Clone the Repository in your local**
* Run the following command to clone into your local

> git clone https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker


**Testing**
* cd into solution folder 
> cd OscarProjectTracker

* run the test command
> dotnet test

**8. Running**
* cd into solution folder 
> cd OscarProjectTracker

* cd into project folder 
> cd OscarProjectTracker

* run program
> dotnet run

**Development**

> Repository is protected so you cannot commit directly to main branch
> * Create temporary branch
> * Do your changes
> * Test locally and verify tests pass
> * Commit / Push your branch
> * Create a pull request

**Making a Release**

Inside the solution directory
> * dotnet publish
> * copy / paste stops.txt file to the publish folder noted in the output of the command
> * zip -r OscarProjectTracker.zip * to create the zip file of the executables

Create a new release in GitHub with the appropriate version number and notes.

**Project Overview**

Oscar’s Hobby Tracker is a console based .NET application designed to help Oscar organize his hobbies, manage his projects within each hobby, and record progress notes. This initial version implements the core functionality required for the software to be functional and meaningful for the end user.

**Technologies Used**

* Framework: .NET SDK V10

* Language: C#

* Interface: Console Application

**Project Structure**

OscarProjectTracker:

> Program.cs

> Hobby.cs

> Project.cs 

> Resource.cs

> Dashboard.cs

> Reminder.cs

> DataStore.cs

> ReminderChecker.cs

Program.cs

Contains:

* The main menu loop

* All user input handling

* Implementations for all functional requirements

* Helper methods for selecting hobbies and projects

* The in memory list of hobbies

Hobby.cs

Contains the Hobby class:

* Stores the hobby name

* Holds a list of Project objects

* Represents a single hobby category

Project.cs

Contains the Project class:

* Stores the project name

* Holds a list of progress notes

* Represents a single project within a hobby

* Tracks the most recent update timestamp (FR‑2.2)

* Holds a list of Resource objects (FR‑3.1)

* Stores a single Reminder object (FR‑5.1)

Resource.cs (Added for FR‑3.1)

Contains the Resource class:

* Stores a resource label (i.e., “Tutorial”, “Reference Guide”)

* Stores a URL or file path associated with the resource

* Represents a single resource linked to a project

Dashboard.cs (Added for FR‑4.1)

Contains the Dashboard class:

* Provides a method to display the project dashboard

* Collects all projects from all hobbies

* Sorts projects by Last Updated in descending order

* Outputs a consolidated dashboard view to the console

* Represents the system’s summary view of all tracked work

Reminder.cs (Added for FR‑5.1)

Contains the Reminder class:

* Stores a due date for the reminder

* Stores a reminder message

* Provides a formatted string representation for display

* Represents a single reminder associated with a project

DataStore.cs (Added in V2.0.0)

Contains the DataStore class:

* Saves all hobby, project, resource, and reminder data to a local data.json file

* Loads previously saved data when the application starts

* Uses System.Text.Json for serialization and deserialization

* Ensures the application state persists across sessions

* Represents the system’s storage

ReminderChecker.cs (Added in V3.0.0)

Contains the ReminderChecker class:

* The automatic reminder‑checking logic

* A method that scans all hobbies and projects for due reminders

* Console notifications when a reminder date has passed

* Logic that runs each time the main menu is displayed

All files share the same namespace:

namespace OscarProjectTracker; 

**Functional Requirements Implemented**

FR 1.1: Create a New Hobby Category

Users can add new hobbies such as painting, guitar, woodworking, etc.

FR 1.2: Create, Edit, and Delete Projects Within a Hobby

Users can:

* Add new projects

* Rename existing projects

* Delete projects

FR 2.1: Add Progress Notes to Projects

Users can record progress notes for any project.

These features ensure the application is functional and meaningful even if development stops after iteration 1.

FR-2.2: Display most recent progress update when viewing a project

Users can view dashboard to see most recent progress notes

FR-3.1: users can attach or link external resources to a project

Users can now attach or link external resources for any project.

FR-3.2: users can organize resources using folders or tags

Users can group resources using tags (such as “Basics”, “Tools”, or “Cakes”) to keep resources organized.

FR-4.1: provide a dashboard listing all active projects across all hobbies

Users can view a dashboard showing all projects, their last updated time, and priority.

FR-4.2: allow sorting and filtering by hobby, last updated date, or priority

Users can sort the dashboard or filter it to show only the projects they want to focus on.

FR-5.1: user can set reminders for specific projects or hobbies

Users can set reminders of any project

FR-5.2: notify user when a reminder is due

The system automatically checks for due reminders and displays a notification when one is due.

**Data Handling**

* All data (hobbies, projects, progress notes, resources, reminders) is stored in memory during runtime.

* Data is now saved between sessions using the DataStore class.

* When the application starts, previously saved data is automatically loaded from data.json if it exists.

**Error Handling**

Basic validation is included:

* Preventing invalid menu selections

* Preventing project actions when no hobbies exist

* Preventing progress notes when no projects exist

* Ensuring numeric input where required

* Validating empty input for hobby names, project names, and resource labels

* Ensuring reminder dates are entered in a valid format

**Version Information**

* Application: Oscar’s Hobby Tracker  

* Version: v3.0.0  

* Release Type: Third functional iteration  

**Functional Requirement Features Included (New in v3.0.0):**

* FR 3.2: Organize resources using tags

* FR 4.2: Sort and filter the dashboard

* FR 5.2: Receive notifications when reminders are due

**Functional Requirement Features Included (New in v2.0.0):**

* FR 2.2: Display most recent progress update  

* FR 3.1: Attach external resources to projects  

* FR 4.1: Provide a dashboard listing all active projects  

* FR 5.1: Set reminders for hobbies and projects  

* Automatic JSON save/load persistence  

* Modular architecture (Resource, Reminder, Dashboard, DataStore classes)

**Functional Requirement Features Included (from v1.0.0):**

* FR 1.1: Create a new hobby category  

* FR 1.2: Create, edit, and delete projects within a hobby  

* FR 2.1: Add progress notes to projects  
