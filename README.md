# 📊 Custom Machine Learning Integration for Dynamics 365 Demand Planning

## 🔍 Overview

This repository demonstrates **how to integrate custom Azure Machine Learning (Azure ML) models with Microsoft Dynamics 365 Demand Planning**. It serves as a **reference implementation** showcasing how Demand Planning can consume externally trained ML models for forecasting scenarios.

The project focuses on:

* Reading structured input data from Demand Planning
* Handling standard and custom parameters
* Producing outputs compatible with Dynamics 365 forecasting pipelines
* Deploying and executing models using **Azure ML Batch Endpoints**

> ⚠️ **Note:** This repository is intended for **learning, prototyping, and architectural reference** — not direct production deployment.

---

## 🧠 Intended Audience

* Dynamics 365 Supply Chain Consultants
* Azure Solution Architects
* Data Scientists working with enterprise ERP systems
* Developers implementing **custom ML forecasting** for Demand Planning
* Professionals with **8+ years of Dynamics / Azure experience**

---

## 🧱 Repository Contents

* 📄 **README.md** – Architecture and integration guide
* 🧠 **Scoring Script** – Azure ML-compatible inference logic
* 🐳 **Dockerfile** – Custom runtime environment
* 🎥 **Demo Videos** – End-to-end walkthroughs of setup and execution

---

## 🚀 Usage Guidance

This repository should be treated as:

* ✔️ A **reference architecture**
* ✔️ A **starting point for customization**
* ✔️ A **proof-of-concept implementation**

For production usage, additional considerations must be addressed:

* Scalability and performance tuning
* Secure secret management (Key Vault)
* Logging, monitoring, and retry mechanisms
* Cost optimization and governance
* Data validation and error handling

---

## 🔄 End-to-End Implementation Guide


### 🏗️ Azure ML Setup

#### 1️⃣ Create a Compute Cluster

```
Azure ML Studio → Compute → Compute Clusters → + New
Select appropriate VM size
```

---

#### 2️⃣ Create a Custom Environment

```
Environment → Custom Environments → + Create
Source: Docker context
Upload Dockerfile + environment YAML (ZIP)
```

---

#### 3️⃣ Create the Scoring Script

* Use the provided scoring script
* Ensure compatibility with **Azure ML batch inference**

---

#### 4️⃣ Register the Model

```
Models → + Register → From local files
Upload scoring script
```

---

#### 5️⃣ Create a Batch Endpoint

```
Endpoints → Batch Endpoints → + Create
- Select registered model
- Select environment
- Select compute cluster
```

---

#### 6️⃣ Add a Deployment

```
Endpoint → + Add Deployment
Repeat endpoint configuration
Set default deployment correctly
```

---

### 🔐 Step 1: Azure App Registration

From **Azure Portal**:

* Register a third-party application
* Assign access to:

  * Azure ML Workspace
  * Storage Account
* Generate **Client Secret** (save the *Value*, not the ID)

---

### 🔌 Step 2: Configure Demand Planning Connection

Provide the following in Dynamics 365 Demand Planning:

| Parameter            | Source                                    |
| -------------------- | ----------------------------------------- |
| Subscription ID      | Azure ML Workspace / Storage Account      |
| Resource Group       | Azure ML Workspace                        |
| Workspace Name       | Azure ML Workspace                        |
| Storage Account Name | Workspace Storage                         |
| Application ID       | Azure App Registration                    |
| Application Secret   | App Registration → Certificates & Secrets |

---

### 📈 Step 3: Use Custom ML in Forecasting

```
Operations → Forecast Profiles
→ Add Custom Step
→ Custom Action Configuration
→ Select Azure ML Batch Endpoint
```

Your custom ML model is now integrated into the Demand Planning forecast pipeline.

---

## 🧩 Architecture Highlights

* Azure ML Batch Endpoints for scalable inference
* Docker-based reproducible environments
* Seamless ERP-to-ML integration
* Enterprise-ready extensibility
* Aligned with Microsoft-recommended practices

---