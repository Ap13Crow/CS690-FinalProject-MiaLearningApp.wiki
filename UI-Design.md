## Overview: 
The Mia Learning App has a text-based Console UI. The UI is designed to be simple and user-friendly, presenting a menu-driven interface where Mia can navigate through her learning management tasks. This section describes the layout of the menus and the flow of interaction. All UI dialogues (prompts, messages, menu texts) are planned here to ensure they align with the use cases and domain. 

### Main Menu: 
When Mia launches the application, she is greeted with a main menu that lists the core options. 

`Welcome to Mia Learning Tracker!`
`Please choose an option:`
`1. View Courses and Progress`
`2. Add a New Course/Goal`
`3. Update Progress in a Course`
`4. Manage Notes and Resources`
`5. View Progress Summary`
`6. Exit`

(The exact wording and number of options can be adjusted, but the above covers the primary interactions. Below we detail each option’s UI flow.)

### View Courses and Progress: 
This option lists all the courses/goals Mia is currently tracking, along with a brief status for each (e.g., percentage complete or number of topics completed).

Display: The console might show:
`Courses:`
`- Programming 101 – 40% complete (4/10 topics mastered)`
`- Marketing 202 – 60% complete (3/5 topics mastered)`
`- Spanish Learning – 20% complete (2/10 topics mastered)`

After listing, Mia could be prompted to select a course for more details (or return to main menu). If she selects a course here, the UI could drill down into that course’s details (list of topics with status and notes, etc.), possibly presenting a sub-menu specific to that course (like “1. Update progress for this course, 2. Add note to this course, 3. Back to main menu”).

### Interaction: 
This view-only step is mainly to give Mia an overview. She can then decide to take action on a specific course (which might route to other menu options or sub-menus as described).
Add a New Course/Goal: When selected, the UI will guide Mia through adding a course.
Prompt: e.g., Enter the name of the new course or learning goal: (Mia types the name, e.g., “Photography Basics” or “French Vocabulary”).
Optional prompt: If categorization is needed: Is this an Online Course or Personal Learning Goal? (enter O or P) – or any other detail like a start date if relevant. (These extra details are optional and can be kept simple to avoid overwhelming the user.)
After input: The system confirms: New course "Photography Basics" has been added. and returns Mia to the main menu.
Error handling: If Mia just presses Enter without typing a name, the system should display Course name cannot be empty. Please try again. and re-prompt. If the name already exists, A course with that title already exists. Please choose a different name.
Update Progress in a Course: This allows Mia to mark topics as completed/mastered.
Course selection: First, the UI asks: Which course do you want to update? (enter the number or name). The list of her courses is shown with indices. Mia selects one.

### Display topics: 
The UI then shows the list of topics in that course with their current status. For example:
`Programming 101 – Topics:`
`1. Introduction – Completed`
`2. Functions – Completed`
`3. Loops – Not Started`
`4. OOP Basics – Not Started`
`... etc.`
Enter the number of the topic you have completed (or type 'done' when finished):
User updates: Mia can enter one or multiple topic numbers sequentially to mark them as completed. Each time she enters a number, the system will update that topic’s status to Completed and perhaps respond with a confirmation like Marked "Loops" as completed. Then it re-displays the list (or marks it in memory) and prompts again until she types 'done' to finish.
Mark all or range: Alternatively, the UI might allow a shorthand, like entering “3-4” to mark topics 3 and 4 at once, or an option to mark all as done. These are nice-to-have features and can be mentioned if intended.
Completion: After she’s done, the system might output an updated summary: "Programming 101 is now 60% complete (6/10 topics mastered)." If completing the last topic, perhaps: "Congratulations! You have completed all topics in Programming 101!"
Return: Mia is then returned to either the course menu or main menu with her updates saved.
Manage Notes and Resources: This covers adding or viewing notes. It could lead to a sub-menu with options like “A. Add a Note, B. View Notes for a Course, C. Back to Main Menu.” For simplicity, if it’s just adding notes:
Course selection: Select the course you want to add a note to: (Mia picks one of her courses).
Prompt for note: Enter a title or brief description for the note: (she types e.g., “Verb Conjugation Chart”). Then: Enter the content or URL of the note: (she either pastes a link or types some content summary).
Confirmation: Note added successfully to Spanish Learning.
View notes: If viewing notes is part of this, after adding, or via a separate option, the UI can list all notes under a course: e.g.,
Notes for Spanish Learning:
- Verb Conjugation Chart – (added on 2025-04-01)
- Vocabulary list week 1 – (added on 2025-03-28)
If the note content is short, the UI might display it directly upon selection, or just indicate that it’s stored (in a real console app, one might allow viewing details by selecting a note).
Managing notes might include deleting a note as well, but that’s an extra feature; we can stick to add/view for now, based on requirements.
View Progress Summary: This option is a shortcut to quickly see which topics need work for a selected course (essentially the use case 4 from the activity diagrams).
Prompt: Select a course to view its progress summary:
Display: The UI would show something like:
Marketing 202 – Progress Summary:
Completed Topics: 3 (Marketing Basics, Branding, Market Research)
Pending Topics: 2 (Social Media Strategies, SEO Basics)
Overall Completion: 60%
And perhaps: You might want to focus on: Social Media Strategies, SEO Basics (not mastered yet).
This gives Mia a clear textual report of her status. After viewing, she can press Enter to go back to main menu.
(If the app had date-based tasks like the quiz, and we included that in design, it might also show “Next quiz on DATE covering topics X, Y” but such detail wasn’t fully modeled in domain, so we stick to topics.)
Exit: Mia can choose this to quit the application. The UI will display a goodbye message like Thank you for using Mia Learning Tracker. Goodbye! and the program terminates.
UI Design Principles: The UI flows above are consistent and user-friendly. Each prompt uses clear language (avoiding technical jargon) and guides the user on what to do. We ensure that after each action, the user gets feedback (confirmation messages or updated info). Error messages are provided for invalid inputs, which improves usability. The menu-driven approach is easy to navigate and is a good choice for a console app. From a design standpoint, notice that the UI is kept separate from how things are stored or calculated – it just displays information and collects input. This follows the layered architecture principle (UI layer is independent of logic layer). Moreover, the design anticipates future growth: for instance, if we later add a “Remove Course” feature, we’d simply add a new menu option without restructuring the whole interface.