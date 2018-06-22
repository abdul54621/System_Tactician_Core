# System_Tactician_Core

**Description:**
System_Tactician_Core is a comprehensive framework designed to manage the entire lifecycle of autonomous agents. It handles configuration management, complex data pipelines, sophisticated strategy modeling, and dynamic testing required for high-performance, autonomous decision-making systems. The core focuses on data enrichment, agent state management, and performance benchmarking.

**Features:**
*   **Agent Management:** Manages agent manifests, runtime configurations, and system registry functions for autonomous entities.
*   **Strategy Modeling:** Implements modules for statistical strategy creation (Bernoulli RBM) and humaneval evaluation processes.
*   **Data Pipelines:** Features robust systems for data retrieval, enrichment (including FMCSA enrichment), contrastive data building, and specialized data scraping capabilities (e.g., Garmin health data interfacing).
*   **System & Configuration Control:** Centralized handling of configuration files, docker orchestration, and operational runtime details.
*   **Testing & Validation:** Provides extensive testing infrastructure (e.g., RBC matrix tests, service provider tests, budget checks) to ensure the reliability and correctness of the agents and models.
*   **Networking & Infrastructure:** Implements core network clients (MCP, boto3), pattern normalization, and visualization tools for performance monitoring.

**Installation and Setup:**

This project operates via a combination of Python tooling, data workflows, and Docker container management.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/abdul54621/System_Tactician_Core.git
    cd System_Tactician_Core
    ```

2.  **Environment Setup (Dependencies):**
    While exact dependency definitions are managed within the Python modules, setting up the computational environment typically involves ensuring required Python packages are installed.
    *   Install necessary Python dependencies (usually using a `requirements.txt` or equivalent if available):
        ```bash
        # Placeholder command - exact requirements must be customized based on project install mechanisms
        pip install -r requirements.txt
        ```

3.  **Docker Setup (Optional):**
    The system leverages a Docker-based approach for reproducible environments and execution. A Docker image is provided to define the running environment:
    ```bash
    docker build -t system_tactician_core .
    # Run the container if necessary for pipeline execution
    # docker run system_tactician_core [command]
    ```

**Usage:**

The core system is orchestrated by `pipeline.py` and manages state through core configuration modules. Key operational paths include:

*   **Configuration Loading:** Utilizing `config_loader.py` and `template_loader.py` to manage system settings and agent parameters.
*   **Data Processing:** Executing the `data_pipeline.py` sequence for feature ingestion, strategy evaluation, and data enrichment.
*   **Agent Control:** Interacting with agent manifests and runtime configurations to define and monitor autonomous behaviors.
*   **Evaluation:** Running complex agent evaluations using `humaneval_evaluator.py` to assess model performance.
*   **Testing:** Running dynamic validation suites defined in the `tests/` directory to verify core logic, system interaction, and performance budgets.