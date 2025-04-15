# Architecture Design

This page presents the system architecture for the freelance management application. The architecture diagram was created using Excalidraw and illustrates the major components and their interactions.

## Diagram Overview

The architecture is designed as a lightweight, file-based console application built with .NET 8. It uses JSON file storage for persistence and emphasizes modular components that align with the project’s functional and non-functional requirements.

![ui_design](https://github.com/user-attachments/assets/f1ac2642-990c-49e2-9004-87b1bbab2444)


## Components

- **Task Manager**: Handles task creation, updates, sorting, and completion.
- **Invoice Manager**: Manages invoice creation, assignment of unique IDs, and tracking of status.
- **Payment Processor**: Handles the recording of payments and updates financial records.
- **Client Manager**: Manages client information and associations with tasks and invoices.
- **Storage Layer (JSON File Storage)**: Stores all data persistently, simulating a lightweight database.

## Notes

- The diagram emphasizes separation of concerns by dividing responsibilities across dedicated components.
- Communication between components is designed to be direct and minimal to reduce complexity.
- As per the project constraint, this system is built using a console interface only.

---

*This architecture fulfills the requirement for Excalidraw-based system design, as stated in the project guidelines.*
