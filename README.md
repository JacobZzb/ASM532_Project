# SeedTrace: A Smart Tracking System for Seed Testing Labs

**ASM 532 — Project Part 3: Software Engineering R&D Project Specification**  

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Users and Requirements](#2-users-and-requirements)
3. [Overarching Methodology](#3-overarching-methodology)
4. [Data Acquisition Plan](#4-data-acquisition-plan)
5. [Solution Architecture](#5-solution-architecture)
6. [Anticipated Challenges](#6-anticipated-challenges)
7. [Roadmap](#7-roadmap)
8. [References](#8-references)

## 1. Problem Statement

### 1.1 Project Background and Problemsketch-dashboard.png、sketch-page-navigation.png、sketch-testing-workflow.png

<img src="images/seedtrace-logo.png" alt="SeedTrace logo" width="320">

*SeedTrace logo designed and generated using OpenAI’s AI image-generation tool.*

The idea for this project arose from my observations of seed-testing workflows during my laboratory experience at the Indiana Crop Improvement Association (ICIA). Staff manage seeds from different lots, species, and varieties, arrange germination tests according to applicable protocols—typically based on regional regulations and testing standards—and track samples across different rooms and germination chambers. 

I noticed that staff spent considerable time each day walking through germination rooms to check whether samples had reached the required inspection, treatment, or transfer times, while also checking which chambers were available for new tests.

The regulatory context reinforces the importance of accurate testing information. The U.S. Department of Agriculture's Agricultural Marketing Service explains that the Federal Seed Act regulates agricultural and vegetable seeds shipped in interstate commerce and requires labeling information that includes germination percentage and seed kind and varietal identification ([USDA AMS, n.d.](#ref-usda-fsa)). More specifically, 7 C.F.R. § 201.58 provides germination-testing requirements by seed kind, including substrates, temperatures, first and final count times, and special procedures such as prechilling ([7 C.F.R. § 201.58, 2026](#ref-cfr-20158)). These sources provide a basis for organizing testing requirements in SeedTrace; they do not themselves require the proposed dashboard or establish which protocol applies to every ICIA test.

The complexity of this work comes from differences among testing requirements. Different seeds or test methods may require different temperatures, treatment stages, and durations. Staff must know which protocol applies to each sample, its current stage and location, and its next required action. After testing, germination results must be linked to the corresponding samples for retrieval and traceability.

Manual checks can lead to information being missed. Delays in updating records can also increase the risk of test failure and make the work more difficult. This project will investigate how a unified information system can support these activities.

### 1.2 Why Is This an Informatics Problem?

This problem concerns how testing information is collected, organized, linked, and communicated. Testing standards define the conditions and procedures a sample should receive; sample records identify what is being tested; equipment records indicate where samples are located and whether equipment is available; monitoring data describe current environmental conditions; and result records preserve the final evaluation. Connecting these sources allows staff to determine what needs to happen next.


### 1.3 Who Is Affected?

The primary users are seed-testing technicians and laboratory managers. 
Clients submitting samples are also affected indirectly. 

### 1.4 Why Has the Problem Not Been Fully Resolved?

A new system must also fit staff members' existing working habits. If registration, confirmation, and retrieval require too much additional effort, sustained use may be difficult.

In addition, the costs of sensors, dashboard development, and database setup may make implementing a solution less urgent for some laboratories.

### 1.5 Project Goal

This project proposes SeedTrace, an information management system for seed-testing laboratories. It builds on the three directions: sample ID tracking, a testing protocol assistant, and environmental alerts. (MVP for the project)
A dashboard will support sample registration, protocol selection, sample location and stage queries, chamber monitoring, operational reminders, and result recording.

## 2. Users and Requirements

### 2.1 Primary Users and Their Needs

SeedTrace's primary users are seed-testing technicians and laboratory managers.

| User Group | Responsibilities | Needs |
| --- | --- | --- |
| **Seed-testing technicians** | • Register samples<br>• Perform testing operations<br>• Inspect germination<br>• Record results | • Locate samples quickly<br>• View the applicable protocol, current stage, assigned chamber, and next action time<br>• Receive clear notifications about environmental abnormalities and upcoming tasks<br>• Record completed inspections or transfers |
| **Laboratory managers** | • Coordinate testing schedules<br>• Manage staff and equipment | • View active tests, samples awaiting assignment, chamber usage, and abnormalities in one place<br>• Potentially receive chamber recommendations in a later version, with staff confirming the final assignment |
| **Clients submitting samples** | • Submit samples for testing | • Retrieve and track their own results<br>• In the current version, results will be stored in the database; client self-service is not a primary objective |

### 2.2 Requirements Evidence and Scope

The initial requirements are based on my observations at ICIA. Testing conditions and operational steps will be based on applicable testing standards and laboratory-approved procedures.

The requirements are written using the Easy Approach to Requirements Syntax (EARS), introduced by Mavin et al. (2009). EARS provides structured natural-language patterns for expressing system requirements, including the conditions or events under which a system must respond. In this project, patterns such as "When ... the system shall ..." and "If ... the system shall ..." make the intended behavior explicit ([Mavin et al., 2009](#ref-ears)). EARS structures the requirement statements; the acceptance checks in the tables describe how the proposed SeedTrace behavior would be verified.

### 2.3 Functional Requirements

| ID | Requirement (EARS) | FR / NFR | Evidence | Priority | Acceptance Check |
| --- | --- | --- | --- | --- | --- |
| R1 | When staff register a sample, the system shall store a unique sample ID, species or variety, client information, and the assigned chamber ID, if available. | FR | ICIA observations; sample-tracking needs | Must | Register and retrieve a sample and verify each field. Attempt to enter a duplicate ID and confirm that the system rejects it. |
| R2 | When staff select a protocol, the system shall display its operational steps, environmental conditions, and required durations, and associate the selected protocol version with the sample. | FR | Different seeds and testing methods have different requirements | Must | Compare the steps, conditions, durations, and version of protocols within the initial scope against the approved source materials. |
| R3 | When staff view a germination chamber, the system shall display its registered equipment ID, room location, usage status, and environmental readings obtained through the device interface. | FR | ICIA observations; environmental-monitoring needs | Must | Verify equipment and room records.  |
| R4 | If a chamber temperature reading not in the range allowed by the applicable testing protocol, the system shall display an alert | FR | Protocol temperature requirements | Must | Supply simulated readings within the range, below the lower limit, and above the upper limit, and verify that alerts are triggered correctly. |
| R5 | When staff request a chamber assignment recommendation, the system shall recommend available equipment whose environmental conditions match the selected protocol. | FR | ICIA observations; need to find available chambers | Could | Create records for available, occupied.|
| R6 | When an authorized user submits test results, the system shall save them under the corresponding sample ID and allow retrieval by that ID. | FR | Result retrieval and traceability needs | Must | Save results and retrieve them by sample ID. Confirm that they are correct and are not associated with another sample. |
| R7 | Where automated seedling evaluation is enabled in a future version, the system shall assist analysts in classifying germination outcomes. | FR | Outside the current MVP | Won't | Not evaluated in the current version.|
| R8 | When a sample reaches its scheduled inspection, treatment, or transfer time, the system shall display the due task on the dashboard, identifying the sample ID, current location, and required action. | FR | ICIA observations of inspection rounds | Must | Set example start and action times, simulate tasks becoming due, and verify the timing and content of the displayed tasks. |
| R9 | If the device interface cannot provide valid readings, the system shall mark the environmental status as "Data unavailable" and prompt staff to investigate. | FR | Inferred from real-time monitoring design; requires laboratory confirmation | Won't | — |

### 2.4 Non-Functional Requirements

| ID | Requirement (EARS) | FR / NFR | Evidence | Priority | Acceptance Check |
| --- | --- | --- | --- | --- | --- |
| N1 | The system shall distinguish normal, inspection-due, and abnormal states using both text and color. | NFR | Dashboard usability design need; requires user confirmation | Must | Review all status cards and confirm that their meaning can be understood without relying on color. |
| N2 | The system shall support daily database backups and restoration of sample, protocol, equipment, and result records from a backup. | NFR | Risk of data loss; design inference | Should | — |

### 2.5 MVP

The MVP will prioritize sample registration, protocol selection, and dashboard development. Dashboard functions will include chamber environmental displays, temperature alerts, scheduled task reminders, operation confirmations, and result recording, with necessary access controls and record traceability.

All real-time environmental monitoring functions depend on actual device interfaces. Early development will use simulated readings to check display and alert logic. Real device connections will be verified after integration permission is obtained. Simulated-data testing cannot replace checks of actual sensors, communication reliability, and device readings.

## 3. Overarching Methodology

SeedTrace will use an iterative development approach centered on user needs. The project will first verify actual laboratory workflows, translate requirements into data structures, interfaces, and software functions, and then improve the design through scenario testing and a small-scale pilot. All activities described below are planned work.

### 3.1 Understand Workflows and Confirm Requirements

The first stage will use observation and brief interviews to understand how technicians and laboratory managers register samples, select testing protocols, assign chambers, perform inspections, and record results. Particular attention will be given to when staff need to walk through rooms, how they determine the next action time, and how they establish whether equipment is available.

Existing recordkeeping methods and software tools will also be reviewed with laboratory staff to identify which functions SeedTrace should supplement. Proposed notification methods, permissions, equipment states, and result fields will be reviewed individually to confirm their necessity and conditions of use. Permission should be obtained before observations or discussions involve real client information, and de-identified examples should be used whenever possible.

### 3.2 Translate Requirements into Design

Early sketches illustrate how sample information, chamber conditions, and results could be connected (Figure 1), how users could navigate between pages (Figure 2), and how the dashboard could present sample and chamber status (Figure 3). These sketches are initial design concepts for discussion with laboratory staff.

![sketch of seed testing information and workflow](images/sketch-testing-workflow.png)

*Figure 1. Initial sketch connecting seed records, chamber and room conditions, and test results.*

![sketch of navigation between the dashboard, search pages, and sample registration](images/sketch-page-navigation.png)

*Figure 2. Initial page-navigation sketch for the dashboard, sample and chamber searches, and new sample entry.*

![dashboard sketch showing sample and chamber cards](images/sketch-dashboard.png)

*Figure 3. Initial dashboard sketch showing sample progress, chamber conditions, and alerts.*

The existing webpage example can support discussions of layout and interactions. Its simulated data do not demonstrate that device connections, automatic reminders, or database functions have been implemented.

### 3.3 Develop the MVP in Stages

Development will follow the complete basic workflow. Sample registration, protocol selection, sample-to-chamber associations, task generation, and result storage will be implemented first, followed by environmental readings and temperature alerts. Access controls and modification histories will be designed alongside the related functions.


### 3.4 Functional Verification and User Evaluation

Functional verification will follow the acceptance checks in Section 2 and cover normal and exceptional scenarios, including:

- Registering a sample and retrieving its information.
- Selecting a protocol and checking its steps, conditions, and action times.
- Simulating temperature excursions or device-data interruptions.
- Confirming sample inspections and transfers and checking record updates.
- Saving and retrieving results and checking permissions and modification histories.

User evaluation will invite technicians and laboratory managers to complete representative tasks, such as locating a sample, identifying due actions, viewing available equipment, and entering results. Task completion, time, errors, and feedback will be recorded to assess whether the system helps users find information and whether it introduces new data-entry burdens.

Subject to laboratory approval, a pilot will be conducted with a small set of samples, protocols, and devices. During the pilot, SeedTrace will be checked alongside existing practices rather than immediately replacing established records and quality-control procedures.

## 4. Data Acquisition Plan

### 4.1 Data Content and Sources

SeedTrace needs to connect testing standards, sample information, chamber information, and test results. Data will be obtained through document review, staff entry, and device interfaces.

| Data Category | Main Content | Acquisition Method |
| --- | --- | --- |
| Testing standards | Standard names and versions, applicable species, operational steps, temperatures, durations, and count times | The developer will compile applicable federal regulations, AOSA rules, and laboratory SOPs for review by laboratory personnel. |
| Sample information | Sample ID, species or variety, client, selected protocol, chamber, current stage, and start time | Staff will enter data through forms. Existing records may be imported after cleaning. |
| Chamber information | Equipment ID, room location, usage status, and supported environmental conditions | Equipment will be inventoried and registered with laboratory personnel. |
| Environmental readings | Temperature, humidity, associated device ID, and collection time | Readings will be obtained through sensors or device interfaces. Early development will use simulated data. |
| Operation and result records | Inspection or transfer time, operator, notes, and applicable results such as germination, abnormal-seedling, and dead-seed percentages | Analysts will enter records after completing an operation or evaluation. |

Staff will register equipment locations, while device interfaces will provide temperature and humidity. Although the dashboard will not display reading-update times, the backend must retain collection times to assess data validity and detect interrupted connections.

### 4.2 Collection and Validation

The initial scope will include a small number of commonly tested species, such as corn and soybean, and protocols actually used by the laboratory. The 2023 edition of the AOSA *Rules for Testing Seeds*, Volume 1, provides a design reference for organizing species-specific germination methods, including substrates, temperatures, and first and final count times in Table 6A ([AOSA, 2023](#ref-aosa)). Before implementation, laboratory personnel will verify the applicable edition and approved procedures. Each protocol will record its source, version, and scope. It will be used to generate conditions and tasks only after approval. Rules from different sources must not be combined indiscriminately.

Sample entry will check ID uniqueness, required fields, and equipment-ID validity. Result entry will check percentage ranges and completeness against the applicable evaluation categories. 

### 4.3 Data Management

Data will be stored in database, with associations established through sample IDs, protocol IDs, and chamber IDs. Protocol versions will be retained when updates are made, and existing tests will remain associated with the versions originally selected.

## 5. Solution Architecture

### 5.1 Overall Architecture

SeedTrace will use a web frontend, an application backend, and a relational database, with device interfaces providing chamber environmental readings. Staff will register samples, view status, and enter results through a browser. The backend will process operations, query data, and check testing conditions.

The proposed technologies are:

| Component | Proposed Technology | Main Role |
| --- | --- | --- |
| Web frontend | HTML, CSS, JavaScript, and Bootstrap | Display the dashboard, forms, sample details, and results. |
| Application backend | Python and Django | Process requests, check protocol conditions, generate tasks and alerts, and manage permissions. |
| Database | SQLite for the initial prototype | Store sample, protocol, equipment, and result records. |
| Device interface | To be determined from interfaces supported by existing equipment | Send temperature and humidity readings and device IDs to the backend. |
| Scheduled checking module | Django management commands with scheduled tasks | Check due actions and interruptions in device data. |

The basic data flows are:

> Staff actions → Web frontend → Django backend ↔ Database
>
> Device environmental readings → Django backend checks → Dashboard displays and alerts



The proposed user workflow is illustrated below.

![SeedTrace user workflow from sample registration and standard selection to monitoring and result recording](images/user-workflow.jpeg)

*Figure 4. Proposed user workflow.*

### 5.2 Database Structure

The database will be based on the four core tables

| Table | Main Fields | Relationships |
| --- | --- | --- |
| Standard | Standard ID, name, version, applicable species, temperature requirements, and required duration | One standard can apply to multiple samples. |
| Sample | Sample ID, species or variety, client, standard ID, chamber ID, status, start time, and next action time | Foreign keys link the sample to its standard and current chamber. |
| Chamber | Chamber ID, room ID, usage status, and temperature and humidity readings | One chamber can be associated with multiple samples. |
| Result | Sample ID, germination percentage, abnormal-seedling percentage, dead-seed percentage, and evaluator | Results are associated with samples through the sample ID. |

This simplified model assumes one test and one final result record per sample. The chamber ID may be empty for samples that have not yet been assigned equipment. If later versions need multiple tests or retests for the same sample, a separate test-record table will be added.

![SeedTrace core database diagram containing Standard, Sample, Chamber, and Result](images/database-erd.png)

*Figure 5. Core database design reproduced. The simplified slide diagram omits some fields described in this specification.*

### 5.3 Dashboard Design

The dashboard follows the existing interface example. The upper section displays sample cards with IDs, species, locations, stages, and upcoming tasks. The lower section displays chamber IDs, rooms, temperature, humidity, and operating status. Staff can filter samples requiring inspection, search equipment, open details, and register new samples.

The interface will not display tray-slot counts or update times, but the backend will retain environmental reading times to support detection of connection problems. Status will be indicated through both color and text. The current webpage uses simulated data to illustrate layout and interactions. Database functions, real device connections, and automatic task processing remain proposed implementation work.

![SeedTrace dashboard showing sample progress, pending tasks, and chamber temperature and humidity](images/dashboard.png)

*Figure 6. SeedTrace dashboard mockup using simulated data.*

## 6. Anticipated Challenges

### 6.1 Compiling and Maintaining Testing Standards

Different species, testing methods, and standard versions may have different requirements. Incorrectly compiled information or outdated rules could affect task and alert accuracy. The project will first cover a small set of commonly tested species, such as corn and soybean. Laboratory personnel will review protocols before publication, and their sources and versions will be retained. Coverage will expand gradually rather than beginning with an excessively large protocol library.

### 6.2 User Adoption and Operational Burden

If registration, scanning, or confirmation requires too many steps, staff may be unwilling to use the system consistently. SeedTrace will prioritize simple forms, sample searches, and clear task prompts while retaining manual-entry options. User task evaluations will collect completion times, errors, and feedback to identify unnecessary steps and avoid excessive alerts.

### 6.3 Data Security and Project Feasibility

Client information and test results require appropriate access controls, modification records, and backups. Storage location and retention policies should be confirmed with the laboratory.

## 7. Roadmap

### 7.1 MVP and Later Features

SeedTrace's minimum viable product will include sample registration, manual protocol selection, chamber status and environmental displays, temperature alerts, scheduled-action reminders, operation confirmations, and result storage and retrieval. Basic access controls and modification histories will support data protection and traceability.

The initial version will cover a small number of approved seed-testing protocols and be verified on limited equipment. Automatic chamber recommendations will be an optional extension. Automated seedling evaluation will not be included in the current version.

### 7.2 Proposed Implementation Schedule

The project is expected to begin once laboratory permission, user participation, and device-interface information are available, and to proceed over approximately 11 weeks. The schedule below is an initial estimate and will need adjustment if real-device integration or review is delayed.

![SeedTrace development timeline](images/project-timeline.png)

*Figure 7. Proposed development timeline. *

### 7.3 Improvements and Maintenance

Future work will be tracked through GitHub Issues, with categories for software defects, protocol updates, equipment connections, interface improvements, and new features. Issues affecting data accuracy, task execution, or alert reliability will receive priority. Protocol changes will require review, and earlier versions will be retained to avoid changing the basis of existing tests.

### 7.4 Intention to Continue

This project will provide a specification for further development and discussion. A small-scale pilot could be discussed with ICIA, but no deployment or collaboration commitment has been obtained. Further implementation will depend on laboratory interest, equipment interfaces, development resources, and data-use permission. If those conditions are not yet available, synthetic data can continue to be used to refine the prototype and testing workflow.

## 8. References

<a id="ref-aosa"></a>

Association of Official Seed Analysts. (2023). *Rules for testing seeds: Volume 1. Principles and procedures*. https://analyzeseeds.com/wp-content/uploads/download-manager-files/2023-AOSA-Rules-Volume-1.pdf

<a id="ref-cfr-hard-dormant"></a>

Hard seeds; Dormant seeds, 7 C.F.R. §§ 201.57–201.57a (2026). https://www.govinfo.gov/content/pkg/CFR-2026-title7-vol3/pdf/CFR-2026-title7-vol3-sec201-57.pdf

<a id="ref-ears"></a>

Mavin, A., Wilkinson, P., Harwood, A., & Novak, M. (2009). Easy approach to requirements syntax (EARS). In *2009 17th IEEE International Requirements Engineering Conference* (pp. 317–322). IEEE. https://doi.org/10.1109/RE.2009.9

<a id="ref-usda-fsa"></a>

U.S. Department of Agriculture, Agricultural Marketing Service. (n.d.). *Federal Seed Act*. Retrieved December 10, 2026, from https://www.ams.usda.gov/rules-regulations/fsa

<a id="ref-cfr-20158"></a>

Substrata, temperature, duration of test, and certain other specific directions for testing for germination and hard seed, 7 C.F.R. § 201.58 (2026). https://www.govinfo.gov/content/pkg/CFR-2026-title7-vol3/pdf/CFR-2026-title7-vol3-sec201-58.pdf
