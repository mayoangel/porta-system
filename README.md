Aquí tienes el código del README limpio, sin emojis, listo para copiar y pegar.Markdown# C5 Biometric Access Control System (PORTA)

[![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)](https://dotnet.microsoft.com/)
[![WPF](https://img.shields.io/badge/UI-WPF-blue.svg)]()
[![MySQL](https://img.shields.io/badge/DB-MySQL%208.0-orange.svg)]()
[![Architecture](https://img.shields.io/badge/architecture-Clean%20Architecture-green.svg)]()

> **CONFIDENTIALITY NOTICE**
> Due to the sensitive nature of this project involving government security infrastructure (**C5 Baja California**), the source code is proprietary and cannot be shared publicly. This repository serves as a technical overview, architectural case study, and system documentation of the implemented solution.

---

## Project Overview

The **C5 PORTA** system is a centralized biometric access control platform designed to unify security management across multiple government command centers. It replaces fragmented third-party solutions with a proprietary, robust architecture that integrates directly with legacy databases and hardware.

### Key Capabilities
* **Centralized Management:** Controls access for multiple remote facilities from a single dashboard.
* **Biometric Verification:** Fingerprint authentication using Morpho/IDEMIA sensors.
* **Real-time Monitoring:** Live telemetry of entry/exit events.
* **Legacy Integration:** Seamless connection with existing C5 SQL infrastructure.

---

## The Engineering Challenge: "Protocol Wars"

One of the critical achievements of this project was solving a hardware interoperability deadlock between devices of different generations.

### The Problem
We needed to enroll users using the **MSO1300** USB scanner but verify them on the **MA520** TCP/IP terminal. Despite being from the same manufacturer, they used incompatible template standards:

* **MSO1300 (Axiompass SDK):** Produced a compressed, proprietary 82-byte template.
* **MA520 (ILV Protocol):** Rejected anything that wasn't a standard 512-byte `PK_MAT` format.

Sending the 82-byte template resulted in a `0xFE (ILVERR_BAD_PARAMETER)` error, blocking the entire rollout.

### The Solution: Middleware Conversion Layer
We engineered a translation layer using undocumented features of the `MorphoKit` DLLs to "inflate" and standardize the templates before transmission.

```mermaid
graph LR
    subgraph Enrollment [Step 1: Capture]
        A[MSO1300 USB] -->|Raw Buffer<br/>82 bytes| B(Axiompass SDK)
    end

    subgraph Middleware [Step 2: Conversion Layer]
        B --> C{MorphoKit<br/>Converter}
        C -->|Export Function| D[PK_MAT Template<br/>512 bytes]
    end

    subgraph Verification [Step 3: Access Control]
        D -->|ILV Protocol<br/>TCP/IP Payload| E[MA520 Terminal]
        E --> F[Access Granted]
    end

    style C fill:#f96,stroke:#333,stroke-width:2px,color:white
    style E fill:#4CAF50,stroke:#333,stroke-width:2px,color:white
System ArchitectureThe project strictly follows Clean Architecture principles combined with MVVM for the WPF presentation layer. Dependencies flow inward, ensuring the Core domain logic remains independent of UI, Database, or Hardware drivers.Fragmento de códigoflowchart TB
    subgraph Presentation ["Presentation Layer"]
        API["ASP.NET Core API"]
        Desktop["WPF Desktop App (MVVM)"]
    end

    subgraph Business ["Application Layer"]
        Services["Use Cases & Domain Services"]
    end

    subgraph Infrastructure ["Infrastructure Layer"]
        Data["Persistence (EF Core + MySQL)"]
        Hardware["Biometric Drivers (Morpho SDK)"]
    end

    subgraph Core ["Core Domain"]
        Interfaces["Repository Interfaces"]
        DTOs["Data Transfer Objects"]
        Entities["Base Entities"]
    end

    Presentation --> Business
    Business --> Infrastructure
    Infrastructure --> Core
    Business --> Core
    
    style Core fill:#2563eb,color:#fff
    style Business fill:#3b82f6,color:#fff
    style Infrastructure fill:#60a5fa,color:#fff
Module DependenciesVisualization of how the separate .NET projects reference each other:Fragmento de códigoflowchart LR
    Desktop[Desktop.UI] --> Business
    Desktop --> Hardware
    API[Web.API] --> Business
    Business --> Data
    Business --> Hardware
    Business --> Core
    Data --> Core
    Hardware --> Core
Project StructureEvidence of the codebase organization and naming conventions:BashC5_PORTA/
├── src/
│   ├── C5.BiometricAccess.Core/          # Domain Entities & Interfaces (Zero Dependencies)
│   ├── C5.BiometricAccess.Business/      # Business Logic & Service Implementations
│   ├── C5.BiometricAccess.Data/          # EF Core Context & Repositories
│   ├── C5.BiometricAccess.Hardware/      # MorphoKit Wrappers & Device Factory
│   ├── C5.BiometricAccess.API/           # REST API for external integrations
│   └── C5.BiometricAccess.Desktop/       # WPF Application (Views, ViewModels)
│
├── tests/                                # NUnit Test Projects
├── docs/                                 # Architecture diagrams
└── third-party/
    └── biometric-sdks/                   # Native DLLs (MorphoKit.dll, PRLIB.dll)
Core Workflows1. Biometric Enrollment ProcessHow a new employee is registered and their fingerprint digitized.Fragmento de códigosequenceDiagram
    participant U as User (UI)
    participant VM as EnrollmentViewModel
    participant S as BioService
    participant Factory as DeviceFactory
    participant Device as MSO1300
    participant DB as MySQL

    U->>VM: Click "Capture Fingerprint"
    VM->>S: Request Enrollment
    S->>Factory: Get Active Device
    Factory->>Device: Initialize USB Connection
    Device-->>S: Return Raw Template (82b)
    S->>S: Convert to PK_MAT (512b)
    S->>DB: Encrypt & Save Template
    DB-->>S: Success
    S-->>VM: Update UI "Fingerprint Registered"
2. Access Verification LogicThe flow when a user places their finger on a terminal at a gate.Fragmento de códigosequenceDiagram
    participant Sensor as MA520 Terminal
    participant S as AccessControlService
    participant Repo as TemplateRepository
    participant Perms as PermissionService
    participant Log as AuditLog

    Sensor->>S: Fingerprint Detected (TCP Signal)
    S->>Sensor: Fetch Live Template
    Sensor-->>S: Template Data
    S->>Repo: Find Match (1:N Search)
    Repo-->>S: Employee Found (ID: 104)
    S->>Perms: Check Zone Permissions
    
    alt is Authorized
        Perms-->>S: Access Allowed
        S->>Sensor: Send Open Command
        S->>Log: Record "Entry Granted"
    else is Denied
        Perms-->>S: Access Denied
        S->>Log: Record "Unauthorized Attempt"
    end
Tech StackCategoryTechnologyLanguageC# (.NET 8.0)Desktop UIWPF (Windows Presentation Foundation)ArchitectureClean Architecture + MVVM + Unit of WorkDatabaseMySQL 8.0 (Hosted on C5 VPN)ORMEntity Framework Core 8HardwareMorpho MSO1300 & MA520 (TCP/IP & USB)AuthorAngel David Mayo Ramos Lead Developer & Software Engineer LinkedIn | Email
