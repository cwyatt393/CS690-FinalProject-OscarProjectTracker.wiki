**Development Document — Oscar’s Hobby Tracker**

This document describes the technical details of Oscar’s Hobby Tracker application, including the project structure, technologies used, how to build and run the application, and an overview of the implemented features for the initial implementation.

*1. Project Overview*

Oscar’s Hobby Tracker is a console based .NET application designed to help Oscar organize his hobbies, manage his projects within each hobby, and record progress notes. This initial version implements the core functionality required for the software to be functional and meaningful for the end user.

*2. Technologies Used*

* Framework: .NET SDK V10

* Language: C#

* Interface: Console Application

*3. Project Structure*

OscarProjectTracker:

> Program.cs

> Hobby.cs

> Project.cs 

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

All three files share the same namespace:

namespace OscarProjectTracker; 

*4. Functional Requirements Implemented*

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

*5. Data Handling*

* All data (hobbies, projects, progress notes) is stored in memory using lists.

* Data is not saved between sessions in this initial version.

*6. Error Handling*

Basic validation is included:

* Preventing invalid menu selections

* Preventing project actions when no hobbies exist

* Preventing progress notes when no projects exist

* Ensuring numeric input where required

*7. Testing*
* cd into solution folder 
> cd OscarProjectTracker

* run the test command
> dotnet test

*8. Running*
* cd into solution folder 
> cd OscarProjectTracker

* cd into project folder 
> cd OscarProjectTracker

* run program
> dotnet run

*9. Development*

> Repository is protected so you cannot commit directly to main branch
> * Create temporary branch
> * Do your changes
> * Test locally and verify tests pass
> * Commit / Push your branch
> * Create a pull request

*10. Making a Release*

Inside the solution directory
> * dotnet publish
> * copy / paste stops.txt file to the publish folder noted in the output of the command
> * zip -r OscarProjectTracker.zip * to create the zip file of the executables

Create a new release in GitHub with the appropriate version number and notes.
