# Design

## 1. Product Definition
### 1.1 Problem Statement
York University professors struggle to set up, organize, and release course content in eClass because common tasks require navigating several menus and remembering confusing workflows. Content availability problems can interrupt class, delay students’ access to learning materials, and create additional coordination work. Students also struggle to find resources because course layouts vary and important links can be overlooked.

How might we simplify course content management for professors while giving students a consistent, predictable way to find materials, check deadlines, and understand their progress?

### 1.2 Users & Context
* Primary users: York University professors who create, organize, update, and release course materials.
* Secondary users: York University students who access materials, activities, deadlines, and grades.
* Top three user needs:
* Add and organize related course content through a clear workflow with fewer navigation steps.
* Control content availability and confirm what students can access before class.
* Find learning materials and upcoming deadlines in consistent, prominent locations.
* Devices: Professors configure courses through a laptop browser. Students access courses through laptop and mobile browsers.
* Connectivity: The proposed experience should be usable over university Wi-Fi. Prototype testing requires access to Figma and a suitable internet connection.
* Accessibility: Designs should support keyboard navigation, readable contrast, descriptive labels, visible focus, and cues that do not rely on colour alone. Accessibility behaviours that cannot be demonstrated in Figma will be documented for implementation.
### 1.3 Value Proposition
* This redesign helps York University professors prepare course materials with less effort and gives students a more predictable learning experience. 
* An obvious “Add module” action, a consistent content creation flow, and clear availability controls reduce the effort required to organize and release materials. 
* Related lectures, documents, links, quizzes, and assignments appear together within topic-based modules, while prominent deadlines and clear navigation help students find what they need. 
* The project delivers a high-fidelity, interactive Figma prototype with professor and student views so these improvements can be evaluated before investing in a working application.
### 1.4 Goals & Non-Goals
**Goals: MVP scope**
* Demonstrate an end-to-end professor workflow: create a module, add content, set availability, and preview the student experience.
* Group related materials and activities within a consistent module layout.
* Provide platform-level navigation between the dashboard and courses.
* Clearly distinguish navigation links from action buttons and make lecture resources prominent.
* Show upcoming activities in due-date order, including course names and links to their details.
* Demonstrate a student grade overview using fictional graded assessments.
* Test the prototype with three participants and use findings to refine the design.

**Non-goals outside the MVP**
* Building or deploying a production LMS or a fully functional web application.
* Implementing authentication, a database, real file storage, real submissions, or live grade calculations.
* Integrating with York University systems or third-party learning platforms such as PrairieLearn.
* Implementing competency-based rubrics and progress tracking, cross-course search, or synchronization across course sections. These remain future areas.
* Sending real email, notifications, or deadline reminders.
* Replacing professors’ ownership of their teaching content or instructional approach.




## User Stories & Acceptance
Overview of user stories in this project, labelled according to the MoSCoW framework:
- M: Must have for the MVP. 
- S: Should have if capacity permits. 
- C: Could have. 
- W: Will not have in this MVP.

| ID       | As a…                | I want…                                                                            | So that…                                                               | Priority |
| -------- | -------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------- |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)    | Professor            | To create a named module from an obvious “Add module” action                       | I can set up my course structure without searching through menus       | M        |
| [US–02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)    | Professor            | To add documents, videos, links, quizzes, and assignments directly within a module | Related learning materials stay together                               | M        |
| [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)    | Professor            | To set content availability and preview the course as a student                    | I can identify access problems before class                            | M        |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)    | Student              | To find related materials and activities together in a consistent module layout    | I can find resources without guessing where each professor placed them | M        |
| [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png)    | Student or professor | To move clearly between the dashboard and my courses                               | I can switch courses without losing my way                             | M        |
| [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)    | Student              | To see upcoming activities and deadlines in date order                             | I can plan my work and avoid missing submissions                       | M        |
| [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)    | Student              | To see my current grade and each released assessment’s contribution                | I can understand my academic progress                                  | S        |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)    | Professor            | To reorganize content within a module                                              | I can adjust the learning sequence as the course develops              | S        |

### Acceptance Criteria: Given/When/Then
These criteria describe the intended experience. In the Figma prototype, predefined screens and sample data demonstrate outcomes; they do not establish that backend operations work.

| ID      | Story | Acceptance criterion                                                                                                                                                                            |
| ------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-01.1 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png) | Given I am on a professor course page, when I select “Add module” in the sidebar, then a clearly labelled module-name field and create/cancel actions appear.                                   |
| AC-01.2 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png) | Given I have entered a valid module name, when I select “Create module,” then the new module appears in the sidebar and course page, and its page offers “Add content.”                         |
| AC-01.3 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png) | Given the module name is blank, when I attempt to create it, then I see “Enter a module name” and remain in the creation flow.                                                                  |
| AC-02.1 | [US–02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png) | Given I am on a module page, when I select “Add content,” then I can choose a document, video, link, quiz, or assignment.                                                                       |
| AC-02.2 | [US–02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png) | Given I have selected a content type and supplied its required details, when I save, then the item appears within that module using the shared content layout.                                  |
| AC-02.3 | [US–02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png) | Given required details are missing or invalid, when I attempt to save, then the relevant fields show specific guidance and retain the information already entered.                              |
| AC-03.1 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png) | Given I am configuring content, when I choose its availability, then I can distinguish available, hidden, and scheduled content through text labels and supporting visual cues.                 |
| AC-03.2 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png) | Given I select “Preview as student,” when the preview opens, then I see the student layout and can check which items are accessible; any shown unavailable item includes its reason.            |
| AC-03.3 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png) | Given I am in preview mode, when I select “Exit preview,” then I return to the professor view of the same course.                                                                               |
| AC-04.1 | [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png) | Given I open a course, when I select a module, then its related resources and activities appear together with clear type labels and prominent lecture links.                                    |
| AC-04.2 | [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png) | Given a resource is available, when I select its link, then its corresponding prototype resource screen or clearly identified sample destination opens.                                         |
| AC-05.1 | [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | Given I am on a dashboard or course screen, when I use the platform navigation, then I can reach the dashboard and choose another course.                                                       |
| AC-05.2 | [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | Given I switch courses, when the destination opens, then the course name and active navigation state clearly identify my location.                                                              |
| AC-06.1 | [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png) | Given I open my dashboard, when I view upcoming work, then activities are listed in due-date order with each activity’s course name and due date.                                               |
| AC-06.2 | [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png) | Given I select an upcoming activity, when its details open, then I can see the due date and access its related course item.                                                                     |
| AC-07.1 | [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png) | Given I open a course’s Grades section, when released grades are present, then I see a sample current grade based on graded work released so far and each assessment’s contribution.            |
| AC-07.2 | [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png) | Given the prototype demonstrates a newly released grade, when I open the corresponding updated grade screen, then the assessment and overall grade are consistent with the sample grading data. |
| AC-08.1 | [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)  | Given a module contains multiple items, when I use a reorder control, then I can change their sequence.                                                                                         |
| AC-08.2 | [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)  | Given I save a revised sequence, when I preview the module as a student, then the same sequence appears.                                                                                     |

## Architecture & Components
<img alt="image" src="https://github.com/user-attachments/assets/350d1771-9977-4130-8440-c50bb1be8160" />

## Data & Content
| Entity             | Key Fields                                                                                                                                                                                       | Notes                                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User               | id, name, email                                                                                                                                                                                  | Signs in through Passport York. A person can be a student in one course and a professor in another, so role lives on Enrollment                                                                                                       |
| Course             | id, code, title, term, moduleIds (ordered)                                                                                                                                                       | Every course uses the same layout. Code and title show in the course switcher and on course cards                                                                                                                                     |
| Enrollment         | userId, courseId, role (student, professor, TA)                                                                                                                                                  | Drives the dashboard course cards, the course switcher list, and what each person sees (Edit course mode for professors)                                                                                                              |
| Module             | id, courseId, title (required), date, description, order                                                                                                                                         | Was "Section". All modules render in order on one scrolling content page; the date shows as a badge beside the title. A blank title is blocked ("Enter a module name")                                                                |
| ContentItem        | id, moduleId, type (file, link, video, assignment, quiz), title, description, url or fileRef, fileSize, durationMinutes, order, availability (available, scheduled, hidden), releaseAt, postedAt | A limited set of types. Availability and releaseAt give the reason shown on locked items in student preview. Order changes by drag to reorder and saves with Save Changes. The first video in a module shows as "This week’s lecture" |
| Assignment         | contentItemId, instructions, dueAt, submissionType (file upload, text), groupWork, maxPoints, weight, category (lab, project)                                                                    | Extends ContentItem. dueAt must be after releaseAt (validation on the form). dueAt feeds Upcoming deadlines and the Calendar; weight feeds the grade                                                                                  |
| Quiz               | contentItemId, opensAt, dueAt, questionCount, maxPoints, weight, category (quiz)                                                                                                                 | Extends ContentItem. Same deadline and grade rules as Assignment                                                                                                                                                                      |
| Submission         | id, assessmentId, userId or teamId, submittedAt, status (not submitted, submitted, grading), files                                                                                               | Status shows on content items, deadline details and the grades table (e.g. "Submitted · grading in progress")                                                                                                                         |
| Grade              | id, userId, assessmentId, score, releasedAt, seenAt                                                                                                                                              | Current grade = sum of (score / maxPoints × weight) for released grades ÷ total released weight. "Graded so far" = total released weight. Latest grade = most recent releasedAt; "New" shows until seenAt                             |
| ItemProgress       | userId, contentItemId, completedAt                                                                                                                                                               | Drives "% complete" on dashboard course cards                                                                                                                                                                                         |
| Deadline (derived) | assessmentId, courseId, moduleId, title, dueAt                                                                                                                                                   | Not stored. Built from Assignment and Quiz due dates across enrolled courses. Feeds Upcoming deadlines, deadline details and "Next" on course cards                                                                                   |
| Notification       | Id, userId, type (new grade, new content, due soon), refId, createdAt, readAt                                                                                                                    | Drives the bell and the "New grade released" notice                                                                                                                                                                                   |
| Competency (later) | id, courseId, name, description; CompetencyScore: userId, competencyId, level                                                                                                                    | Roadmap only. Would appear under Grades                                                                                                                                                                                               

## Risks & Constraints
Since we are prototyping the eClass experience over about 26 weeks rather than building a working app, the constraints and risks below focus on our time, team capacity, access to users for testing, and how clearly the prototype shows the redesigned experience.

### Constraints

1. **Fixed timeline:** About 26 weeks (Sept 2026 – April 2027), with fixed course deliverable dates.
2. **Small, part-time team:** Three students balancing this project with other courses, exams, and work.
3. **Limited user access:** TA and user feedback is available about once a month, and professors have little time for testing sessions.
4. **Prototype only:** We are designing and testing the experience as a clickable prototype, not building a working app. Technical feasibility and performance cannot be fully tested.
5. **No budget:** Free or education-licensed tools only (e.g., Figma).
6. **No real personal data:** All research is anonymized and all prototype content uses sample data.

### Risks
Potential problems (risks), how likely they are, how big the impact would be, and what you’ll do to prevent/handle them
| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| 1 | **Scope creep:** We may try to design more screens and flows than we can finish well. | High | High | Focus on the core flows (course setup, adding content, preview as student, student deadlines). Freeze the list of flows after the Design Proposal. | Donna |
| 2 | **Slow feedback:** Feedback comes only once a month, so designs could go in the wrong direction. | High | Medium | Run quick tests with classmates between check-ins and hold a design critique at the end of each sprint. | Yeonju |
| 3 | **Few test participants:** Professors may not have time for usability testing. | Medium | High | Book sessions early, keep tests short (about 15 minutes), and use students and TAs as backup participants. | Yeonju |
| 4 | **Hard-to-prototype interactions:** Access rules and competency grading are complex to show in a prototype. | Medium | High | Use simple, fixed scenarios with sample data. Show the main path and one error state for each. | Mateo |
| 5 | **Reduced capacity:** Midterms, exams, and work commitments cut available time. | High | Medium | Plan lighter sprints around exams and keep a one-sprint buffer before deadlines. | Mateo |
| 6 | **Demo failure:** Broken links or missing screens could interrupt the final presentation. | Low | High | Test the full click-through before presenting, freeze the file, and keep a recorded walkthrough as a backup. | Donna |