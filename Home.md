Welcome to the CS690-FinalProject-- wiki!

## Assigned Scenario

_**A Day in the Life of Taylor**_

**Morning**

Taylor starts the day with a coffee and a long to-do list for freelance projects. There’s a logo design for one client, content writing for another, and an overdue invoice to send. “Where do I even start?” Taylor mutters, staring at the scribbled notes.

Taylor grabs a notebook to organize tasks but gets distracted by an email asking for an update on a project.


**Late Morning**

After finishing a meeting with a new client, Taylor checks the calendar. There are deadlines looming, but which one comes first? Flipping through notes doesn’t help much. “I really need to track these deadlines better,” Taylor sighs, opening yet another blank spreadsheet that will likely remain unused.


**Lunch**

During lunch, Taylor chats with a friend who’s also a freelancer. “I track all my tasks, deadlines, and payments in one place,” the friend says. Taylor nods, thinking about how many invoices are still unpaid.

“I should start tracking this stuff too,” Taylor thinks but feels overwhelmed by the idea of managing everything manually.

 
**Afternoon**

Back at the desk, Taylor juggles three tasks at once: sending a draft to one client, brainstorming ideas for another, and replying to a third about a delayed payment. “Didn’t I send that invoice last week?” Taylor wonders, scrolling through emails to check.


**Evening**

As the day winds down, Taylor looks at the scattered sticky notes and reminders on the desk. Some tasks are done, some are forgotten, and some have fallen through the cracks. “If only I had a way to stay on top of all this,” Taylor mutters before calling it a night.


***


## Business Requirement
I create software that helps freelancers efficiently manage their tasks, deadlines, and invoices in one place. This system will allow users to track their projects, organize tasks, monitor deadlines, and ensure timely payments, reducing the risk of missed work or overdue invoices.

## Use Cases

### **UC1: Add a Task**
- **Actor:** Taylor (Freelancer)  
- **Description:** Taylor adds a new task with details like title, description, due date, priority, and client.  
- **Precondition:** Taylor is logged into the system.  
- **Postcondition:** The task is saved and available for tracking.  
- **Functional Requirements:**
  - [FR1: The system will allow adding tasks with details](https://github.com/russ-mccuen/CS690-FinalProject/issues/1) (**Priority: High**)  
  - [FR2: The system will validate required fields](https://github.com/russ-mccuen/CS690-FinalProject/issues/2) (**Priority: Medium**)  

---

### **UC2: View Tasks by Deadline**
- **Actor:** Taylor  
- **Description:** Taylor views all tasks sorted by deadline.  
- **Precondition:** At least one task exists in the system.  
- **Postcondition:** Taylor has an overview of upcoming and overdue tasks.  
- **Functional Requirements:**
  - [FR3: The system will display tasks sorted by due date](https://github.com/russ-mccuen/CS690-FinalProject/issues/3) (**Priority: High**)  
  - [FR4: The system will highlight overdue tasks](https://github.com/russ-mccuen/CS690-FinalProject/issues/4) (**Priority: Medium**)  

---

### **UC3: Mark Task as Completed**
- **Actor:** Taylor  
- **Description:** Taylor marks a completed task so it is removed from the pending list.  
- **Precondition:** The task exists in the system.  
- **Postcondition:** The task is no longer listed under pending tasks.  
- **Functional Requirements:**
  - [FR5: The system will allow marking tasks as completed](https://github.com/russ-mccuen/CS690-FinalProject/issues/5) (**Priority: High**)  
  - [FR6: Completed tasks will be moved to history](https://github.com/russ-mccuen/CS690-FinalProject/issues/6) (**Priority: Low**)  

---

### **UC4: Create an Invoice**
- **Actor:** Taylor  
- **Description:** Taylor generates an invoice for a client with an amount, issue date, due date, and status.  
- **Precondition:** A client exists in the system.  
- **Postcondition:** The invoice is saved and marked as **"Pending"**.  
- **Functional Requirements:**
  - [FR7: The system will allow invoice creation](https://github.com/russ-mccuen/CS690-FinalProject/issues/7) (**Priority: High**)  
  - [FR8: The system will assign a unique ID to each invoice](https://github.com/russ-mccuen/CS690-FinalProject/issues/8) (**Priority: Medium**)  

---

### **UC5: View Unpaid Invoices**
- **Actor:** Taylor  
- **Description:** Taylor views all outstanding invoices.  
- **Precondition:** At least one invoice exists in the system.  
- **Postcondition:** Taylor has an overview of outstanding payments.  
- **Functional Requirements:**
  - [FR9: The system will list unpaid invoices](https://github.com/russ-mccuen/CS690-FinalProject/issues/9) (**Priority: High**)  
  - [FR10: The system will display due dates for unpaid invoices](https://github.com/russ-mccuen/CS690-FinalProject/issues/10) (**Priority: Medium**)  

---

### **UC6: Record a Payment**
- **Actor:** Taylor  
- **Description:** Taylor marks an invoice as paid and records payment details.  
- **Precondition:** The invoice exists in the system.  
- **Postcondition:** The invoice is marked as **Paid**, and Taylor’s financial records are updated.  
- **Functional Requirements:**
  - [FR11: The system will allow marking invoices as paid](https://github.com/russ-mccuen/CS690-FinalProject/issues/11) (**Priority: High**)  
  - [FR12: The system will store payment details (date, amount, method)](https://github.com/russ-mccuen/CS690-FinalProject/issues/12) (**Priority: Medium**)  

---

## **Non-Functional Requirements**
- **[NFR1: The system will persist user data across sessions to ensure no information is lost between uses](https://github.com/russ-mccuen/CS690-FinalProject/issues/13)** (**Priority: High**)  
- **[NFR2: The system will provide a command-line interface (CLI)](https://github.com/russ-mccuen/CS690-FinalProject/issues/14)** (**Priority: High**)  
- **[NFR3: The system will ensure query response time is under one second](https://github.com/russ-mccuen/CS690-FinalProject/issues/15)** (**Priority: Medium**)  

---

## Constraints

- The application must be developed using **.NET version 8**.
- The user interface must be implemented as a **console application** (CLI).
- The project must be **completed by April 25, 2025**.

