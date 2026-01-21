# C5 Biometric Access Control System

> **Confidentiality Notice**
>
> Due to the sensitive nature of this project involving government security infrastructure (C5 Baja California), the source code is proprietary and cannot be shared publicly. This repository is intended as a technical overview, architectural case study, and system documentation of the implemented solution.

## Project Overview

**Centralized Biometric Fingerprint Access Control System** for the Command, Control, Communications, and Computing Center (C5) facilities in Baja California.

### Description

C5 operates multiple high-security facilities that previously relied on fragmented third-party access control solutions. This project delivers a unified, proprietary platform that:

- **Centralizes** access control management for all remote facilities.
- **Uses** biometric fingerprint authentication for identity verification.
- **Integrates** directly with existing C5 legacy databases.
- **Provides** real-time monitoring and automated reporting.

---

## Technical Context and Engineering Challenges

### Development Hardware

Two reference biometric devices from the Morpho/IDEMIA ecosystem were used during development:

| Device   | Function                               | Connection |
|----------|-----------------------------------------|------------|
| **MSO1300** | Enrollment Reader (Fingerprint Capture) | USB        |
| **MA520**   | Access Control Terminal (Verification)  | TCP/IP     |

### Critical Integration Challenge: Template Incompatibility

A major issue was identified during integration: biometric template incompatibility between the enrollment reader and the access control terminal.

#### Root Cause

Although both devices are manufactured by Morpho/IDEMIA, they rely on different SDKs and template standards:

- **MSO1300 (Axiompass SDK)**: Generates proprietary, compressed templates (~82 bytes).
- **MA520 (ILV Protocol)**: Requires standard formats such as PK_COMP V2, ANSI 378, or preferably PK_MAT (fixed 512 bytes).

#### Observed Behavior

When transmitting the 82-byte template from the MSO1300 directly to the MA520 via TCP, the terminal returned:

```
Error: 0xFE (ILVERR_BAD_PARAMETER)
```

The packet was rejected because the template length and header did not match any valid ILV format (PKMC or PKMA).

---

## Technical Solution

A **Template Conversion Layer** (middleware) was designed and implemented to resolve the incompatibility.

### Conversion Workflow

```
MSO1300 (Capture) --> MorphoKit Converter --> MA520 (Verification)
        |                    |                      |
     82 bytes          Export to PK_MAT          512 bytes
   (Axiompass)      (Sagem.MorphoKit.dll)      (ILV Protocol)
```

### Process

1. Capture fingerprint data using the MSO1300.
2. Pass the raw template buffer to a MorphoKit converter class.
3. Export the template using:
   
   `Export(template, ..., TemplateFormat.Sagem_PKMAT)`
4. Obtain a standardized 512-byte PK_MAT template.
5. Transmit the converted template to the MA520 using the ILV protocol.

This approach ensured full compatibility without modifying vendor firmware or violating SDK constraints.

---

## System Architecture

The system follows **Clean Architecture** principles with **MVVM** for the presentation layer. All dependencies flow inward toward the Core, ensuring clear separation of concerns, maintainability, and testability.

### Project Structure

- **Core (Class Library)**: Interfaces, DTOs, and base domain entities. No external dependencies.
- **Data (Class Library)**: Entity Framework Core, repository implementations, and MySQL persistence.
- **Business (Class Library)**: Domain services and use cases.
- **Hardware (Class Library)**: Biometric SDK integrations and device abstraction layers.
- **API (ASP.NET Core)**: REST endpoints for external system integration.
- **Desktop (WPF)**: Main client application using MVVM.

---

## Technology Stack

| Category   | Technology                           | Version |
|------------|---------------------------------------|---------|
| Framework  | .NET                                  | 8.0     |
| UI         | WPF                                   | .NET 8  |
| Database   | MySQL                                 | 8.0     |
| ORM        | Entity Framework Core + Pomelo         | 8.0     |
| Reporting  | ClosedXML, PdfSharp                   | —       |
| Charts     | LiveCharts.Wpf                        | 0.9.7   |

---

## Folder Structure

```
C5_PORTA/
├── src/
│   ├── C5.BiometricAccess.Core/
│   │   ├── Interfaces/
│   │   │   ├── Repositories/
│   │   │   ├── Services/
│   │   │   └── Hardware/
│   │   ├── Entities/
│   │   └── Dtos/
│   │
│   ├── C5.BiometricAccess.Data/
│   │   ├── Entities/
│   │   ├── Repositories/
│   │   ├── C5BiometricContext.cs
│   │   └── UnitOfWork.cs
│   │
│   ├── C5.BiometricAccess.Business/
│   │   └── Services/
│   │
│   ├── C5.BiometricAccess.Hardware/
│   │   ├── Devices/
│   │   └── Services/
│   │
│   ├── C5.BiometricAccess.API/
│   │   └── Controllers/
│   │
│   └── C5.BiometricAccess.Desktop/
│       ├── Views/
│       ├── ViewModels/
│       └── Services/
│
├── tests/
├── docs/
└── third-party/
```

---

## Core Features

- **Personnel Management**: Employee registration, role assignment, and fingerprint enrollment.
- **Access Control**: Real-time biometric verification against a centralized database.
- **Monitoring**: Live dashboards displaying entry and exit statistics.
- **Administration**: Configuration of facilities, doors, permissions, and sensor calibration.
- **Reporting**: Automated generation of PDF and Excel audit reports.

