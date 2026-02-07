# **GCP Foundations, Compute, and Networking/Security**.

# Class Starts At 9:05 AM

## Module 1: Cloud Foundations & Core Tools

The goal is to establish the fundamental management and organizational principles of GCP.

### **Topic 1.1: The Interaction Toolkit (Why, What, How)**

| Agenda Item                  | Why (Purpose)                                                                               | Key Activities & Deliverables                                                                                                                    |
| :--------------------------- | :------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloud Console**            | To provide a **visual, user-friendly control plane** for monitoring and managing resources. | **Demo/Walkthrough:** Navigate the Console dashboard, locate billing and support.                                                                |
| **Cloud SDK & gcloud Shell** | To enable **scriptable, repeatable, and programmatic** interaction with the cloud.          | **Handson:** Activate and use **gcloud Shell**. Run `gcloud auth list` and `gcloud config list`.                                                 |
| **GCP Projects**             | The **fundamental billing, organizational, and security boundary** for all resources.       | **Concept:** Explain Project ID vs. Project Number. **Handson:** Create a new project via the Console (or demonstrate `gcloud projects create`). |

### **Topic 1.2: Compute Service Overview**

| Agenda Item              | Why (Purpose)                                                                     | Key Activities & Deliverables                                                                                                                                                 |
| :----------------------- | :-------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GCE vs. GAE Overview** | To understand the **Trade-off** between **Control (IaaS) and Management (PaaS)**. | **Use Case Driven:** Present two scenarios (e.g., migrating a legacy database vs. building a new mobile API) and select the appropriate tool.                                 |
| **High-Level Use Cases** | Compute Engine (IaaS) vs. App Engine (PaaS).                                      | **Discussion:** When should you **never** use App Engine (e.g., specific OS/Kernel access)? When should you **always** consider App Engine (e.g., unpredictable web traffic)? |

---

## Module 2: Core Compute Services Deep Dive

This module focuses on the practical implementation of virtual infrastructure and serverless code execution.

### **Topic 2.1: Compute Engine (The IaaS Foundation)**

| Agenda Item                | Why (Purpose)                                                         | Key Activities & Deliverables                                                                                                                                                                                               |
| :------------------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VM Instance Setup**      | To deploy a customizable server for complex or legacy workloads.      | **Handson:** Use **`gcloud compute instances create`** to deploy a VM with a startup script (e.g., installing Nginx).                                                                                                       |
| **Customizing Resources**  | To optimize **Cost and Performance** by right-sizing the environment. | **Concept:** Explain Machine Families (E2, N2, C2). **Handson:** Show flag usage: `--machine-type` and `--boot-disk-type` (e.g., `pd-balanced`).                                                                            |
| **Networking & Firewalls** | To secure the perimeter and control ingress/egress traffic.           | **Handson:** Create a **Firewall Rule** (`gcloud compute firewall-rules create`) to allow HTTP traffic (Port 80) using the target tag associated with the VM. **Verification:** Access the deployed VM via its external IP. |
| **VM Lifecycle**           | To manage costs and operational state effectively.                    | **Handson:** Demonstrate `gcloud compute instances stop`, `start`, and **delete** to show state changes and cost implications.                                                                                              |

### **Topic 2.2: App Engine (The PaaS Abstraction)**

| Agenda Item               | Why (Purpose)                                                               | Key Activities & Deliverables                                                                                                                                                                                             |
| :------------------------ | :-------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Standard vs. Flexible** | To select the right balance of **agility, cost, and control** for web apps. | **Concept:** **Standard** = Instant Scale-to-Zero (cost focus). **Flexible** = Container on VM (customization focus). **Use Case:** When a custom OS library is needed (Flexible) vs. a low-cost side project (Standard). |
| **App Engine Deployment** | To deploy an application without managing OS or infrastructure.             | **Handson:** Create simple Python files (`main.py`, `app.yaml`). Use **`gcloud app create`** and **`gcloud app deploy`**.                                                                                                 |

### **Topic 2.3: Cloud Functions (Serverless & Event-Driven)**

| Agenda Item                   | Why (Purpose)                                                                                   | Key Activities & Deliverables                                                                                                                                  |
| :---------------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Event-Driven Serverless**   | To run small, single-purpose blocks of code triggered by specific events (e.g., a file upload). | **Concept:** Explain the **FaaS (Function as a Service)** model and the key differentiator from App Engine (no server, no code running until an event occurs). |
| **Cloud Functions Use Cases** | Automation, webhooks, and data transformation pipelines.                                        | **Use Case:** Image resizing (triggered by Cloud Storage upload) or database cleanup (triggered by a Pub/Sub message).                                         |
| **Handson Demo**              | Deploying a simple HTTP function.                                                               | **Handson:** Deploy a basic function using **`gcloud functions deploy`** and test it via a browser URL.                                                        |

---

## Module 3: Networking and Security

This module shifts focus to the critical layers of infrastructure and access control.

### **Topic 3.1: Virtual Private Cloud (VPC)**

| Agenda Item                | Why (Purpose)                                                            | Key Activities & Deliverables                                                                                                                                                |
| :------------------------- | :----------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VPC Networks & Subnets** | To provide a **logically isolated, global network space** for resources. | **Concept:** Explain that a VPC is **Global**, but Subnets are **Regional**. **Use Case:** Separate Production and Development into different subnets for control.           |
| **VPC Configuration**      | To secure traffic flows between resources.                               | **Handson:** Create a Custom VPC Network and Subnet. Demonstrate how the earlier **Firewall Rules** actually sit within the VPC boundary (`gcloud compute networks create`). |
| **Routes**                 | To direct traffic between subnets or to the internet.                    | **Concept:** Explain how the default route handles internet access and how custom routes can steer traffic to specialized network appliances (e.g., VPN gateways).           |

### **Topic 3.2: Security and IAM**

| Agenda Item                 | Why (Purpose)                                                              | Key Activities & Deliverables                                                                                                                                                                    |
| :-------------------------- | :------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GCP Security Principles** | To implement the **Principle of Least Privilege** across the organization. | **Concept:** Define the core components: **Who** (Member), **Can Do What** (Role), **On Which Resource** (Policy).                                                                               |
| **Roles and Permissions**   | To control access to services and resources granularly.                    | **Concept:** Explain the hierarchy: **Primitive $\rightarrow$ Predefined $\rightarrow$ Custom**. Emphasize the dangers of the _Owner_ role.                                                      |
| **Creating IAM Policies**   | To grant and revoke access for users and service accounts.                 | **Handson:** Use the Console to grant a user the **Compute Instance Admin (v1)** role on the Project. Demonstrate `gcloud projects get-iam-policy` and `gcloud projects add-iam-policy-binding`. |
