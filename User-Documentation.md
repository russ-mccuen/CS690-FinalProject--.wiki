# User Guide – TaskTracker v2.0.0

This document explains how to run and use the TaskTracker v2.0.0 application.

---

## Run the Application

Follow the steps in the [deployment document](https://github.com/russ-mccuen/CS690-FinalProject--/wiki/Deployment-Document) to install .NET, download the published release, and run the program on your local machine.

---

## Usage

### Main Menu

When the application starts, you'll see the following menu:

```
Task Manager v2.0.0

1. View today's tasks
2. Add new task
3. Complete task
4. View completed tasks
5. Create invoice
6. View unpaid invoices
7. Record a payment
8. View all tasks sorted by due date
9. Exit
```

![image](https://github.com/user-attachments/assets/d1708392-9cd9-4112-970e-05ad49e956fa)

---

### 1. View Today’s Tasks

- Displays a list of tasks due **today**.
- Only tasks that are **not completed** and have today’s date as the due date are shown.

![image](https://github.com/user-attachments/assets/77ac324c-38bd-4eff-b9ba-dd5f9b492be7)

---

### 2. Add New Task

- You will be prompted to enter the following information:
  - **Task title**
  - **Due date** in the format `yyyy-mm-dd`
  - **Task description**
  - **Task priority** (e.g., High, Medium, Low)
  - **Client name**

- After entering the required information, the task will be saved to `tasks.json`, and you'll be returned to the main menu.

![image](https://github.com/user-attachments/assets/f0ede452-0857-4131-a852-116eb215ed7f)

---

### 3. Complete a Task

- Displays a numbered list of all **incomplete tasks**, including:
  - Title
  - Due date
  - Description
  - Priority
  - Client name

- Enter the number corresponding to the task you wish to mark as complete.
- The task will be marked as completed and moved to the completed task list (`history`).

![image](https://github.com/user-attachments/assets/cd8ea95b-99b5-48de-9d96-4890f37b128a)

---

### 4. View Completed Tasks

- Displays all tasks that have been marked as completed.
- For each task, the following information is shown:
  - Title
  - Completion date
  - Description
  - Priority
  - Client name

- These tasks are stored separately from active tasks in the completed task history.

![image](https://github.com/user-attachments/assets/4543df37-a2b3-4a6e-9b60-5f2d8f098d29)

---

### 5. Create Invoice

- You will be prompted to enter:
  - **Client name**
  - **Amount due** (as a decimal value)
  - **Due date** in the format `yyyy-mm-dd`

- After entering the required information, an invoice will be created and saved to `invoices.json` with a status of `Unpaid`.

![image](https://github.com/user-attachments/assets/f5804996-f402-424f-900d-b27906714e81)

---
### 6. View Unpaid Invoices

- Displays all invoices with a status of `Pending` (i.e., not yet paid).
- For each invoice, the following information is shown:
  - Invoice ID
  - Client name
  - Amount due
  - Due date
  - Status

- This view helps track which clients still owe payment.

![image](https://github.com/user-attachments/assets/255860dd-ba3b-463d-b1bc-e1b355709f3c)

---
### 7. Record a Payment

- Prompts you to enter the **Invoice ID** of the unpaid invoice.
- Once the invoice is found, you'll be asked to provide:
  - **Payment amount**
  - **Payment method** (e.g., Credit Card, PayPal, etc.)

- The payment is recorded, and the invoice status is updated accordingly.

![image](https://github.com/user-attachments/assets/ed2a6aa3-4628-46a6-8bbb-a44c88c234ae)

---

### 8. View All Tasks Sorted by Due Date

- Displays a list of all **pending (incomplete)** tasks sorted from earliest to latest due date.
- Each task includes:
  - Title
  - Due date
  - Description
  - Priority
  - Client name
- Tasks that are past due will be marked as **OVERDUE** in red.

#### Example: No pending tasks
![716dbb21-0c3b-43ff-b9df-207414ed32cc](https://github.com/user-attachments/assets/0b90dcee-659b-4cc4-a343-438649b8a9da)

#### Example: Multiple sorted tasks with overdue notice
![a9bc84db-73b8-4136-9697-c1e35f8c3647](https://github.com/user-attachments/assets/90747b87-3c42-44aa-b97f-4be4521bdc8e)

---

### 9. Exit

- Saves all data to `tasks.json`, `invoices.json`, and `payments.json`
- Exits the application safely.

---

## Notes

- All data is saved locally in the folder:
  - `tasks.json`
  - `invoices.json`
  - `payments.json`
- All data is automatically saved and will be available the next time you run the application.
- Be sure to use correct date formats when entering due dates or payment info.

---
