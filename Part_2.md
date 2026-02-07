## ⚡ Cloud Functions (Functions as a Service - FaaS)

### **Why: Purpose of Event-Driven Serverless Computing**

In traditional computing, a server (VM or container) is always running, costing money even when idle. **Serverless computing** eliminates this wasted expense and operational overhead.

**Cloud Functions** embody this by implementing an **event-driven architecture (EDA)**: your code is only executed **in direct response to an event**. You focus only on the code; Google Cloud manages the servers, scaling, and maintenance.

- **Key Benefit:** **Pay-per-execution.** You pay only for the compute time your function uses (down to the millisecond), and it scales instantly from zero to thousands of instances.

### **What: Technical Definition**

| Concept            | Technical Definition                                                                                                                                                                                                  |
| :----------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Event**          | An activity or a change in state that happens within your cloud environment (e.g., a file is uploaded to Cloud Storage, a message arrives in Pub/Sub, or an HTTP request is received).                                |
| **Trigger**        | A declaration that specifies the minimum conditions necessary to run a function. It links the function to a specific event source (e.g., "Run this function whenever a new object is created in `my-source-bucket`"). |
| **Cloud Function** | A single-purpose, self-contained piece of code written in one of the supported runtimes (Node.js, Python, Go, etc.) that runs only when invoked by a trigger.                                                         |

### **Use Cases for Cloud Functions**

| Use Case                        | Why (Reason-Based Learning)                                                                                                                                                                                                                     |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data Processing/ETL**         | **Need to react immediately to data uploads.** A user uploads a raw image to Cloud Storage. A function is _triggered by the upload event_ to compress, watermark, or resize the image and save the processed version back to storage.           |
| **Real-time Stream Processing** | **Need to process every message immediately.** A log line or IoT sensor reading is published to a Pub/Sub topic. A function _triggered by the Pub/Sub message_ transforms the data and inserts it into a database (like Firestore or BigQuery). |
| **Webhooks/APIs**               | **Need a simple, instantly scalable endpoint.** A third-party service (like GitHub or Stripe) sends a webhook notification. An **HTTP-triggered function** processes the request payload without requiring a VM or a full application server.   |

### **How: Practical Steps using gcloud Shell**

This command deploys a simple HTTP-triggered function written in Python that returns "Hello, World\!".

```bash
# 1. Define variables (Function Name and Entry Point)
FUNCTION_NAME="hello-world-func"
ENTRY_POINT="hello_http" # The name of the function in your code to execute

# 2. Deploy the function
gcloud functions deploy $FUNCTION_NAME \
    --runtime python311 \
    --trigger-http \
    --entry-point $ENTRY_POINT \
    --allow-unauthenticated \
    --region us-central1

# 3. Get the URL to test the function
gcloud functions describe $FUNCTION_NAME --format='value(httpsTrigger.url)'
```

---

## 🔒 Virtual Private Cloud (VPC)

### **Why: Understanding VPC Networks and Subnets**

The **VPC Network** is the **virtual datacenter** for your GCP resources. It provides global connectivity and security isolation. VPC is IaaS networking—it gives you full control over IP addressing, routing, and firewall rules.

- **VPC Network:** A global, logically isolated network space. Resources in different regions can communicate using internal (private) IP addresses.
- **Subnet:** A **regional** segment of the VPC network, defining a range of **private IP addresses** (CIDR block) available to the VMs and resources deployed in that specific region.

### **What: Key VPC Components**

| Component          | Technical Definition                                                                                                                                                                                                                             |
| :----------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Firewall Rules** | A **global** resource that allows or denies traffic to and from your VM instances based on protocol, port, source/destination IP, and network tags. By default, VPCs deny all ingress (inbound) traffic and allow all egress (outbound) traffic. |
| **Routes**         | A **global** resource defining the paths that traffic takes from an instance to other destinations. Includes system-generated routes (like the default internet gateway route for `0.0.0.0/0`) and custom static routes.                         |

### **How: Configuring Firewalls and Routes**

#### **1. Creating a Custom VPC Network (Console)**

- **Go to:** VPC Networks $\rightarrow$ Create VPC Network.
- **Select:** **Custom mode** (to define your own subnets).
- **Add Subnet:** Specify a region (e.g., `us-central1`) and an IPv4 range (e.g., `10.10.0.0/24`).

#### **2. Configuring a Firewall Rule (gcloud Shell)**

**Use Case:** Allowing external SSH access (Port 22) to any VM with the network tag `allow-ssh`.

```bash
# Define your VPC network name
VPC_NETWORK_NAME="my-custom-vpc"

# Create a rule to allow SSH (TCP 22) ingress from anywhere (0.0.0.0/0)
gcloud compute firewall-rules create allow-ssh-ingress \
    --network=$VPC_NETWORK_NAME \
    --action=ALLOW \
    --rules=tcp:22 \
    --source-ranges=0.0.0.0/0 \
    --target-tags=allow-ssh \
    --description="Allow inbound SSH from the internet to instances tagged 'allow-ssh'"
```

#### **3. Reviewing Routes (gcloud Shell)**

- **Why:** To ensure your network traffic can reach the internet (`0.0.0.0/0`) and other subnets.

<!-- end list -->

```bash
# List all routes in your VPC network
gcloud compute routes list --filter="network=$VPC_NETWORK_NAME"
```

---

## 🔑 Security and IAM (Identity and Access Management)

### **Why: Principles of GCP Security**

Cloud security is a **shared responsibility**. GCP handles the **Security of the Cloud** (e.g., hardware, global network), while you manage the **Security in the Cloud** (e.g., VM OS patches, firewall rules, and **IAM**).

The foundation of security governance is the **Principle of Least Privilege**: **Granting only the minimum permissions necessary** for a user or service to perform their job.

### **What: Roles and Permissions**

| Component             | Technical Definition                                                                                                           | Key Relationship                            |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------ |
| **Member (Identity)** | The "who"—can be a Google Account (user), a Google Group, or a **Service Account** (an identity used by an application or VM). | **Who** is accessing the resource.          |
| **Permission**        | The atomic unit of access control (e.g., `compute.instances.start`, `storage.objects.create`).                                 | **What** action can be taken.               |
| **Role**              | A named collection of permissions. You grant roles to members.                                                                 | The collection of **what** a member can do. |
| **Policy**            | The entire set of rules attached to a resource (Project, Folder, Bucket), mapping Members to Roles.                            | The final **rule** for access.              |

### **Types of Roles**

1.  **Basic Roles:** (`roles/owner`, `roles/editor`, `roles/viewer`). **Highly permissive** and should be avoided in production environments as they violate the principle of least privilege.
2.  **Predefined Roles:** Managed by Google, providing granular access for specific services (e.g., `roles/compute.instanceAdmin`). **Recommended approach.**
3.  **Custom Roles:** User-defined, tailored collections of specific permissions for highly specialized workflows.

### **How: Creating and Managing Roles and Permissions**

#### **1. Granting a Predefined Role (gcloud Shell)**

**Use Case:** Giving a user read-only access to Cloud Storage Buckets.

```bash
# Grant the Storage Object Viewer role to a specific user email on the project
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="user:janedoe@example.com" \
    --role="roles/storage.objectViewer"
```

#### **2. Creating a Custom Role (gcloud Shell)**

**Use Case:** Creating a custom role for a "DevOps Monitor" that can only _view_ BigQuery data and _list_ Compute Engine VMs.

1.  **Define the role in a YAML file (`devops-monitor-role.yaml`):**

    ```yaml
    # devops-monitor-role.yaml
    title: "DevOps Monitor Role"
    description: "Read-only access for DevOps Monitoring Tools"
    stage: "GA"
    includedPermissions:
      - bigquery.datasets.get
      - bigquery.tables.list
      - compute.instances.list
      - compute.zones.list
    ```

2.  **Create the Custom Role in the project:**

    ```bash
    gcloud iam roles create customDevOpsMonitor \
        --project=$PROJECT_ID \
        --file=devops-monitor-role.yaml
    ```

3.  **Grant the Custom Role:**

    ```bash
    gcloud projects add-iam-policy-binding $PROJECT_ID \
        --member="serviceAccount:monitor-sa@$PROJECT_ID.iam.gserviceaccount.com" \
        --role="projects/$PROJECT_ID/roles/customDevOpsMonitor"
    ```
