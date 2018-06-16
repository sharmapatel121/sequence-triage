# sequence-triage

Sequence triage implements a robust logic system for managing and processing complex biological data pipelines. This system provides comprehensive functionality for parsing raw biological datasets, defining precise execution pipelines, tracking policy decisions made during processing, and managing real-time event triggers across the workflow.

## Overview

The `sequence-triage` system serves as a middleware layer that bridges raw sequence data with complex operational logic. It is designed to facilitate automated triage of biological information by defining how data should be ingested, processed, assessed against established policies, and triggered subsequent actions in a managed system.

### Core Functionality

*   **Biological Data Parsing:** Ability to parse complex biological data formats, utilizing metadata and prompt definitions to accurately extract relevant information.
*   **Execution Pipeline Definition:** Logic for defining and managing multi-step workflows (execution pipelines) required to process the sequence data, ensuring reproducible outcomes.
*   **Policy Tracking:** Sophisticated management system for tracking all policy decisions made throughout the processing lifecycle.
*   **Event Management:** Capable of managing and triggering events based on state changes or specific criteria within the execution flow.
*   **System Configuration:** Manages system configuration, agent inventory, skill prompts, and response handling necessary for advanced data processing tasks.

## Architecture

The system is built around a modular architecture, utilizing specialized modules for core logic, data handling, system integration, and execution control. Key architectural aspects include:

*   **Core Logic:** Central components (e.g., `system_abi`, `execution`, `decision_tracker`) define the fundamental rules and workflow controls.
*   **Data & Metadata:** Integration with file-based metadata (`dataset_metadata.json`, prompting resources) informs the processing path.
*   **Networking & I/O:** Modular networking components (e.g., OCI pullers, Proxy) handle external data fetching and communication.
*   **API and Events:** Defines structured interfaces for data entry, status reporting, and event management (`event`, `dir_entry`).
*   **Utility Functions:** Reusable data handling and metric calculations are implemented through utility modules (`chunking`, `metrics_module`).

## Getting Started

Due to the nature of this project, the primary setup involves compiling the Rust back-end using Cargo. This project relies on specific configuration files (e.g., `skillprompts.json`, `dataset_metadata.json`) to define the input schemas and system parameters.

### Prerequisites

*   Rust Toolchain (stable recommended)
*   Cargo

### Installation

Clone the repository and configure the project according to your environment and data resources.

```bash
git clone https://github.com/sharmapatel121/sequence-triage.git
cd sequence-triage
```

### Compilation

Compile the source code:

```bash
cargo build
```

## References and Details

For detailed implementation specifics regarding API interfaces, database trigger storage, network protocols, and feature design, please consult the underlying source files within the `src` directory.

*   **System Abstraction:** Explore `src/core/system_abi.rs` and `src/core/execution.rs` for runtime definitions.
*   **Data Interaction:** Review modules like `src/db/triggers_storage.rs` and `src/api/event.rs` for data flow mechanics.
*   **Utility Functions:** Understand data parsing techniques in `src/utils/chord_parser.rs`, `src/utils/chunked_pack.rs`, and metric tracking in `src/utils/metrics_module.rs`.