![StudyMate Logo](assets/StudyMate.png)

# Zirjan Mendaro & Sasha Meneses | 9-Rubidium
## 1. Website Title: StudyMate
## 2. Second Title: Your Personal Study Companion
## 3. Logo Description:

### StudyMate’s logo will feature a lightbulb shaped like a brain, symbolizing ideas and learning. Surrounding it will be books and clocks, representing knowledge and time management. The design shows StudyMate’s goal of helping students stay smart, organized, and productive.

## Logo Placement:
### The logo will be displayed on every page and will also appear as the favicon in the browser tab.

### 4. StudyMate is a personal study assistant website designed to help students stay productive and organized. It allows users to plan their schedules, manage tasks, and keep track of time, all in one place. 
### By combining a study planner, motivational quotes, and a real-time clock, StudyMate aims to help students build consistent study habits while maintaining balance and focus. It is a simple yet effective digital tool for improving time management and encouraging productivity in every student.

## 5. Website Outline
### - Home - Introduces the website’s purpose and main features, and displays a real time clock to help users track their study times also shows brief motivational message and easy navigation buttons to other pages.
### - Study Planner - Javascript powered todo list where users can add, edit, and delete study tasks.
### - Motivation - Displays random motivational quotes each time the page is loaded or refreshed.
### - Subjects - Contains summarized notes and key points for subjects and has mini quizzes
### - About - Introduces the creators of StudyMate and explains the project’s purpose.

## 6. JavaScript Integration:
### - Home - Digital Clock and Some Animations
### - Study Planner - Users can input tasks they need to accomplish
### - Motivation - Each page loaded randomly shows a motivational quote
### - Subjects - Expandable Notes by the use of a button and Mini Quiz Questions
### - About - Toggle button under names for other facts about us or StudyMate

## 7. Navigation Design
### All web pages will share a consistent top navigation bar with the links to:
### - Home
### - Study Planner
### - Motivaation
### - Subjects
### - About

## Navigation Features:
### The navigation bar will be fixed at the top for easy access.
### Users can switch between pages quickly without scrolling back up
### Hover effects to highlight active links

## 8. Footer Design
### - Copyright: © 2025 StudyMate | All Rights Reserved
### - Sources: Credits for all images, quotes, and references used throughout the website
### - Will have a design for the background
## 9. Wireframe
### https://www.canva.com/design/DAG3rU7xYkQ/16J2xB3DaShDjryoDM4VPw/edit

---

# Q3 Proposal Update

## 10. Final Title
### StudyMate: Your Personal Study Companion

## 11. Features (minimum 3)
### - Works on both phone and laptop (responsive design)
### - Real-time digital clock to track study time
### - Study Planner with add, edit, and delete tasks functionality
### - Random motivational quotes that change on page refresh
### - Subject notes with expandable sections and mini quizzes
### - User can create a personal profile with their name and study goals
### - Saves user information automatically using localStorage
### - Shows greeting and study goals on multiple pages
### - Tracks how many days the user has been using StudyMate
### - Dark mode toggle for comfortable studying at night

## 12. Details (Project Specific)
### - We will use HTML forms on a new "Sign Up" page to collect user information (name, grade level, favorite subjects, and study goals)
### - The form data will be saved to localStorage in the user's browser
### - We will show the data we collect on two new pages:
### 1. "My Profile" page - displays the user's name, grade, subjects, and goals
### 2. "My Goals" page - shows study goals with checkboxes to track completion

## 13. Diagram of Pages
### Wireframe link: https://www.canva.com/design/DAG3rU7xYkQ/16J2xB3DaShDjryoDM4VPw/edit

### Page 1: Sign Up Form
### - Navigation bar at top
### - Form with: Name input, Grade dropdown, Subject checkboxes, Study time radio buttons, Goals textarea, Hours number input, Date picker, Submit button
### - Footer at bottom

### Page 2: My Profile
### - Navigation bar at top
### - Welcome message with user's name
### - Profile card showing: name, grade, join date, study time preference
### - Favorite subjects with icons
### - Study goals display
### - Buttons: Edit Profile, View Goals, Start Studying
### - Footer at bottom

### Page 3: My Goals
### - Navigation bar at top
### - Greeting with user's name
### - Days counter
### - Study goals list with checkboxes
### - Study hours tracker
### - Subjects list
### - Motivational messages
### - Buttons: Update Goals, Back to Profile, Study Planner
### - Footer at bottom

## 14. Definition of Done
### The Q3 project will be considered complete when:
### - All 3 new pages are created (Sign Up Form, My Profile, My Goals)
### - HTML form with at least 8 different input types is working
### - Form data is successfully saved to localStorage
### - Saved data is displayed correctly on My Profile and My Goals pages
### - Wireframes for all 3 new pages are completed and fixed design for all web pages on Canva.
### - References page is finished with all sources cited
### - Dark mode and light mode toggle is fully functional on all pages
### - Motivation page is complete with random quote functionality
### - About page is complete with creator information and toggle features
### - Website works on both phone and laptop (responsive)
### - All navigation links work properly
### - Code is clean and well-commented
### - README.md proposal is complete and submitted
### - GitHub repository is updated with all changes

---

# FINAL MODIFICATION PROPOSAL

## 4th Quarter FINAL MODIFICATIONS

### Purpose
### The final modification for StudyMate is to implement a complete Full CRUD process for user-saved data in localStorage. While Create and Read are already present in earlier versions (saving and displaying profile/goals data), this quarter focuses on fully integrating Update and Delete so users can manage their information more effectively and keep their study data accurate over time.

### How it will be used
### - Users will still create their profile and goals from the Sign Up page (Create).
### - Saved data will continue to be shown on My Profile and My Goals pages (Read).
### - Users will be able to edit previously saved information through update buttons/forms on Profile and Goals pages (Update).
### - Users will be able to remove specific saved entries (example: a goal item) or clear/reset profile-goal data with confirmation prompts (Delete).
### - All changes will sync immediately to localStorage and re-render on the page so users can instantly see updates.

### Data Management Design (localStorage Update and Remove)
### 1. Update Flow
### - Add an **Edit Profile** action on `7-MyProfile.html` to modify name, grade level, favorite subjects, and study preferences.
### - Add an **Update Goals** action on `8-MyGoals.html` to edit goal text, target hours, and completion status.
### - On submit, JavaScript will:
###   - Read current object from localStorage
###   - Modify only selected fields
###   - Save the updated object back using the same storage keys
###   - Refresh visible content on related pages

### 2. Delete Flow
### - Add delete controls for removable items (example: per-goal remove button).
### - Add a **Reset Data / Clear Profile** button to remove all saved user data when needed.
### - Before deleting, show a confirmation message to prevent accidental data loss.
### - On confirm, JavaScript will remove selected key(s) from localStorage and update the UI state (empty-state messages/cards).

### 3. Full CRUD Mapping in StudyMate
### - **Create:** Sign Up form saves new data to localStorage
### - **Read:** Profile and Goals pages display saved data
### - **Update:** Edit/Update buttons modify saved data
### - **Delete:** Remove goal/reset profile buttons delete saved data

### Updated Wireframes (for implementation)
### Existing pages to be redesigned:
### - `7-MyProfile.html`
###   - Add/Edit mode toggle
###   - Editable input fields in profile card
###   - Save Changes + Cancel buttons
###   - Reset/Clear profile data button
### - `8-MyGoals.html`
###   - Editable goals list
###   - Update goals button
###   - Delete button per goal item
###   - Empty-state design when no goals are saved

### Optional new support page:
### - `9-ManageData.html` (optional)
###   - Central page for reviewing, editing, and deleting all stored user data
###   - Quick action buttons for update/delete operations
###   - Confirmation modal/section for destructive actions

### Wireframe reference
### - Updated wireframe set (Q4 CRUD redesign) will be added to our Canva wireframe file and reflected in repository updates.
### - Existing base wireframe link: https://www.canva.com/design/DAG3rU7xYkQ/16J2xB3DaShDjryoDM4VPw/edit

### Submission and Repository Note
### This proposal section is now part of `README.md` under the required heading **“FINAL MODIFICATION PROPOSAL.”**
### The GitHub project repository maintained by both members will be submitted in KHub so our teacher can access files, implementation updates, and documentation for Quarter 4 final modifications.


