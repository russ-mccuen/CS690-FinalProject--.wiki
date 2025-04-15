This document explains how to run and use the TaskTracker v1.0.0 application.

---

## Run the Application

- You can follow the steps in the [deployment document](./Deployment-Document) to run it on your local machine.

---

## Usage

### Main Menu

When the application starts, you will see a main menu with options.

<img width="234" alt="Screenshot 2025-04-06 at 15 55 59" src="https://github.com/user-attachments/assets/f6491b97-3d11-4e06-8d16-622f6dbaeeea" />

---

### 1. View Today’s Tasks

- Select this option to display a list of tasks due today.
- Only tasks that are **not completed** and have a due date equal to today’s date will be shown.

<img width="516" alt="Screenshot 2025-04-06 at 15 56 48" src="https://github.com/user-attachments/assets/daee3f36-48e6-4d01-a54f-a2740efc07cc" />

---

### 2. Add New Task

- You’ll be prompted to enter a **task title**.
- Then, you’ll be prompted to enter a **due date** in the format `yyyy-mm-dd`.
- The task will be saved to your local JSON file.

<img width="399" alt="Screenshot 2025-04-06 at 15 57 50" src="https://github.com/user-attachments/assets/ede705c0-58d4-4319-aca7-634e5bcf1808" />

---

### 3. Complete a Task

- Displays a numbered list of **incomplete** tasks.
- Select the number corresponding to the task you want to mark as complete.
- The task will be updated and excluded from the “today’s tasks” list.

<img width="520" alt="Screenshot 2025-04-06 at 15 58 44" src="https://github.com/user-attachments/assets/33620f0e-ca62-41eb-9dcd-67362de7f72f" />

---

### 4. Exit

- Selecting this option saves all tasks to `tasks.json` and exits the program cleanly.

<img width="232" alt="Screenshot 2025-04-06 at 15 58 59" src="https://github.com/user-attachments/assets/b91690c3-b7d0-4833-9b50-89ba43fbcff3" />

---

## Notes

- The application saves all task data in a file named `tasks.json` in the project directory.
- Tasks are persisted between runs of the program.
- Only tasks with valid title and due date are accepted.

---
