# ApexStore — Production Capstone Web Application

A modular, responsive single-page inventory and catalog management application featuring simulated role-based authentication, real-time search and filtering, full CRUD operations, and client-side state persistence.

## Project Links
- **Live Deployed App:** https://ghadgeswaraj1013-debug.github.io/fullstack-capstone-store-app/
- **GitHub Repository:** https://github.com/ghadgeswaraj1013-debug/fullstack-capstone-store-app

## System Architecture Diagram

```mermaid
flowchart TD
    A[User Browser / Mobile UI] --> B{Auth Guard: localStorage Session}
    B -- No Session --> C[Login View: Username & Role]
    C -- Submit --> D[(localStorage: apex_capstone_user)]
    D --> E[Capstone Dashboard View]
    B -- Active Session --> E
    E --> F[CRUD Controller: Create / Update / Delete]
    E --> G[Catalog Filter & Search Engine]
    F <--> H[(localStorage: apex_capstone_products)]
    G --> I[Dynamic DOM Grid & Inventory Stats]
    H --> I
