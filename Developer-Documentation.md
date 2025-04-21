Certainly! Here's the full **Developer Documentation** for your project:

---

# **Developer Documentation**

### **SDKs & Tools**
To replicate the development environment for this project, ensure you have the following SDKs and tools installed:
1. **.NET SDK**: Install version 8 of the .NET SDK either from the official [[dotnet SDK page](https://dotnet.microsoft.com/download)](https://dotnet.microsoft.com/download) or using your Linux distribution's package manager.
2. **Git**: Install Git either from the official [[Git page](https://git-scm.com/downloads)](https://git-scm.com/downloads) or using your operating system's package manager.

### **Cloning the Repository**
To get started, clone the repository to your local machine:

```bash
git clone https://github.com/russ-mccuen/CS690-FinalProject--
```

### **Setting Up the Development Environment**

1. **Navigate to the Solution Folder**:
   Change to the project directory after cloning it:

   ```bash
   cd TaskTracker
   ```

2. **Run Tests**:
   Run the tests to ensure the environment is set up correctly:

   ```bash
   dotnet test
   ```

   If the tests pass, your development environment is successfully set up.

### **Running the Application**

1. **Navigate to the Project Directory**:
   Open your terminal (Command Prompt or PowerShell on Windows), and navigate to the `TaskTracker` project directory:

   ```bash
   cd path\to\your\unzipped\TaskTracker
   ```

2. **Run the Application**:
   Inside the `TaskTracker` directory, run the following command to start the application:

   ```bash
   dotnet run
   ```

### **Development Workflow**

The repository is protected, meaning direct commits to the `main` branch are not allowed. To contribute:

1. **Create a New Branch**:
   Create a new branch for your work.

2. **Make Changes**:
   Implement your changes in this new branch.

3. **Test Locally**:
   Run tests to ensure your changes work as expected.

4. **Commit and Push**:
   After testing locally, commit and push your changes to the new branch.

5. **Create a Pull Request**:
   Open a pull request for your changes to be reviewed and merged.

### **Creating a Release**

1. **Publish the Application**:
   Inside the solution directory, run the following command to publish the application:

   ```bash
   dotnet publish
   ```

2. **Create the Release Zip**:
   After publishing the application, create a zip file containing all the executables:

   ```bash
   zip -r TaskTrackerProject.zip *
   ```

3. **Create a New Release on GitHub**:
   - Go to the **Releases** page of your GitHub repository.
   - Create a new release with the appropriate version number.
   - Add any relevant release notes (e.g., new features, bug fixes, etc.).
   - Upload the `TaskTrackerProject.zip` file.

---

This is the complete **Developer Documentation**. Feel free to adjust it as needed for your project. Let me know if you'd like any further refinements!