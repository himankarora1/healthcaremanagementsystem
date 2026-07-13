# Healthcare Management System

A Java desktop application simulating a multi-organization healthcare ecosystem — modeling how hospitals, blood banks, clinics, disease-control agencies, suppliers, distributors, research labs, and NGOs interact, share resources, and manage roles within a single connected system.

Built as a final project for a Northeastern University course (Group 61).

## Overview

The system models a network of independent organizations that each manage their own employees, roles, and workflows, while participating in a shared ecosystem for things like blood supply, vaccine distribution, and disease tracking. It follows an enterprise-style architecture common in OOAD coursework: a central `EcoSystem`/`Organization`/`Role`/`Employee` pattern, where each organization type extends a shared base and plugs into system-wide directories (blood, vaccines, diseases, doctors, etc.).

### Organization types
- Hospital
- Blood Bank
- Clinic
- CDC (Centers for Disease Control)
- Supplier
- Distributor
- Research Lab
- NGO

### Roles supported
System Admin, Hospital Admin, Blood Bank Admin, Clinic Admin, CDC Admin, CDC Manager, Distributor Admin, Research Lab Admin, Supplier, Doctor, Pharma Manager, Sponsor Admin, NGO Admin, Provider, and End User — each with its own permissions and workflows in the UI.

## Tech Stack

- **Language:** Java 11
- **UI:** Java Swing (NetBeans GUI Builder / JFrame forms)
- **Persistence:** [db4o](https://en.wikipedia.org/wiki/Db4o) object database (embedded, file-based — no external DB server needed)
- **Build tool:** Apache Ant (via NetBeans project structure)
- **IDE:** Apache NetBeans

## Getting Started

### Prerequisites
- JDK 11
- Apache NetBeans (recommended, since this is a NetBeans-structured project with `.form` files for the GUI)

### Running the project
1. Clone the repo
2. Open the `HealthcareManagement` folder as a project in NetBeans
3. Let NetBeans resolve the bundled `db4o-8.0.184.15484-all-java5.jar` dependency
4. Run the project (`main.class` is `userinterface.MainJFrame`)

### Default login
On first run, the system auto-configures a default admin account:
```
Username: admin
Password: admin
```
> This is a seeded demo account for coursework/demo purposes — not meant for any real deployment. If this project is ever extended beyond academic use, replace this with a proper account-creation flow before exposing it anywhere.

### Data storage
Application data is persisted to `HealthcareManagement/DataBank8.db4o`, a local db4o database file included in the repo with seed/demo data. Deleting it resets the system to a blank state (a fresh one will be created on next run via `ConfigureASystem`).

## Project Structure

```
HealthcareManagement/
├── src/
│   ├── Business/          # Domain/business logic layer
│   │   ├── Blood/         # Blood inventory & directory
│   │   ├── CDC/           # Disease tracking
│   │   ├── Clinic/        # Doctor directory, clinic logic
│   │   ├── Employee/       # Employee management
│   │   ├── Enterprise/     # Enterprise-level entities
│   │   ├── Network/        # Cross-organization networking
│   │   ├── Organization/   # Organization types (Hospital, NGO, etc.)
│   │   ├── Role/           # Role definitions & permissions
│   │   ├── Supplier/       # Vaccine/supply directory
│   │   ├── UserAccount/    # Auth & account management
│   │   ├── WorkQueue/      # Task/request queues
│   │   ├── DB4oUtil/       # db4o persistence helpers
│   │   ├── EcoSystem.java  # Root singleton tying the system together
│   │   └── ConfigureASystem.java  # Initial system bootstrap/seed
│   └── userinterface/      # Swing UI, one package per role/org type
│       ├── AdministrativeRole/
│       ├── BloodBank/
│       ├── CDC/
│       ├── Distributor/
│       ├── EndUser/
│       ├── Hospital/
│       ├── NGO/
│       ├── ResearchLab/
│       └── MainJFrame.java # Application entry point
├── build.xml               # Ant build script
└── DataBank8.db4o          # Local db4o database file
```

## Contributors

Built collaboratively by:
- **Himank Arora** ([@himankarora1](https://github.com/himankarora1))
- **Aditya Mitra**
- **Mansi Kamble**

All three contributed across the codebase rather than working in strict isolation — the branch-per-person structure in the git history reflects workflow, not a hard division of ownership.

## Notes for future development

- Consider replacing the seeded `admin`/`admin` account with a proper first-run setup wizard if this is extended past coursework.
- `db4o` is a discontinued/legacy object database; a future iteration could migrate to a modern embedded DB (SQLite, H2) or full backend (Spring Boot + Postgres) if the project grows.
- No automated tests currently exist (`test/` directory is present but empty) — a good next step would be unit tests around the `Business` layer logic.
- Several Swing event handlers still contain NetBeans-generated `// TODO add your handling code here:` placeholders (mostly in `EndUser` and `AdministrativeRole` panels) — these are auto-generated stubs from the GUI builder, not bugs, but worth revisiting if those specific actions need real behavior wired up.
