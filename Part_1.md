## ☁️ Introduction to Google Cloud Compute Services

The first step in using Google Cloud Platform (GCP) is understanding the foundational tools you'll use to interact with it and the fundamental concept of a **Project**.

### **I. Core Interaction Tools**

| Tool              | Why (Purpose)                                                                                                                                           | What (Technical Definition)                                                                                                                                              | How (Practical Steps/Notes)                                                                                                                                                     |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Cloud Console** | To get a **visual, user-friendly interface** for managing all cloud resources, especially for beginners, monitoring, and quick tasks.                   | A **web-based GUI** that provides a unified, graphical interface to manage your GCP resources.                                                                           | Access via a web browser: `https://console.cloud.google.com/`. It's the **easiest starting point**.                                                                             |
| **Cloud SDK**     | To **install the necessary tools** on your local machine to interact with GCP from your terminal/command line.                                          | A **set of tools, libraries, and utilities** for interacting with Google Cloud services, primarily containing the `gcloud` command-line tool.                            | **Installation:** Download and install the Cloud SDK installer for your OS (Windows, macOS, Linux).                                                                             |
| **gcloud Shell**  | To get an **immediate, pre-configured terminal environment** without needing to install the Cloud SDK locally, useful for quick, in-console operations. | A **browser-based shell environment** that comes pre-loaded with the Google Cloud SDK and other utilities. It runs on a small Compute Engine instance behind the scenes. | **Access:** Click the **`>`\_** icon (Activate Cloud Shell) in the top-right corner of the Cloud Console. **Handy for quick commands** or when you don't have your own machine. |

### **II. Introduction to Projects**

- **Why (Purpose):** A **Project** is the **fundamental billing, resource, and permission boundary** in GCP. Everything you create (VMs, databases, networks) must belong to one project. It provides isolation and organization.
- **What (Technical Definition):** A container that holds all your Google Cloud resources. It has a **Project Name** (display name), a globally unique **Project ID** (used in `gcloud` commands), and a **Project Number**.
- **How (Practical Steps):**
  - **Google Cloud Console:**
    1.  Go to the **Project selector** dropdown at the top of the console.
    2.  Click **"New Project"**.
    3.  Enter a **Project Name** and select an **Organization/Billing Account**.
    4.  Click **"Create"**.
  - **gcloud Shell (Once activated):**

<!-- end list -->

```bash
# Set your desired Project ID (must be globally unique)
PROJECT_ID="your-unique-project-id-001"

# Create the project
gcloud projects create $PROJECT_ID --name="My First Cloud Project"
```

---

## 💻 Overview of Compute Engine and App Engine

When you need to run code, GCP offers many services, but the two foundational ones for running application logic are **Compute Engine** and **App Engine**.

### **I. Compute Service Comparison**

| Service                  | Why (Purpose)                                                                                                                            | What (Technical Definition)                                                                                                                     | Key Use Cases                                                                                                                                                        |
| :----------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Compute Engine (GCE)** | **Maximum control** over the operating system, machine configuration, and network. It's the "Infrastructure as a Service" (IaaS) option. | Provides **Virtual Machines (VMs)** running on Google's infrastructure. You manage the OS, software installation, and updates.                  | **Lift-and-shift migrations**, running **legacy applications**, custom networking/OS needs, hosting **Docker containers** without a managed orchestrator.            |
| **App Engine (GAE)**     | **Focus entirely on code** and not on infrastructure management. It's the **serverless-leaning "Platform as a Service" (PaaS)** option.  | A fully **managed platform** that automatically handles scaling, load balancing, and infrastructure provisioning for web applications and APIs. | **Web applications, APIs, Mobile backends**, microservices where rapid deployment and scaling are key, and **modern web frameworks** (Django, Spring Boot, Node.js). |

---

## 🧠 Hands-on: Compute Engine (Virtual Machines)

**Goal:** Create a simple web server using a Compute Engine VM.

### **I. Setting up a VM Instance**

#### **Why:** A VM is the most flexible way to host an application when you need OS-level access and control.

#### **How (Practical Steps):**

1.  **gcloud Shell:** Use the following command to create a basic Debian-based VM. We're adding a **startup script** to install a web server (Nginx) and open the firewall.

<!-- end list -->

```bash
# 1. Define variables (Optional but good practice)
VM_NAME="my-web-server-vm"
ZONE="us-central1-a"
NETWORK="default"
MACHINE_TYPE="e2-micro"

# 2. Create the VM with a startup script to install Nginx
gcloud compute instances create $VM_NAME \
    --zone=$ZONE \
    --machine-type=$MACHINE_TYPE \
    --network=$NETWORK \
    --image-family="debian-11" \
    --image-project="debian-cloud" \
    --tags="http-server" \
    --metadata startup-script="#! /bin/bash
        apt-get update
        apt-get install -y nginx
        echo '<h1>Hello from Compute Engine!</h1>' > /var/www/html/index.nginx-debian.html
        service nginx start"
```

### **II. Networking and Firewall Rules Configuration**

#### **Why:** By default, Google Cloud blocks all incoming traffic to VMs for security. We need to explicitly allow traffic on port 80 (HTTP) so users can access our web server.

#### **How (Practical Steps):**

1.  **Check Firewall Status (gcloud Shell):** First, check if the necessary rule for the `http-server` tag already exists.

<!-- end list -->

```bash
# List all existing firewall rules
gcloud compute firewall-rules list --filter="targetTags=http-server"
```

2.  **Create Firewall Rule (if needed):** If the rule doesn't exist, create it. _Note: The first step used the tag `http-server`, which often triggers an automatic rule creation, but here's how to do it manually._

<!-- end list -->

```bash
# Allow HTTP traffic on port 80 to any instance with the 'http-server' tag
gcloud compute firewall-rules create allow-http-80 \
    --allow tcp:80 \
    --source-ranges 0.0.0.0/0 \
    --target-tags http-server \
    --description "Allow incoming HTTP on port 80"
```

3.  **Verify Access:** Find your VM's public IP address, then paste it into a web browser.

<!-- end list -->

```bash
# Get the external IP address of your VM
gcloud compute instances describe $VM_NAME --zone=$ZONE --format='get(networkInterfaces[0].accessConfigs[0].natIP)'
```

- **Verification Step:** Open a web browser and navigate to the IP address outputted above. You should see the "Hello from Compute Engine\!" message.

### **III. Customizing Machine Types and Disk Options**

#### **Why:** We need to right-size our compute resources and storage for cost and performance. A small API needs an **`e2-micro`**, while a database server needs a beefier machine type (e.g., **`n2-standard-4`**) and potentially a **fast SSD disk**.

#### **How (Practical Steps/Concepts):**

- **Machine Types:**
  - **E2 (E2-micro, E2-standard):** General-purpose, cost-effective (our example uses this).
  - **N2/C2:** High-performance for demanding workloads.
  - **A2:** GPU-optimized for ML/AI.
- **Disk Options:**
  - **Standard Persistent Disk:** Lowest cost, good for long-term storage, boot disks.
  - **Balanced Persistent Disk:** Good blend of cost and performance (recommended for most uses).
  - **SSD Persistent Disk:** Highest performance, lowest latency (good for databases/high-I/O apps).

<!-- end list -->

```bash
# Example: Creating a new high-performance VM
VM_NAME_HIGH="high-perf-vm"
ZONE="us-central1-a"

gcloud compute instances create $VM_NAME_HIGH \
    --zone=$ZONE \
    --machine-type="n2-standard-4" \
    --boot-disk-type="pd-ssd" \
    --image-family="debian-11" \
    --image-project="debian-cloud"
```

### **IV. Lifecycle of a VM**

#### **Why:** Understanding the VM's states helps in troubleshooting and cost management. You pay for **RUNNING** and **STOPPED** VMs, but not **TERMINATED** ones (though you still pay for the persistent disk attached to a stopped VM).

#### **How (Practical Steps):**

| State                    | Action                                                    | gcloud Command                                          | Cost Impact                                                                                    |
| :----------------------- | :-------------------------------------------------------- | :------------------------------------------------------ | :--------------------------------------------------------------------------------------------- |
| **Running**              | Default state, active, serving traffic.                   | N/A                                                     | Full hourly compute charge.                                                                    |
| **Stopping/Stopped**     | Shut down the operating system.                           | `gcloud compute instances stop $VM_NAME --zone=$ZONE`   | **You stop paying for the compute resources (vCPUs/RAM), but still pay for the disk storage.** |
| **Deleting/Terminating** | Permanently remove the VM and its disk (unless detached). | `gcloud compute instances delete $VM_NAME --zone=$ZONE` | **Stops all charges** related to the VM and its disk (if deleted).                             |

---

## 🚀 App Engine (PaaS)

### **Why:** Use App Engine when you want to **focus 100% on your application code** and let GCP handle the infrastructure, scaling, patching, and load balancing automatically.

### **Standard vs. Flexible Environments**

| Feature             | App Engine **Standard** Environment (The "Original PaaS")                                                  | App Engine **Flexible** Environment (The "Container PaaS")                                                                 |
| :------------------ | :--------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Isolation**       | Sandbox environment (highly restrictive).                                                                  | Runs inside a custom Docker container on a Compute Engine VM.                                                              |
| **Scaling**         | **Instant scale to zero** (zero instances when idle) and near-instant scaling up. **Very cost-effective.** | Takes longer to scale up/down. **Cannot scale to zero** (min 1 instance).                                                  |
| **Custom Runtimes** | Limited to specific runtimes (Python 3, Node.js, Java, etc.).                                              | **Any language** supported by Docker. Full customizability.                                                                |
| **OS Access**       | **No SSH/OS access.** Fully managed.                                                                       | **Yes, SSH access** to the underlying VM/container.                                                                        |
| **Use Case**        | Simple web apps, low-cost APIs, applications that must scale to zero for cost savings.                     | Applications needing custom OS packages, background processing, vendor-specific dependencies, or unique language runtimes. |

### **Hand-on Preparation (Next Steps):**

For App Engine, the hands-on involves creating an `app.yaml` file and deploying a simple app. We will cover that in the next session after the necessary project-level services are enabled.

## 🚀 App Engine (PaaS)

App Engine is the primary **Platform as a Service (PaaS)** offering on Google Cloud. It's designed to simplify application deployment by abstracting away the infrastructure.

### **I. Core Concepts: Standard vs. Flexible Environment**

| Concept                 | Why (Purpose)                                                                                                                                                        | What (Technical Definition)                                                                                                                                                            |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **App Engine Standard** | **Maximize cost savings and rapid scaling** for web applications with predictable, supported runtimes. Ideal for APIs and web apps with bursty traffic.              | A fully sandboxed, highly optimized serverless environment. It runs your code in a managed instance environment with **near-instant scale-to-zero** capability.                        |
| **App Engine Flexible** | **Gain customizability and OS-level control** while still leveraging the managed deployment model of PaaS. Required for custom dependencies or non-native languages. | Runs your application inside a **Docker container on a Compute Engine VM**. It provides SSH access and custom runtimes but **cannot scale to zero** (minimum one instance is running). |

---

## 🛠️ Hands-on: App Engine Deployment (Standard Environment)

**Use Case:** Deploying a simple, cost-effective Python web API that requires zero infrastructure management and can handle significant scaling.

### **I. Setup: Creating the Application**

Before deploying, you must create the App Engine application in your current GCP project and specify a region.

#### **How (Practical Steps):**

1.  **Enable App Engine API (if not done):**

    ```bash
    # Run this in gcloud Shell
    gcloud services enable appengine.googleapis.com
    ```

2.  **Create App Engine Application:**

    - **Why:** This command creates the top-level App Engine resource in your project, defining its location. An App Engine application can only be created once per project.

    <!-- end list -->

    ```bash
    # Choose a region close to your users (e.g., us-central)
    gcloud app create --region=us-central
    ```

3.  **Create Sample Files:** Navigate to a new directory and create the following files for a simple Python web app.

    - **`main.py`** (The Application Code)

      ```python
      # main.py
      from flask import Flask
      app = Flask(__name__)

      @app.route('/')
      def hello_world():
          return 'Hello from App Engine Standard (Python)!'

      if __name__ == '__main__':
          # This is used when running locally
          app.run(host='127.0.0.1', port=8080, debug=True)
      ```

    - **`app.yaml`** (The Configuration File)

      - **Why:** This file tells App Engine how to run your code (runtime, entrypoint, environment). This is the key to PaaS—you define _how_ it runs, not _where_ it runs.

      <!-- end list -->

      ```yaml
      # app.yaml
      runtime: python311
      # Specifies the entry point for the application
      entrypoint: gunicorn -b :$PORT main:app
      ```

    - **`requirements.txt`** (Dependencies)

      ```
      # requirements.txt
      Flask
      gunicorn
      ```

### **II. Deployment and Management**

#### **Why:** Deployment is a single command. App Engine handles the entire process: containerization, deployment, load balancing, and instance management.

#### **How (Practical Steps):**

1.  **Deploy the Application:**

    - **Note:** Run this command from the directory containing `main.py`, `app.yaml`, and `requirements.txt`.

    <!-- end list -->

    ```bash
    gcloud app deploy
    ```

    - _Follow the prompts to confirm the service and version deployment._

2.  **Access the Application:**

    - **Why:** After deployment, you need the unique URL to test the app.

    <!-- end list -->

    ```bash
    gcloud app browse
    ```

    - _This command will open the application's URL in your web browser (e.g., `https://[PROJECT-ID].uc.r.appspot.com`)._

3.  **Version and Traffic Management:**

    - **Why:** App Engine inherently supports deploying new versions without downtime, allowing for easy A/B testing or gradual traffic rollout.

    <!-- end list -->

    ```bash
    # List all versions deployed for your 'default' service
    gcloud app versions list

    # Example: Splitting 50% of traffic to a new version (replace [NEW_VERSION_ID])
    gcloud app services set-traffic default --splits [NEW_VERSION_ID]=0.5 --split-by cookie
    ```

---

## 🔄 App Engine: Lifecycle Management

| Operation           | Why (Purpose)                                                                                    | Console Steps                                                                                             | gcloud Shell Command                                                                                                                           |
| :------------------ | :----------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stop Billing**    | To halt costs for an entire application (all services/versions) without deleting the app itself. | **Console:** Go to **App Engine Settings** $\rightarrow$ **Disable application**.                         | **No direct `gcloud` command to _disable_ the application**; use the console. For individual versions: `gcloud app versions stop [VERSION_ID]` |
| **Update/Redeploy** | To roll out a change to your code.                                                               | **Console:** Upload new files via the Versions page.                                                      | `gcloud app deploy` (This deploys a new version ID by default).                                                                                |
| **Cleanup**         | To permanently remove a specific version or the entire application.                              | **Console:** **App Engine $\rightarrow$ Versions** $\rightarrow$ Select version $\rightarrow$ **Delete**. | `gcloud app versions delete [VERSION_ID]`                                                                                                      |

---

This content covers the core concepts, the reason for the Standard vs. Flexible split, and a concrete hands-on exercise for deployment and version management.

**Would you like to continue with the next module, likely focusing on Cloud Storage or Networking in GCP?**
