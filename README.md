
# OpenShift Tekton CI/CD Pipeline – Python Application Deployment

![OpenShift](https://img.shields.io/badge/OpenShift-Container%20Platform-red?logo=redhatopenshift)
![Tekton](https://img.shields.io/badge/Tekton-CI%2FCD-blue?logo=tekton)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?logo=kubernetes)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?logo=git)
![CI/CD](https://img.shields.io/badge/DevOps-CI%2FCD-success)

## Project Overview

This project demonstrates the implementation of an automated **CI/CD pipeline using Red Hat OpenShift Pipelines (Tekton)** to build, test, and deploy a Python application.

The project involved integrating a GitHub repository with OpenShift and configuring a pipeline to automate different stages of the software delivery lifecycle.

The pipeline was designed using individual Tekton tasks, including workspace cleanup, Git Clone, Flake8 code linting, Nose unit testing, Buildah container image building, and application deployment.

A shared PersistentVolumeClaim (PVC) was configured to provide storage for the pipeline workspace, allowing the tasks to access the application source code during execution.

The project also involved troubleshooting container image availability, configuring task dependencies, resolving task execution issues, and verifying the final application deployment through OpenShift resources and application logs.

The main objective was to gain practical experience with Kubernetes-native CI/CD automation and understand how application source code can be tested, containerised, and deployed using OpenShift.

### Main Pipeline Stages

- **Workspace Cleanup:** Prepares the shared workspace before pipeline execution.
- **Git Clone:** Retrieves the application source code from the GitHub repository.
- **Code Linting:** Uses Flake8 to perform Python code quality checks.
- **Unit Testing:** Executes automated application tests using Nose.
- **Container Image Build:** Uses Buildah to build the application container image.
- **Application Deployment:** Uses OpenShift deployment resources to deploy the application.
- **Pipeline Verification:** Checks pipeline task execution and deployment status.
- **Application Runtime Verification:** Inspects Pod logs to confirm successful application startup.

---

## Project Objectives

The main objectives of this project were:

- Understand Kubernetes-native CI/CD using OpenShift Pipelines.
- Learn how Tekton Tasks and Pipelines work.
- Configure a shared pipeline workspace.
- Create and configure PersistentVolumeClaims (PVCs).
- Integrate a GitHub repository with OpenShift Pipelines.
- Configure Git Clone to retrieve application source code.
- Implement automated Python code quality checks using Flake8.
- Execute unit tests using Nose.
- Build container images using Buildah.
- Configure pipeline task dependencies and execution order.
- Automate application deployment through OpenShift.
- Troubleshoot container image availability and task execution issues.
- Verify application deployment using OpenShift resources and Pod logs.

---

## Architecture

The project follows a Kubernetes-native CI/CD architecture using Tekton within the OpenShift environment.

### CI/CD Pipeline Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[OpenShift Tekton Pipeline]

    B --> C[Workspace Cleanup]
    C --> D[Git Clone]

    D --> E[Flake8 Code Linting]
    E --> F[Nose Unit Testing]

    F --> G[Buildah Image Build]
    G --> H[Container Image]

    H --> I[OpenShift Deployment]
    I --> J[cicd-app Deployment]

    J --> K[Application Pod]
    K --> L[Application Logs]
    L --> M[SERVICE RUNNING]
```

### CI/CD Workflow

The pipeline follows this execution sequence:

1. OpenShift starts the configured Tekton pipeline.
2. The cleanup task prepares the shared workspace.
3. The Git Clone task retrieves the Python application from GitHub.
4. Flake8 performs code quality and linting checks.
5. Nose executes the application's automated unit tests.
6. Buildah builds the application container image.
7. The container image is made available for deployment.
8. The deployment task creates or updates the `cicd-app` deployment.
9. OpenShift starts the application Pod.
10. The application logs are inspected to verify successful startup.

---

## Repository Structure

The project repository contains the Python application, GitHub Actions workflow, Tekton task definitions, container configuration, and implementation evidence.

```text
ci-cd-final-project/
│
├── .github/
│   └── workflows/
│       └── workflow.yml
│
├── .tekton/
│   └── tasks.yml
│
├── service/
│   └── Application source code
│
├── Dockerfile
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── oc-pipelines-console-pvc-details.png
    ├── oc-pipelines-oc-final.png
    ├── oc-pipelines-oc-green.png
    └── oc-pipeline-application-logs
```

*Note: The repository structure above reflects the files and evidence discussed during implementation. Adjust the entries if your final repository contains additional files or different names.*

### Directory and File Description

| File / Directory | Description |
|---|---|
| `.github/workflows/` | Contains the GitHub Actions CI workflow configuration |
| `.github/workflows/workflow.yml` | Defines automated dependency installation, linting, and unit testing |
| `.tekton/` | Contains Tekton task definitions |
| `.tekton/tasks.yml` | Defines the cleanup and Nose tasks |
| `service/` | Contains the Python application source code |
| `Dockerfile` | Defines the application container image configuration |
| `requirements.txt` | Lists the Python dependencies |
| `README.md` | Documents the project and implementation |
| `screenshots/` | Contains screenshots and application logs documenting the implementation |

---

## Technologies and Tools

| Technology | Usage |
|---|---|
| Red Hat OpenShift | Kubernetes-based container platform |
| OpenShift Pipelines | CI/CD pipeline implementation |
| Tekton | Task and pipeline orchestration |
| Kubernetes | Container orchestration |
| Python 3.9 | Application runtime and task execution environment |
| Git | Source code version control |
| GitHub | Source code repository |
| GitHub Actions | Automated CI workflow |
| Flake8 | Python code linting |
| Nose | Automated unit testing |
| Buildah | Container image building |
| PersistentVolumeClaim | Shared pipeline workspace storage |
| OpenShift Deployment | Application deployment |
| YAML | Tekton task and pipeline configuration |

---

# Practical Implementation

## 1. Environment Setup

Started by preparing the OpenShift development environment and configuring the project workspace.

The initial setup involved:

- Accessing the OpenShift Developer environment.
- Working within the OpenShift project `sn-labs-malikhamza05`.
- Preparing the Tekton pipeline environment.
- Creating the required pipeline tasks.
- Connecting the GitHub repository.
- Configuring a shared workspace for the pipeline.
- Preparing persistent storage for pipeline execution.

The shared workspace was important because multiple pipeline tasks needed access to the same application source code.

## 2. Workspace and Persistent Storage Configuration

Configured a PersistentVolumeClaim (PVC) to provide storage for the Tekton pipeline workspace.

The PVC used the lab storage configuration:

- **PVC name:** `oc-lab-pvc`
- **Storage class:** `skills-network-learner`
- **Requested storage:** 1 GiB

The pipeline workspace was connected to the PVC so that different tasks could share application files during pipeline execution.

This provided practical experience with Kubernetes persistent storage and Tekton workspace configuration.

## 3. Workspace Cleanup

Created the initial `cleanup` task to prepare the shared workspace before retrieving the application source code.

The cleanup task removes existing files from the workspace so that a new pipeline execution starts with a clean working directory.

**Challenge encountered:**

The original cleanup task used the default container image:

```yaml
image: alpine:3
```

The image could not be downloaded because the lab registry required authentication credentials that were not available.

**Solution:**

Changed the cleanup task's container image to an alternative image and configured the task execution environment to perform the workspace cleanup.

The task was also configured with the required workspace path and permissions.

This helped resolve the initial image availability issue and allowed the pipeline to continue with the subsequent tasks.

## 4. Source Code Retrieval – Git Clone

Integrated the `git-clone` task to retrieve the Python application source code from GitHub.

The repository used for this project was:

```text
https://github.com/malikhamza0546/ci-cd-final-project.git
```

The Git Clone task was configured to:

- Retrieve the application source code from GitHub.
- Use the `main` branch.
- Store the cloned files in the shared pipeline workspace.
- Make the source code available to subsequent pipeline tasks.

**Challenge encountered:**

The cleanup and Git Clone tasks initially executed without the required dependency order.

**Solution:**

Configured the task execution order so that Git Clone runs after the cleanup task.

The intended sequence became:

```text
cleanup → git-clone
```

This ensured that the workspace was prepared before the repository was downloaded.

## 5. Code Quality Checks – Flake8

Integrated Flake8 to perform static code analysis on the Python application.

Flake8 was used to identify:

- Python coding style violations.
- Formatting issues.
- Unused imports.
- Potential programming errors.
- PEP 8 compliance issues.

The task was configured to access the application source code from the shared workspace.

**Challenge encountered:**

The Flake8 task initially failed because the Flake8 command was not available in its execution environment.

**Solution:**

Installed the required package inside the task execution environment using pip.

```bash
pip install flake8
```

The task was configured to execute after Git Clone.

The resulting execution sequence became:

```text
cleanup → git-clone → flake8
```

This ensured that code quality checks were performed against the retrieved application source code.

## 6. Unit Testing – Nose

Integrated the Nose testing framework to execute the Python application's automated unit tests.

Nose provides automated test discovery and execution for Python projects.

**Implementation:**

- Created the Nose task in the Tekton task configuration.
- Configured the task to access the shared pipeline workspace.
- Installed the required Python dependencies.
- Installed the Nose testing framework.
- Executed the automated test suite.
- Configured the task to run after Flake8.

The task used the Python 3.9 slim container image and installed the dependencies from `requirements.txt`.

The pipeline execution sequence became:

```text
cleanup → git-clone → flake8 → nose
```

This established the code quality and testing stages before container image building.

## 7. Container Image Building – Buildah

Integrated the Buildah task into the OpenShift pipeline to build the Python application into a container image.

Buildah is a container image building tool that can create OCI-compatible container images without requiring a Docker daemon.

**Main responsibilities:**

- Access the application source code.
- Use the application's container configuration.
- Build the application container image.
- Prepare the image for the deployment stage.

This stage connected the application testing workflow with container image creation.

## 8. Application Deployment

Configured the deployment stage to deploy the application in the OpenShift environment.

The deployment task used the OpenShift command-line interface to create or update the application Deployment.

The deployment command used during implementation was:

```bash
oc create deployment $(params.app-name) \
  --image=$(params.build-image) \
  --dry-run=client -o yaml | oc apply -f -
```

The application deployment was named:

```text
cicd-app
```

**Deployment verification:**

Executed the following command:

```bash
oc get deployment cicd-app
```

The output confirmed that the deployment had one available replica:

```text
NAME       READY   UP-TO-DATE   AVAILABLE
cicd-app   1/1     1            1
```

This confirmed that the application Deployment was running successfully in the OpenShift project.

## 9. Pipeline Execution and Verification

Executed the configured Tekton pipeline and monitored the execution of its individual tasks.

The pipeline execution was verified through the OpenShift Pipelines interface and command-line tools.

The verification involved:

- Checking the pipeline task execution status.
- Confirming that the pipeline tasks completed successfully.
- Checking the application Deployment.
- Inspecting the application Pod status.
- Accessing the application runtime logs.

The following command was used to inspect the application Pod:

```bash
oc get pods
```

The application Pod was observed in the `Running` state with all required containers ready.

The deployment logs were accessed using:

```bash
oc logs deployment/cicd-app
```

## 10. Successful Application Deployment

The final verification involved inspecting the application runtime logs.

The logs showed that Gunicorn started successfully and began listening on port `8000`.

The following output was observed:

```text
Starting gunicorn 20.1.0
Listening at: http://0.0.0.0:8000
Using worker: sync
Booting worker with pid: 2

SERVICE RUNNING
```

This confirmed that the Python application started successfully inside the deployed container.

The deployment status also showed:

```text
cicd-app   1/1   1   1
```

The successful execution demonstrated the practical implementation of the pipeline, from retrieving the source code and running automated checks to building the container image and deploying the application in OpenShift.

---

## Troubleshooting and Challenges

During implementation, several practical issues were encountered and resolved.

| Challenge | Cause | Solution |
|---|---|---|
| Alpine image download failure | Lab registry authentication requirements | Changed the cleanup task execution environment |
| Incorrect task execution order | Tasks were not initially configured with the required dependencies | Configured task dependencies |
| Flake8 command not found | Flake8 was not installed in the task environment | Installed Flake8 using pip |
| Nose command not found | Nose was not installed in the task environment | Installed Nose and project dependencies |
| Shared workspace configuration | Tasks needed access to the same application source code | Configured a pipeline workspace and PVC |
| Application deployment verification | Needed to confirm that the application was running inside OpenShift | Checked Deployment, Pod status, and application logs |

These troubleshooting activities provided practical experience in understanding container images, task execution environments, pipeline dependencies, persistent storage, and application deployment.

---

## Screenshots and Implementation Evidence

The following screenshots and log files document the practical implementation and successful execution of the project.

### 1. Persistent Workspace Storage

![PVC Details](screenshots/oc-pipelines-console-pvc-details.png)

This screenshot shows the PersistentVolumeClaim configuration used by the pipeline workspace, including the storage configuration required for shared pipeline data.

### 2. Final OpenShift Pipeline Configuration

![OpenShift Pipeline Configuration](screenshots/oc-pipelines-oc-final.png)

This screenshot shows the final OpenShift Tekton pipeline configuration, including the configured tasks for workspace cleanup, Git Clone, Flake8, Nose, Buildah, and application deployment.

### 3. Successful Pipeline Execution

![Pipeline Execution Success](screenshots/oc-pipelines-oc-green.png)

This screenshot documents the successful execution of the configured pipeline and the completion of its associated tasks.

### 4. Application Runtime Logs

The application runtime logs are saved in:

`oc-pipeline-application-logs`

The logs confirm that Gunicorn started successfully, listened on port `8000`, and displayed the `SERVICE RUNNING` message.

### Additional Implementation Evidence

| File | Description |
|---|---|
| `oc-pipelines-console-pvc-details.png` | PersistentVolumeClaim and shared workspace configuration |
| `oc-pipelines-oc-final.png` | Final OpenShift Tekton pipeline configuration |
| `oc-pipelines-oc-green.png` | Successful pipeline execution |
| `oc-pipeline-application-logs` | Application startup and runtime logs |

---

## Practical Skills Demonstrated

Through this project, I gained hands-on experience with:

- Red Hat OpenShift container platform.
- Kubernetes-native CI/CD pipelines.
- Tekton Tasks and Pipelines.
- YAML-based pipeline configuration.
- PersistentVolumeClaims and shared workspaces.
- GitHub repository integration.
- GitHub Actions CI workflow configuration.
- Python code linting using Flake8.
- Automated unit testing using Nose.
- Container image building with Buildah.
- OpenShift application deployments.
- OpenShift command-line interface (`oc`).
- Pipeline dependency management.
- Troubleshooting container image availability.
- Debugging pipeline task execution failures.
- Monitoring application Deployments and Pods.
- Inspecting application runtime logs.

## Project Significance

This project demonstrates the practical implementation of a CI/CD workflow using OpenShift Pipelines and Tekton.

It provided hands-on experience with the different stages of automated software delivery, including source code retrieval, code quality checks, unit testing, container image building, and application deployment.

By configuring individual Tekton tasks and connecting them through a pipeline, I gained a better understanding of how Kubernetes-native CI/CD tools automate application delivery.

The project also provided practical exposure to persistent storage, container image management, OpenShift deployments, and troubleshooting real pipeline execution issues.

It establishes a foundation for further learning in DevOps engineering, Kubernetes orchestration, containerisation, CI/CD automation, and continuous delivery.

---

**Author:** Muhammad Hamza  
**GitHub:** [malikhamza0546](https://github.com/malikhamza0546)

**Repository:** [ci-cd-final-project](https://github.com/malikhamza0546/ci-cd-final-project)

**Project:** OpenShift Tekton CI/CD Pipeline – Python Application Deployment
