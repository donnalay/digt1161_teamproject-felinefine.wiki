# eClass Experience Redesign Design Proposal

| Course       | DIGT1161: Communication & Teamwork in Software Development                                                                 |
| ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| Team         | Feline Fine                                                                                                                |
| Project Repo | [https://github.com/donnalay/digt1161_teamproject-felinefine](https://github.com/donnalay/digt1161_teamproject-felinefine) |
| Term         | Fall 2026                                                                                                                  |

| Version | Date        | Author        | Summary of Changes                                                   |
| ------- | ----------- | ------------- | -------------------------------------------------------------------- |
| 1.0     | 23 Nov 2026 | Yeonju Jung   | Completed section 1, 2, 6, 7, 8, 9, 10                               |
| 1.1     | 23 Nov 2026 | Donna Lay     | Completed section 3.2, 3.3, 4.1, 4.2                                 |
| 1.2     | 28 Nov 2026 | Mateo Gaviria | Completed section 3.4, 5.1, 5.2.                                     |
| 1.3     | 29 Nov 2026 | Donna Lay     | Completed section 3.1, Updated section 4, Updated general formatting |

## 1. Product Definition

### 1.1 Problem Statement

York University professors struggle to set up, organize, and release course content in eClass because common tasks require navigating several menus and remembering confusing workflows. Content availability problems can interrupt class, delay students’ access to learning materials, and create additional coordination work. Students also struggle to find resources because course layouts vary and important links can be overlooked.

How might we simplify course content management for professors while giving students a consistent, predictable way to find materials, check deadlines, and understand their progress?

### 1.2 Users & Context

- **Primary users:** York University professors who create, organize, update, and release course materials.

- **Secondary users:** York University students who access materials, activities, deadlines, and grades.

- **Top three user needs:**
  1.  Add and organize related course content through a clear workflow with fewer navigation steps.

  2.  Control content availability and confirm what students can access before class.

  3.  Find learning materials and upcoming deadlines in consistent, prominent locations.

- **Devices:** Professors configure courses through a laptop browser. Students access courses through laptop and mobile browsers.

- **Connectivity:** The proposed experience should be usable over university Wi-Fi. Prototype testing requires access to Figma and a suitable internet connection.

- **Accessibility:** Designs should support keyboard navigation, readable contrast, descriptive labels, visible focus, and cues that do not rely on colour alone. Accessibility behaviours that cannot be demonstrated in Figma will be documented for implementation.

### 1.3 Value Proposition

- This redesign helps York University professors prepare course materials with less effort and gives students a more predictable learning experience.

- An obvious “Add module” action, a consistent content creation flow, and clear availability controls reduce the effort required to organize and release materials.

- Related lectures, documents, links, quizzes, and assignments appear together within topic-based modules, while prominent deadlines and clear navigation help students find what they need.

- The project delivers a high-fidelity, interactive Figma prototype with professor and student views so these improvements can be evaluated before investing in a working application.

### 1.4 Goals & Non-Goals

**Goals: MVP scope**

- Demonstrate an end-to-end professor workflow: create a module, add content, set availability, and preview the student experience.

- Group related materials and activities within a consistent module layout.

- Provide platform-level navigation between the dashboard and courses.

- Clearly distinguish navigation links from action buttons and make lecture resources prominent.

- Show upcoming activities in due-date order, including course names and links to their details.

- Demonstrate a student grade overview using fictional graded assessments.

- Test the prototype with three participants and use findings to refine the design.

**Non-goals outside the MVP**

- Building or deploying a production LMS or a fully functional web application.

- Implementing authentication, a database, real file storage, real submissions, or live grade calculations.

- Integrating with York University systems or third-party learning platforms such as PrairieLearn.

- Implementing competency-based rubrics and progress tracking, cross-course search, or synchronization across course sections. These remain future areas.

- Sending real email, notifications, or deadline reminders.

- Replacing professors’ ownership of their teaching content or instructional approach.

## 2. Requirements

### 2.1 User Stories: MoSCoW

- **M:** Must have for the MVP.

- **S:** Should have if capacity permits.

- **C:** Could have.

- **W:** Will not have in this MVP.

| **ID**                                                                                                                                                                      | **As a…**            | **I want…**                                                                        | **So that…**                                                           | **Priority** |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------ |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | Professor            | To create a named module from an obvious “Add module” action                       | I can set up my course structure without searching through menus       | M            |
| [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | Professor            | To add documents, videos, links, quizzes, and assignments directly within a module | Related learning materials stay together                               | M            |
| [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | Professor            | To set content availability and preview the course as a student                    | I can identify access problems before class                            | M            |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | Student              | To find related materials and activities together in a consistent module layout    | I can find resources without guessing where each professor placed them | M            |
| [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | Student or professor | To move clearly between the dashboard and my courses                               | I can switch courses without losing my way                             | M            |
| [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                       | Student              | To see upcoming activities and deadlines in date order                             | I can plan my work and avoid missing submissions                       | M            |
| [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)                          | Student              | To see my current grade and each released assessment’s contribution                | I can understand my academic progress                                  | S            |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | Professor            | To reorganize content within a module                                              | I can adjust the learning sequence as the course develops              | S            |

### 2.2 Acceptance Criteria — Given/When/Then

These criteria describe the intended experience. In the Figma prototype, predefined screens and sample data demonstrate outcomes; they do not establish that backend operations work.

| **ID**  | **Story**                                                                                                                                                                   | **Acceptance criterion**                                                                                                                                                                        |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-01.1 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | Given I am on a professor course page, when I select “Add module” in the sidebar, then a clearly labelled module-name field and create/cancel actions appear.                                   |
| AC-01.2 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | Given I have entered a valid module name, when I select “Create module,” then the new module appears in the sidebar and course page, and its page offers “Add content.”                         |
| AC-01.3 | [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | Given the module name is blank, when I attempt to create it, then I see “Enter a module name” and remain in the creation flow.                                                                  |
| AC-02.1 | [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | Given I am on a module page, when I select “Add content,” then I can choose a document, video, link, quiz, or assignment.                                                                       |
| AC-02.2 | [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | Given I have selected a content type and supplied its required details, when I save, then the item appears within that module using the shared content layout.                                  |
| AC-02.3 | [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | Given required details are missing or invalid, when I attempt to save, then the relevant fields show specific guidance and retain the information already entered.                              |
| AC-03.1 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | Given I am configuring content, when I choose its availability, then I can distinguish available, hidden, and scheduled content through text labels and supporting visual cues.                 |
| AC-03.2 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | Given I select “Preview as student,” when the preview opens, then I see the student layout and can check which items are accessible; any shown unavailable item includes its reason.            |
| AC-03.3 | [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | Given I am in preview mode, when I select “Exit preview,” then I return to the professor view of the same course.                                                                               |
| AC-04.1 | [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | Given I open a course, when I select a module, then its related resources and activities appear together with clear type labels and prominent lecture links.                                    |
| AC-04.2 | [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | Given a resource is available, when I select its link, then its corresponding prototype resource screen or clearly identified sample destination opens.                                         |
| AC-05.1 | [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | Given I am on a dashboard or course screen, when I use the platform navigation, then I can reach the dashboard and choose another course.                                                       |
| AC-05.2 | [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | Given I switch courses, when the destination opens, then the course name and active navigation state clearly identify my location.                                                              |
| AC-06.1 | [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                       | Given I open my dashboard, when I view upcoming work, then activities are listed in due-date order with each activity’s course name and due date.                                               |
| AC-06.2 | [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                       | Given I select an upcoming activity, when its details open, then I can see the due date and access its related course item.                                                                     |
| AC-07.1 | [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)                          | Given I open a course’s Grades section, when released grades are present, then I see a sample current grade based on graded work released so far and each assessment’s contribution.            |
| AC-07.2 | [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)                          | Given the prototype demonstrates a newly released grade, when I open the corresponding updated grade screen, then the assessment and overall grade are consistent with the sample grading data. |
| AC-08.1 | [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | Given a module contains multiple items, when I use a reorder control, then I can change their sequence.                                                                                         |
| AC-08.2 | [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | Given I save a revised sequence, when I preview the module as a student, then the same sequence appears.                                                                                        |

### 2.3 Assumptions & Constraints

- **Deliverable and technical limits:** Figma is the primary design and prototyping tool. Interactions use linked frames, components, overlays, and sample states. No backend or production integration is planned.

- **Time and capacity:** Three team members work over 26 weeks, with reduced capacity around midterms and exams. Work is organized into two-week sprints.

- **Skills:** The project focuses on UX/UI design and interactive prototyping. The team must confirm its capacity before committing to optional interactions or additional screens.

- **Devices:** Professor workflows prioritize laptop screens. Student navigation and content access include laptop and mobile layouts.

- **Data and privacy:** All names, courses, materials, deadlines, and grades in the prototype are fictional. Publicly shared research insights are anonymized, and testing avoids sensitive academic or personal information.

## 3. Interface Design

### 3.1 Design Files

- [Wireframes](https://github.com/donnalay/digt1161_teamproject-felinefine/tree/main/docs/design/Wireframes)
- [Design System Components](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Design%20System%20Components.png)

### 3.2 Screen Inventory

| **User Story**                                                                                                                                                              | **Screen ID** | **Name**                                 | **Purpose**                                                                                                    | **Status** |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------- |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | S-01          | Add module: new module form              | Professor starts a new module from the sidebar and sees fields for its name and date                           | Done       |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | S-02          | Add module: name and date entered        | New module has its name and date filled in, ready to create                                                    | Done       |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | S-03          | Add module: blank name error             | Shows the "Enter a module name" error and keeps the professor in the creation flow                             | Done       |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                   | S-04          | Add module: module saved                 | New module appears in the sidebar and on the course page, ready for content                                    | Done       |
| [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | S-05          | Add content: choose type                 | Professor picks from a limited set of types: file, link, video, assignment or quiz                             | Done       |
| [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | S-06          | Add content: assignment details          | Set title, files, due date, submission type and availability, with a preview of how students will see it       | Done       |
| [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | S-07          | Add content: validation errors           | Flags a missing title and an invalid due date while keeping everything else entered                            | Done       |
| [US-02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                             | S-08          | Add content: added to module             | New item appears in the module in the shared layout, with a confirmation message                               | Done       |
| [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | S-09          | Edit course: preview as student          | Professor sees available, scheduled and hidden items, and can open a student preview                           | Done       |
| [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                      | S-10          | Student preview: locked and hidden items | Course as students see it; unavailable items show why, and Exit preview returns to editing                     | Done       |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | S-11          | Course content: all modules              | Students find every module's materials on one scrolling page, with clear type labels and a highlighted lecture | Done       |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | S-12          | Content item: lecture video              | Lecture opens directly from its module, with a way back and what's next in that module                         | Done       |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                    | S-13          | Content item: file (sample destination)  | A file opens to a clearly labelled sample document view                                                        | Done       |
| [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | S-14          | Course switcher: open                    | From any course screen, students can reach the dashboard or pick another course                                | Done       |
| [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) | S-15          | Course switched: MATH 1516               | The new course name and the active tab make the student's location clear                                       | Done       |
| [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                       | S-16          | Dashboard: upcoming deadlines            | Course cards plus upcoming work from all courses in due-date order, each with its course name                  | Done       |
| [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                       | S-17          | Dashboard: deadline details              | Expanded deadline with due date, course, status and "Open in course"                                           | Done       |
| [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)                          | S-18          | Grades: before new grade                 | Current grade from released work, with a notice that a new grade is available                                  | Done       |
| [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)                          | S-19          | Grades: new grade released               | Updated overall grade, with the new assessment's contribution highlighted                                      | Done       |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | S-20          | Reorder: dragging an item                | Professor drags a handle to change the order of items in a module                                              | Done       |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | S-21          | Reorder: new order saved                 | Confirms the new order, with a shortcut to preview it as a student                                             | Done       |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)                       | S-22          | Student preview: new order               | Students see the items in the same order the professor saved                                                   | Done       |

### 3.3 User Flows

Attach Figma flow(s) and list success criteria for each flow.

| **Flow**                                                                                                  | **Success Criteria**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Link**                                                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Add a module to a course (Professor: US-01).<br>Screens: S-01 → S-02 → S-04. Error path: S-02 → S-03.  | • The professor finds "Add module" in the course sidebar without opening any menus.<br>• Selecting it shows a clearly labelled module name field and a date field, with Create module and Cancel.<br>• After "Create module", the new module appears in the sidebar and on the course page, and offers "Add Content".<br>• If the name is blank, "Enter a module name" appears and the professor stays in the creation flow.<br>• A first-time user finishes in 3 clicks or fewer, with no help.                                      | [US-01 · Course setup](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)                                                             |
| 2. Add content to a module (Professor: US-02).<br>Screens: S-05 → S-06 → S-08. Error path: S-06 → S-07.   | • "Add Content" on the module page opens a fixed list of types: File, Link, Video, Assignment and Quiz.<br>• The details form covers title, instructions, attachments, due date, submission type and availability.<br>• Before saving, the form previews the item exactly as students will see it.<br>• Missing or invalid fields show specific guidance, and everything else entered is kept.<br>• After saving, the item appears in that module in the shared content layout, and a confirmation message appears.                   | [US-02 · Content management](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)                                                 |
| 3. Check availability and preview as a student (Professor: US-03).<br>Screens: S-06 → S-09 → S-10 → S-09. | • When setting availability, the professor can tell available, scheduled and hidden content apart by text labels and visual cues (icons, outline, shading).<br>• "Preview as student" is visible from edit mode on the module page.<br>• The preview shows the student layout, and a banner makes clear it's a preview.<br>• Any unavailable item says why, for example "release date not reached" or "visibility is set to hidden".<br>• "Exit preview" returns the professor to the professor view of the same course in one click. | [US-03 · Access & availability](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)                                       |
| 4. Find course materials (Student: US-04).<br>Screens: S-11 → S-12 or S-13.                               | • All modules and their items appear together, in order, on one Content page, with clear type labels.<br>• Each module's lecture is shown prominently at the top of the module.<br>• The module sidebar jumps straight to any module, and the page scrolls through every module.<br>• Selecting an available item opens its resource screen or a clearly labelled sample destination, with a way back to its module.<br>• A student finds a given lecture in 15 seconds or less, without checking other pages.                        | [US-04 · Student course navigation](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)                                 |
| 5. Move between the dashboard and courses (Student: US-05).<br>Screens: S-11 → S-14 → S-15 or S-16.       | • The course switcher in the top navigation is available on every dashboard and course screen.<br>• From the switcher, the student can go to the dashboard or choose another enrolled course.<br>• After switching, the course name in the switcher and the highlighted tab show where the student is.<br>• A student can switch to another course in 2 clicks.                                                                                                                                                                       | [US-05 · Platform navigation & course switching](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png) |
| 6. Check upcoming deadlines (Student: US-06).<br>Screens: S-16 → S-17 → S-11.                             | • The dashboard lists upcoming work from all enrolled courses in due-date order, each with its course name and due date.<br>• Selecting a deadline shows its due date, course, module, submission type and status.<br>• "Open in course" takes the student to that item in its course.<br>• A student can name their next deadline within 5 seconds of opening the dashboard.                                                                                                                                                         | [US-06 · Deadlines & planning](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)                                         |

### 3.4 Accessibility in Design

We’ve tried to consider accessibility throughout the design process rather than leaving it until the end. In Figma, we included visual states for buttons, tabs, and form fields to make it easier for users to recognize when something is selected, focused, or needs attention.

We also looked at the contrast between some of our main colours. For example, our primary text (#1D1B20), purple (#6750A4), and muted text (#79747E) all meet the WCAG AA minimum contrast ratio of 4.5:1 when displayed on white backgrounds. However, we still need to check how these colours work against other backgrounds throughout the interface.

| **Area**                        | **Design decision / requirement**                                                                                                                                                                                                                                                                        | **Check / limitation**                                                                                                                                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Colour contrast and status cues | We use labels and icons alongside colours so that states such as hidden, scheduled, and error are still clear without relying on colour alone. We also checked a few key colour combinations: #1D1B20 on white is about 17.07:1, #6750A4 on white is about 6.44:1, and #79747E on white is about 4.55:1. | These examples meet the WCAG AA 4.5:1 target for normal text. We still need to check other screens and states, especially overlays and smaller labels. Figma also notes that 12 px body text may be too small for long passages. |
| Keyboard navigation and focus   | Our intended tab order starts with the platform navigation, then the course navigation, the main content, and finally secondary actions. Interactive controls should have a visible focus state.                                                                                                         | Figma can show the focus styling, but not every real keyboard interaction. We need to document anything that cannot be demonstrated in the prototype.                                                                            |
| Forms and error messages        | Fields should have clear labels. If someone makes a mistake, the message should explain what to fix without clearing information they already entered. The prototype includes examples such as “Enter a module name.”                                                                                    | Check the error screens S-03 and S-07 against the acceptance criteria for US-01 and US-02.                                                                                                                                       |
| Dialogs and student preview     | Dialogs should make it obvious how to save or cancel. Student preview should be clearly labelled, and unavailable content should explain why it cannot be opened.                                                                                                                                        | For a working application, focus should move into an open dialog and return to the previous control when it closes. Escape and screen-reader behaviour will need further testing.                                                |
| Mobile access                   | We want students to be able to read content and navigate courses comfortably on both laptops and phones. That means readable text, clear menus, and controls that are easy to tap.                                                                                                                       | We have not made mobile-sized screens in the main Wireframes page, so this is still planned work rather than a feature we have tested.                                                                                           |

## 4. Information Architecture & Data

### 4.1 Sitemap / Navigation

- [Sitemap and navigation](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Sitemap%20Navigation%20Diagram.png)

### 4.2 Content / Data Model

| **Entity**         | **Key Fields**                                                                                                                                                                                   | **Notes**                                                                                                                                                                                                                             |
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
| Competency (later) | id, courseId, name, description; CompetencyScore: userId, competencyId, level                                                                                                                    | Roadmap only. Would appear under Grades                                                                                                                                                                                               |

## 5. UI Specifications

### 5.1 Layouts per Screen

Our current Figma wireframes cover all eight user stories across 22 screens. Each screen is 1440 px wide. Most are 1024 px tall, while three are longer to show more content: S-11 is 1179 px, S-14 is 1501 px, and S-15 is 1246 px. The screen frames use vertical auto layout, 16 px padding around the outside, and a 10 px gap between major sections.

| **Layout / screens**                                   | **Verified structure and sizing**                                                                                                                                                                                           | **Interaction / status**                                                                                                                                   |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Professor screens (S-01–S-10, S-20–S-21)               | These desktop screens are 1440 px wide, with 16 px outer padding and a 10 px gap between main sections. The top navigation and edit bar are each 56 px high. The course sidebar is 342 px wide with 16 px internal padding. | The screens cover creating modules, adding content, checking student preview, and showing success or error messages. The assignment dialog is 640 px wide. |
| Student content and course switching (S-11–S-15, S-22) | The student screens are also 1440 px wide. Some are taller to fit their content: S-11 is 1179 px, S-14 is 1501 px, and S-15 is 1246 px. The remaining screens in this group are 1024 px tall.                               | The screens include links back to the course and show the course switcher in the top navigation. The selected course or module uses a #E8DEF8 highlight.   |
| Dashboard and grades (S-16–S-19)                       | These screens use 1440 × 1024 px frames and share the same navigation and card styles. They show upcoming activities from different courses and examples of grades that have been released.                                 | Deadlines are shown with their course names and dates. Grades use fictional information and are displayed as sample states, not calculated live.           |
| Mobile layouts (not yet designed)                      | We did not find mobile-sized screens in the main Wireframes page. Earlier draft values for a 390 px canvas and 768/1024 px breakpoints were assumptions, so we have left them out.                                          | Mobile layouts are still part of the proposed experience. We need to design and test them before describing them as complete.                              |

The desktop layout uses a 56 px top navigation bar. When a professor is editing, a second 56 px action bar appears. The course sidebar is 342 px wide, with 16 px internal spacing and 12 px rounded corners. Student preview also has a 64 px banner so it is clear that the professor is viewing the course as a student. We have not designed mobile-sized screens on the main Wireframes page yet, so mobile support remains part of the future work rather than something we can claim is complete.

The assignment form opens in a 640 px-wide dialog with 24 px padding, 20 px spacing between sections, and 16 px rounded corners. A black overlay at 32% opacity sits behind it. The text input examples show a 1 px border and 4 px rounded corners by default, with a 2 px border in the focused and error states. We use spacing values such as 8, 16, 24, and 32 px in several components, but the Figma file does not establish one spacing rule for every screen.

### 5.2 Style Guide

For our design, we decided to follow the colours and components already established in our Figma file. We mainly used a purple colour palette based on Material 3, which gives the interface a consistent look across the different screens. We also experimented with other colour combinations in Figma, but for now, we're focusing on the styles used in our main wireframes.

#### Colours

We wanted to keep the interface simple and easy to navigate, so we used purple for the main actions and selected elements, while keeping most backgrounds neutral. This helps important buttons and information stand out without making the screens feel too crowded.

The following colours are currently used in our design:

| **Colour / Element**   | **HEX**                | **Where we use it**                                                             |
| ---------------------- | ---------------------- | ------------------------------------------------------------------------------- |
| Primary                | #6750A4                | Main buttons, progress indicators, selected radio buttons, and focus indicators |
| On primary             | #FFFFFF                | Text and icons on purple buttons                                                |
| Secondary container    | #E8DEF8                | Selected tabs, sidebar items, and file badges                                   |
| Primary container      | #EADDFF                | Avatars and selected elements                                                   |
| Surface                | #FFFFFF                | Cards, panels, menus, and pop-up windows                                        |
| Page background        | #EFEFEF                | Background behind the main content                                              |
| Surface container      | #F3EDF7                | Highlighted rows, hints, and date badges                                        |
| Surface container low  | #F7F2FA                | Table headings, totals, and preview sections                                    |
| Primary text           | #1D1B20                | Headings and main text                                                          |
| Secondary text         | #464646                | Descriptions and additional information                                         |
| Tertiary text          | #625B71                | Captions, labels, and smaller headings                                          |
| Muted text             | #79747E                | Placeholders, unreleased grades, and some input borders                         |
| Outline                | #CAC4D0                | Borders around cards, menus, and tabs                                           |
| Divider                | #D9D9D9                | Lines separating content                                                        |
| Error                  | #B3261E                | Error messages and invalid fields                                               |
| Error container        | #F9DEDC                | Background of error messages                                                    |
| On error container     | #410E0B                | Text inside error messages                                                      |
| Inverse surface        | #322F35                | Snackbar backgrounds                                                            |
| Inverse on-surface     | #F5EFF7                | Snackbar text                                                                   |
| Inverse primary        | #D0BCFF                | Snackbar action text                                                            |
| Student preview banner | #FFD8E4                | Banner shown when a professor previews the student view                         |
| Scrim                  | #000000 at 32% opacity | Dark overlay behind pop-up windows                                              |

We also assigned different colours to the types of course content. Files use a light purple background (#E8DEF8) with darker purple text (#4F378B), links use light blue (#DBEAFE) with dark blue text (#1E40AF), and videos use light teal (#CCFBF1) with dark teal text (#115E59) and a #5EEAD4 border. Assignments use light yellow (#FEF3C7) with brown text (#92400E), while quizzes use light pink (#FCE7F3) with dark pink text (#9D174D).

We followed a similar idea for content availability. Scheduled items have a pale yellow background (#FFFBEB) and a dashed amber border (#F59E0B), while hidden items use a light grey background (#F2F2F2) with darker grey text (#464646).

The idea is to help students recognize the type and status of an item more quickly. However, we don't want users to depend on colours alone, so we also include labels and icons to explain what each item represents.

#### Typography

We chose Roboto as the main font for the interface because it is simple, readable, and works well with the Material 3 components we're using. The only exception is the eClass logo, which uses Inter Light at 22 px.

We use different font sizes to make the information easier to scan. Main page titles are 28 px, section headings are 22 px, and larger figures, such as grades, are 24 px. Smaller headings use Roboto Medium at 16 px, while item titles use 14 px.

For regular text, we currently use Roboto Regular at 13 px, with 12 px for smaller descriptions and supporting information. Form labels use SemiBold at 11 px, and badges use SemiBold at 10 px.

These are the sizes we currently have in Figma. One thing we may need to revisit is the body text, since 12–13 px can be a little small when students need to read longer descriptions. Increasing it to 14 px could make those sections more comfortable to read.

#### Iconography

We mainly use Lucide icons throughout the interface. They have a simple outline style, rounded ends, and a 2 px stroke, which fits well with the rest of our design.

We adjust their size depending on where they're used. Smaller icons, around 14 px, appear in badges and supporting text. Buttons and content rows generally use 16 px icons, while menus and drag handles use 18–20 px. The icons in the top navigation are larger, at 24 px.

Some of the Material 3 components also use Material Symbols. We try to keep the icons consistent and include text labels whenever their meaning might not be immediately clear.

#### Components and States

We reused components across the different screens to make the interface feel consistent. For example, buttons, navigation elements, course cards, and input fields follow the same general styling.

We also included different states for interactive elements, such as when a user hovers over a button, selects something, or makes an error. This helps communicate what is happening and what the user can do next.

| **Component**                 | **How it works in our design**                                                                                                                                                                                                                                                                                    |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Filled buttons                | Our main action buttons are designed with a purple (#6750A4) background, white text, rounded ends, and 14 px Medium labels. The hover state uses an 8% white overlay, and the focus state shows a visible ring. The disabled example uses 12% container opacity and 38% label opacity.                            |
| Outlined buttons              | Outlined buttons use a #79747E border and purple (#6750A4) text. Their hover state has an 8% purple overlay, while the focus state shows a visible ring. The disabled example uses 12% outline opacity and 38% label opacity.                                                                                     |
| Course tabs                   | Course tabs are designed with a white background and a #CAC4D0 border. The selected state uses light purple (#E8DEF8), so the active section is easier to recognize. The hover and focus states are also shown in Figma.                                                                                          |
| Top navigation                | The navigation bar is 56 px high. It includes the eClass logo and course switcher on the left, course tabs in the middle, and notification, settings, and profile controls on the right. The course tabs are hidden on the main dashboard.                                                                        |
| Course sidebar                | The sidebar is 342 px wide, with a white background, 12 px rounded corners, and 16 px spacing. It includes a search field and links to different modules. In the professor edit view, an “Add module” option also appears. The selected module uses #E8DEF8.                                                      |
| Assignment form               | The assignment form is shown in a 640 px-wide pop-up with 24 px padding, 20 px spacing, and 16 px rounded corners. A black overlay at 32% opacity helps separate the form from the rest of the screen.                                                                                                            |
| Input fields                  | Text inputs are designed with a 1 px #79747E border and 4 px rounded corners by default. The focused state uses a 2 px purple (#6750A4) border, while the error state uses a 2 px red (#B3261E) border. Field labels use 11 px SemiBold text.                                                                     |
| Content availability          | Scheduled content uses #FFFBEB with a dashed #F59E0B border (6/4 dash pattern) and #92400E explanatory text. Hidden content uses #F2F2F2 with #464646 text and an eye-off icon. Available content is also clearly labelled.                                                                                       |
| Error messages                | The error design includes a summary at the top of the form with a light red background (#F9DEDC) and dark red text (#410E0B). Individual invalid fields show a 12 px red (#B3261E) message with an alert icon. The goal is to explain what needs fixing while keeping the information users have already entered. |
| Confirmation and empty states | We designed examples of confirmation messages, errors, and empty states to show how the interface should respond. These are Figma examples rather than live actions, since the project does not include a working backend.                                                                                        |

## 6. Interaction Design

### 6.1 States & Behaviours

| **State**              | **Expected behaviour**                                                                                                  | **Example microcopy**                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Loading                | Show a labelled loading state if an interaction demonstrates waiting; preserve context and prevent repeated submission. | “Adding content…”                                                                                        |
| Empty course           | Explain that no modules exist and present a clear professor action.                                                     | “No modules yet. Create a module to organize your course.” / “Add module”                                |
| Empty module           | Offer content creation to professors; give students a clear informational state.                                        | Professor: “Add your first learning material.” Student: “No materials are available in this module yet.” |
| No upcoming work       | Show an explicit empty state in the deadline area.                                                                      | “No upcoming deadlines to show.”                                                                         |
| No released grades     | Avoid presenting a missing grade as zero.                                                                               | “No grades have been released yet.”                                                                      |
| Success                | Show the created item in context and provide a brief confirmation.                                                      | “Module created.” / “Content added.”                                                                     |
| Validation error       | Place specific guidance beside the affected field, preserve valid entries, and provide a correction path.               | “Enter a module name.” / “Enter a valid link, such as https://example.com.”                              |
| Simulated save failure | Preserve entered information and provide retry and cancel actions.                                                      | “Your content could not be saved. Try again.”                                                            |
| Unavailable content    | Use a text status and an explanation wherever the item is shown as unavailable.                                         | “Available on October 5 at 9:00 a.m.” / Professor preview: “Hidden from students.”                       |

### 6.2 Navigation, Controls & Focus

- Keep dashboard and course-switching navigation visible on laptop layouts; provide a clearly labelled navigation menu on mobile layouts.

- Use buttons for actions such as “Add module,” “Create module,” “Add content,” and “Save changes.” Use visually distinct links for destinations such as a lecture, course, or Grades page.

- Show the current course and selected module clearly. Use consistent resource labels and placement across courses.

- Make lecture links prominent through descriptive titles, clear placement, and supporting icons or labels.

- Specify a logical keyboard order: platform navigation, course navigation, page content, then secondary actions. All intended controls must have visible focus indicators.

- For an implemented interface, Enter activates links; Enter or Space activates buttons. Dialogs receive focus when opened, keep focus inside while active, close with Escape, and return focus to the opening control.

- After validation fails, focus moves to an error summary or the first invalid field. After module creation, focus moves to the new module heading.

- Reordering must offer keyboard-operable “Move up” and “Move down” controls alongside any drag interaction.

- Figma demonstrations will be checked for the keyboard support they actually provide. Unsupported focus or semantic behaviours will be annotated as implementation requirements.

### 6.3 Microcopy Conventions

- Use specific action labels: “Create module,” “Add content,” “Save changes,” and “Cancel.”

- Use descriptive resource links such as “Week 3 lecture: Introduction to limits.”

- Explain availability with a tooltip or supporting text: “Scheduled content becomes available at the selected date and time.” Tooltips must not contain the only explanation needed to complete a task.

- Use plain language for errors and explain how to recover. Preserve entered information whenever possible.

## 7. System Overview — Lightweight

### 7.1 Prototype Architecture

- [Prototype Architecture Diagram](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Prototype%20Architecture%20Diagram.png)

The deliverable is a Figma prototype with separate professor and student flows built from a shared set of design components. Linked screens demonstrate content creation, availability, navigation, deadlines, and grade views. Fictional data supplies all examples. GitHub stores project documentation and tracks issues, milestones, and reviews.

### 7.2 External Services

| **Service**                                          | **Purpose**                                                         | **Integration boundary**                                             |
| ---------------------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Figma                                                | Design, interactive prototyping, and prototype sharing              | Hosts the prototype; no connection to live university data           |
| GitHub                                               | Documentation, issues, project board, milestones, and pull requests | Supports the team’s workflow; no runtime connection to the prototype |
| Third-party learning platforms, such as PrairieLearn | Illustrate external course resources                                | Represented through sample links or screens; no API integration      |

No application APIs, authentication service, database, or live university service is required for the MVP.

## 8. GitHub Workflow — Course Conventions

- **Repository URL:** [https://github.com/donnalay/digt1161_teamproject-felinefine](https://github.com/donnalay/digt1161_teamproject-felinefine)

- **Default branch:** main.

- **Branching strategy:** Create short-lived branches for documentation or design updates, such as docs/us-01-module-flow or design/us-05-course-navigation. Merge reviewed changes through pull requests.

- **Issues:** Link each task to its story ID and relevant acceptance criteria. Include the intended outcome, priority, assignee, Figma link where relevant, and completion checks.

- **Project board:** Track work through Backlog, Ready, In progress, In review, and Done.

- **Milestones:** Use two-week sprint milestones. Group work around the core professor flow, student navigation and deadlines, and usability testing/refinement. Schedule external feedback approximately monthly.

**Pull request checklist**

- Linked issue, story IDs, and relevant acceptance criteria are included.

- The description explains the user problem and resulting change.

- Relevant Figma frames, screenshots, or prototype links are included.

- Happy paths, relevant edge paths, and navigation destinations were checked.

- Accessibility behaviours were checked or implementation limitations were documented.

- Sample data is fictional and research evidence is anonymized.

- A teammate reviewed the change and required documentation was updated.

## 9. Testing Plan

### 9.1 Usability Checks — Three Participants

Recruit one professor and two students where feasible. Use fictional courses and grades, explain that the design is being tested, and avoid collecting sensitive information.

**Opening script:** “Please use this prototype as you normally would and describe what you are thinking. Some interactions are simulated. I will observe first and ask follow-up questions afterward.”

| **Participant** | **Short task script**                                                                                                                                         | **Stories**         | **Success criteria**                                                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P1 — Professor  | “Prepare a module called Week 3. Add a lecture resource and an assignment. Set the lecture’s release time, then check what a student can access.”             | US-01, US-02, US-03 | Creates the module, finds both content types, recognizes the saved result, identifies availability correctly, and enters/exits student preview without moderator direction. |
| P2 — Student    | “Find the Week 3 lecture in Course A. Then switch to Course B and find its next assignment deadline.”                                                         | US-04, US-05, US-06 | Finds the lecture, switches to the correct course, and reports the correct deadline without moderator direction.                                                            |
| P3 — Student    | “Using a dashboard with several courses, find your next due activity and open its details. Then check your current grade and explain which work it includes.” | US-05, US-06, US-07 | Identifies the earliest upcoming activity and its course, opens the related item, finds Grades, and recognizes that the sample current grade reflects released graded work. |

**Success criteria:** Each participant completes their assigned core tasks without moderator direction; both students locate the requested resources and deadlines correctly; and no unresolved issue blocks module creation, course switching, or access checking. Treat the three sessions as formative evidence and revise/retest any blocking issues.

### 9.2 Functional Prototype Checks

| **Check**                                           | **Path**   | **Expected result**                                                                                            | **Traceability**               |
| --------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Create a module                                     | Happy      | Named module appears in navigation and the course page; its page offers content creation.                      | US-01; AC-01.1–01.2            |
| Create with a blank name; cancel creation           | Edge       | Blank input shows guidance; cancellation creates no module and returns to the previous context.                | US-01; AC-01.3; Section 3      |
| Add each supported content type                     | Happy      | Document, video, link, quiz, and assignment flows reach the corresponding saved module state.                  | US-02; AC-02.1–02.2            |
| Submit incomplete details or an invalid link        | Edge       | Specific guidance appears and valid entered information is retained in the represented state.                  | US-02; AC-02.3                 |
| Check available, hidden, and scheduled content      | Happy/edge | Statuses are distinct; student preview reflects access and explains shown unavailable items.                   | US-03; AC-03.1–03.2            |
| Exit student preview                                | Happy      | Returns to the same course in professor view.                                                                  | US-03; AC-03.3                 |
| Open a lecture and another resource                 | Happy      | Clearly labelled links reach their intended sample destinations.                                               | US-04; AC-04.1–04.2            |
| Switch courses and return to dashboard              | Happy      | Correct destination opens and location remains clear.                                                          | US-05; AC-05.1–05.2            |
| Review several courses and deadlines                | Happy      | Activities appear in date order with course names; details link to the related item.                           | US-06; AC-06.1–06.2            |
| Open empty modules or a dashboard without deadlines | Edge       | Helpful empty states appear without suggesting a broken screen.                                                | US-04, US-06; Section 3        |
| Check released grades and a no-grades state         | Happy/edge | Sample contributions match the displayed current grade; no released grades is clearly distinguished from zero. | US-07; AC-07.1–07.2; Section 3 |
| Reorder content, if included                        | Happy/edge | Revised order appears in student preview; boundary controls prevent moving beyond the first/last position.     | US-08; AC-08.1–08.2            |
| Review all essential hotspots and controls          | Happy/edge | Links reach intended frames, controls are visually distinct, and keyboard/focus limitations are recorded.      | US-01–US-08; Section 3         |

## 10. Accessibility & Inclusion

- **Keyboard-only navigation:** Specify keyboard access for every intended control, logical focus order, visible focus, and no keyboard traps. Document where Figma cannot demonstrate the intended behaviour.

- **Focus management:** Define focus entry, containment, dismissal, and return for dialogs; move focus appropriately after errors and successful creation.

- **Contrast and non-colour cues:** Check text and control contrast. Pair availability, errors, and active states with text or icons so colour is never the only cue.

- **Labels and structure:** Use persistent field labels, clear page headings, descriptive link text, and consistent navigation. Annotate intended accessible names and heading structure for future implementation.

- **Alt text:** Provide meaningful descriptions for informative images and annotate decorative images accordingly. Include text labels for unfamiliar resource icons.

- **Error recovery:** Identify the affected field, explain how to correct it, preserve entered information, and provide a clear cancel or retry path.

- **Mobile access:** Adapt student screens to narrow viewports with readable text, clear navigation, and adequately sized controls.

- **Inclusive language:** Use plain, respectful language and fictional profiles without unnecessary assumptions about identity or background. Display dates and times unambiguously.
