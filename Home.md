Welcome to the CS690-FinalProject-OscarProjectTracker wiki!

Scenario: A Day in the Life of Oscar

**Business Requirement**

We create a software that helps the user organize, track, and manage progress of all their hobbies and projects, enabling them to easily resume activities, store resources, and maintain engagement.

**Use Cases**
* UC1: Track Hobby Projects (High-Priority)
> Oscar wants to log each hobby and track progress on individual projects.
> * Functional Requirements
>>  * [FR-1.1: Allow users to create a new hobby category (i.e. painting, guitar, woodworking)](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/1) (High)
> > * [FR-1.2: Allow users to create, edit and delete projects within each hobby](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/2) (High)
> * Non-Functional Requirements
>>  * [NFR-1.1: The user shall be able to create a new project in under 3 steps to encourage use](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/11) (High)

* UC2: Record Progress (High-Priority)

> Oscar wants to quickly note his progress so he can remember and continue later.
> * Functional Requirements
>>  * [FR-2.1: Allow users to add progress notes to project(s)](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/3) (High)
> > * [FR-2.2: Display most recent progress update when viewing a project](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/4) (High)
> * Non-Functional Requirements
>>  * [NFR-2.1: Progress updates should save and appear quickly](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/12) (High)

* UC3: Organize External Resources (Medium-Priority)

> Oscar wants to store and organize bookmarks and resources. 
> * Functional Requirements
>>  * [FR-3.1: users can attach or link external resources to a project](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/5) (Medium)
> > * [FR-3.2: users can organize resources using folders or tags](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/6) (Medium)
> * Non-Functional Requirements
>>  * [NFR-3.1: Able to add new resource types without major changes, easily maintainable](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/13) (Medium)

* UC4: View projects in a single dashboard (Medium-Priority)

> Oscar wants a consolidated view of everything he is working on.
> * Functional Requirements
>>  * [FR-4.1: provide a dashboard listing all active projects across all hobbies](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/7) (Medium) 
> > * [FR-4.2: allow sorting and filtering by hobby, last updated date, or priority](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/8) (Medium)
> * Non-Functional Requirements
>>  * [NFR-4.1: The dashboard should be scalable and quickly load the dashboard even with many projects](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/14) (Medium)

* UC5: Set Reminders of goals for hobbies and projects (Low-Priority)

> Oscar wants reminders to revisit hobbies and complete projects
> * Functional Requirements
>>  * [FR-5.1: user can set reminders for specific projects or hobbies](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/9) (Low)
> > * [FR-5.2: notify user when a reminder is due](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/10) (Low)
> * Non-Functional Requirements
>>  * [NFR-5.1: Reminder notifications to have at least 95% delivery success, reliable notifications](https://github.com/cwyatt393/CS690-FinalProject-OscarProjectTracker/issues/15) (Low)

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

