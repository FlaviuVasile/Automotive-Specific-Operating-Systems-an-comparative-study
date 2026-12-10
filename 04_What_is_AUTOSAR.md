# What is AUTOSAR?

## 1. Definition and purpose

AUTOSAR (AUTomotive Open System ARchitecture) is an international industry partnership established in 2003 to standardize automotive software architecture and interfaces. Its objectives include software reuse, interoperability and reducing dependencies between application software and hardware [1].

AUTOSAR is not a single executable operating system. It defines software platforms, interfaces and development methodologies that can be implemented by different suppliers.

## 2. AUTOSAR Classic Platform

Classic targets embedded electronic control units (ECUs) with demanding predictability and responsiveness requirements. Its architecture comprises three main layers [1, 2]:

- **Application:** vehicle functions implemented as software components.
- **Runtime Environment (RTE):** mediates communication and access to basic software.
- **Basic Software (BSW):** provides system services, ECU abstraction, microcontroller abstraction and complex drivers.

The operating system belongs to the system software infrastructure rather than representing the entire Classic Platform. The layered design facilitates reuse and integration of software from different suppliers.

## 3. AUTOSAR Adaptive Platform

Adaptive targets higher-performance ECUs based on microprocessors. It defines the AUTOSAR Runtime for Adaptive Applications (ARA), with standardized services and APIs organized into functional clusters above a POSIX operating system. The official architecture identifies POSIX PSE51 and C++ STL interfaces [3].

Adaptive supports runtime service discovery, flexible application communication and software updates. Functional clusters include Execution Management, Communication Management and Platform Health Management. Classic and Adaptive can coexist in the same vehicle [3].

## 4. Platform comparison

| Dimension | Classic | Adaptive |
| --- | --- | --- |
| Target hardware | Microcontrollers | Microprocessors / high-performance ECUs |
| Architecture | Application, RTE and BSW layers | ARA functional clusters above an OS |
| Communication | Component ports and RTE | Service-oriented communication and runtime discovery |
| Main design emphasis | Predictable embedded control | Flexible integration and high-performance applications |
| OS relationship | OS as part of the platform infrastructure | Runtime hosted on a POSIX OS |

Source: synthesis of official platform descriptions [1–3].

## 5. Foundation and interoperability

The AUTOSAR Foundation provides common specifications and protocols intended to support interoperability between Classic, Adaptive and non-AUTOSAR systems [1].

## 6. Relevance to the dissertation

For a comparative study of automotive operating systems, the distinction between platform specifications and concrete OS implementations is essential. Candidate evaluation criteria include scheduling, response time, memory footprint, hardware requirements and isolation mechanisms. These are proposed research dimensions, not measured results. Neither platform selection alone nor this architectural comparison establishes functional safety compliance or worst-case timing guarantees.

## 7. Official references

All pages accessed on 10 December 2026. The official platform pages identify R26-11 as the current release at the time of access.

1. AUTOSAR. *AUTOSAR – Automotive Open System Architecture*. https://www.autosar.org/
2. AUTOSAR. *Classic Platform*. https://www.autosar.org/standards/classic-platform
3. AUTOSAR. *Adaptive Platform*. https://www.autosar.org/standards/adaptive-platform

**Evidence scope:** This introductory note is based on the official website descriptions, not an exhaustive review of the normative R26-11 specifications. No benchmark results or certification claims are asserted.
