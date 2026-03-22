Welcome to the CS690-FinalProject-OscarProjectTracker wiki!

**Scenario: A Day in the Life of Oscar**

Morning

Oscar sits at his workbench, surrounded by paints, brushes, and unfinished miniatures from his tabletop gaming collection. “Did I finish that dragon figurine last week?” he wonders, flipping through a notebook filled with sketches and half-completed ideas.

Late Morning

During a coffee break, Oscar chats with a friend who mentions their progress in learning the guitar. “I’ve been practicing 20 minutes a day,” they say. Oscar feels inspired to pick up his guitar again but can’t remember where he left off with his last song.

Lunch

At lunch, Oscar browses online for woodworking tutorials, another hobby he’s been meaning to revisit. He bookmarks a few pages but realizes he has dozens of other bookmarks from unrelated projects. “I should organize all these resources,” he mutters.

Afternoon

Back home, Oscar finds an old sketchbook filled with doodles he’d forgotten about. “I should keep better track of my projects,” he thinks, imagining a single place where he could log all his hobbies and progress.

Evening

Before bed, Oscar reflects on his creative pursuits: painting miniatures, playing the guitar, woodworking, and sketching. “I love having so many hobbies, but it’s hard to keep track of everything I’ve started and what I want to finish,” he sighs, resolving to get more organized.


**Business Requirement**

Create a software that shall allow the user to organize, track, and manage progress of all their hobbies and projects in one place, enabling them to easily resume activities, store resources, and maintain engagement.

**Use Cases**
* UC1: Track Hobby Projects (High-Priority)
> Oscar wants to log each hobby and track progress on individual projects.
> * Functional Requirements
>>  * [FR-1.1: Allow users to create a new hobby category (i.e. painting, guitar, woodworking)](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/1) (High)
> > * [FR-1.2: Allow users to create, edit and delete projects within each hobby](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/2) (High)
> * Non-Functional Requirements
>>  * [NFR-1.1: The system shall allow users to create a new project in under 3 menu selections, so the process remains simple and encourages continued use of the tracking tool.](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/11) (High)

* UC2: Record Progress (High-Priority)

> Oscar wants to quickly note his progress so he can remember and continue later.
> * Functional Requirements
>>  * [FR-2.1: Allow users to add progress notes to project(s)](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/3) (High)
> > * [FR-2.2: Display most recent progress update when viewing a project](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/4) (High)
> * Non-Functional Requirements
>>  * [NFR-2.1: The system shall save and display new progress updates within 2 seconds so the user can quickly resume work without losing interest.](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/12) (High)

* UC3: Organize External Resources (Medium-Priority)

> Oscar wants to store and organize bookmarks and resources. 
> * Functional Requirements
>>  * [FR-3.1: users can attach or link external resources to a project](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/5) (Medium)
> > * [FR-3.2: users can organize resources using folders or tags](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/6) (Medium)
> * Non-Functional Requirements
>>  * [NFR-3.1: The system shall allow developers to add a new resource type by modifying no more than one module, so the application remains easy to extend as the user's hobbies evolve and new resource formats become necessary.](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/13) (Medium)

* UC4: View projects in a single dashboard (Medium-Priority)

> Oscar wants a consolidated view of everything he is working on.
> * Functional Requirements
>>  * [FR-4.1: provide a dashboard listing all active projects across all hobbies](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/7) (Medium) 
> > * [FR-4.2: allow sorting and filtering by hobby, last updated date, or priority](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/8) (Medium)
> * Non-Functional Requirements
>>  * [NFR-4.1: The dashboard shall be scalable and load within 3 seconds when displaying up to 50 projects, so the user can reliably view the full workload, even as the number of hobbies and projects grow.](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/14) (Medium)

* UC5: Set Reminders of goals for hobbies and projects (Low-Priority)

> Oscar wants reminders to revisit hobbies and complete projects
> * Functional Requirements
>>  * [FR-5.1: user can set reminders for specific projects or hobbies](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/9) (Low)
> > * [FR-5.2: notify user when a reminder is due](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/10) (Low)
> * Non-Functional Requirements
>>  * [NFR-5.1: When a reminder is due, the system shall display a notification message the next time the application is active, so the user receives reminders to revisit his actions even though the application cannot provide reminders when the application is not running.](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/15) (Low)

**Constraints**
* The UI will be console-based.
* Use dotnet latest version (10 currently)

**Prioritization Rationale**
* Why UC1 and UC2 are High Priority
> * These directly address Oscar’s core pain points: forgetting where he left off, losing track of projects, and needing a single place to log progress.
> These make up the software's primary purpose.
* Why UC3 and UC4 are Medium Priority
> * They improve organization and visibility but are not required for the system to function as a basic tracker.
* Why UC5 is Low Priority
> * Reminders are helpful but not essential. Oscar’s main issue is tracking, not scheduling.
* Why FRs and NFRs follow the same priority
> * The functional requirements inherit the priority of their use case because they support that use case.
> * The non-functional requirements are prioritized based on how critical they are to usability and software success.

**Prototype**

<img width="773" height="687" alt="image" src="https://github.com/user-attachments/assets/23b6b257-d21b-441f-9bc2-30de4d7853d1" />

**Domain Model**
<img width="1187" height="785" alt="image" src="https://github.com/user-attachments/assets/b202ad68-2cea-40be-b4c5-77c4a07933d7" />

**Activity Diagrams**

* UC1: Track Hobby Projects
<img width="217" height="845" alt="image" src="https://github.com/user-attachments/assets/8d5ec531-df8d-4ca8-90e5-978d7a50cf75" />


* UC2: Record Progress
<img width="387" height="697" alt="image" src="https://github.com/user-attachments/assets/60f2d831-d602-4e3c-96b3-216d07403f35" />


* UC3: Organize External Resources
<img width="343" height="756" alt="image" src="https://github.com/user-attachments/assets/3069fda2-bcc6-412c-9fb1-1f5f33d6679f" />


* UC4: View projects in a single dashboard
<img width="575" height="756" alt="image" src="https://github.com/user-attachments/assets/e7167f44-b14f-41aa-bef9-6d4bbeb94480" />


* UC5: Set Reminders of goals for hobbies and projects
<img width="437" height="788" alt="image" src="https://github.com/user-attachments/assets/66649efe-a6a7-4317-a4a1-406ecf3616f8" />

**Architecture**

[<img width="516" height="891" alt="image" src="Architecture" />](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/wiki/Architecture)


