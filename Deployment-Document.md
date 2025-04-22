## Deployment Guide – TaskTracker v3.0.0

> This guide walks you through running the TaskTracker command-line app from a published release — no need to clone or download the repository.

---

## Step 1: Download the Application

1. Visit the **release page**:  
   [https://github.com/russ-mccuen/CS690-FinalProject--/releases](https://github.com/russ-mccuen/CS690-FinalProject--/releases)

2. Download the file:  
   `TaskTrackerProject-v3.zip`

3. Unzip the folder to a location such as your Desktop or Downloads.

---

## Step 2: Install .NET 8.0 Runtime

1. Visit the official .NET 8.0 Runtime page:  
   [https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime)

2. Download and install the **appropriate version for your system**:
   - Most users should choose the **x64 installer**
   - If you're unsure, pick the version that matches your operating system architecture (Windows/macOS/Linux)

3. After installation, verify by running:
   ```bash
   dotnet --version
   ```
   Expected output: `8.0.x`

---

## Step 3: Run the Application

1. Open your terminal (Command Prompt or PowerShell on Windows).
2. Navigate to the extracted folder:
   ```bash
   cd path\to\your\unzipped\TaskTrackerProject
   ```
3. Start the app:
   ```bash
   dotnet TaskTracker.dll
   ```

---

## What You’ll See

You’ll be greeted with this menu:

```
Task Manager v3.0.0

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

---

## Notes

- Data is stored in `tasks.json`, `invoices.json`, and `payments.json` in the same folder.
- You can back up or edit these files manually if needed.
