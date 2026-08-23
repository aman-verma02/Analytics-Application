### Chapter Overview: Snowflake Free Trial Edition & Self Registration
This hands-on tutorial is **Chapter 2 of a 25-chapter curriculum** designed to teach the fundamentals of Snowflake. 

This chapter covers:
* Registering for a **30-day, \$400 free trial** of Snowflake.
* Understanding cloud providers (AWS, Azure, GCP) and region selection.
* Navigating pricing models across Snowflake editions and storage types.
* Virtual Private Snowflake (VPS) edition limitations.
* Creating the first system admin user and completing a walkthrough of the **legacy web interface** to validate the instance.

---

### Part 1: Visual Pricing & Features Matrix Walkthrough
Before starting registration, the video walks through the **Snowflake Pricing & Feature Matrix web pages**.

#### **The Snowflake Edition Matrix Page (Visual & Spoken Details):**
* **The Interface:** Shows columns outlining features supported in each edition.
* **Standard Edition:** Provides a strong balance between a rich feature set, standard level of support, and cost.
* **Enterprise Edition:** Adds premium features not available in Standard, including **90 days of Time Travel**, **multi-cluster virtual warehouses**, and **materialized views**.
* **Business Critical Edition:** Includes even higher-tier features such as failover/fallback capabilities and enhanced database-level security and data protection.

#### **The Interactive Pricing Page (Visual & Spoken Details):**
* **The Interface:** An interactive web page with toggle buttons for selecting a cloud platform, region, and edition.
* **Cloud Platforms:** Toggles between **Amazon Web Services (AWS)**, **Microsoft Azure**, and **Google Cloud Platform (GCP)**.
* **Region Selection:** Dropdown menus reveal a list of supported regions. **AWS offers the largest select group (approximately 19 regions)**, followed by Azure, while Google Cloud has the fewest region options.
* **VPS Limitation:** Toggling platforms reveals that **Virtual Private Snowflake (VPS)** is only available under AWS; it cannot be provisioned on Azure or GCP.
* **Pricing Metrics (Example: US East Region):**
  * **Compute Costs (per Credit):** **Standard** is priced at **\$2**, **Enterprise** is **\$3**, and **Business Critical** is **\$4**.
  * **Platform Choice Cost Neutrality:** Toggling between AWS and Azure (e.g., East US 2) does not change these per-credit rates or storage rates, meaning the cloud platform choice does not impact credit/storage costs. Choosing a platform depends solely on region requirements for your business.
  * **Storage Costs (per Terabyte):**
    * **On-demand storage** costs **\$40/TB**.
    * **Capacity storage** (pre-paying upfront) costs **\$23/TB**.
    * *Insight:* Choosing capacity storage upfront saves **\$17/TB** over on-demand billing.

---

### Part 2: Step-by-Step Self-Registration Process
The video demonstrates the actual registration flow.

* **Step 1 (User Information Screen):** The host clicks the **"Start for Free"** button. The form requires First Name, Last Name, Email, and Company Information. 
* **Step 2 (Edition Selection Screen):** Shows three large selection blocks for Standard, Enterprise, and Business Critical. The host selects **Enterprise** to ensure all multi-clustering and time travel features are unlocked for the course.
* **Step 3 (Cloud & Region Selection Screen):** Shows logo blocks for AWS, Azure, and GCP. The host clicks **AWS** and selects **US East (Northern Virginia)** from the region dropdown. After accepting the terms, they click **"Get Started"**.
* **Step 4 (Activation Email Screen):** Shows a standard email inbox with a congratulations email from Snowflake. The host clicks the prominent **"Activate"** button inside the email.
* **Step 5 (User Credentials Screen):** Prompts the user to set up a username and password. The host enters `"admin"` as the username. This creates the first user, which is granted administrative roles by default.

---

### Part 3: Walkthrough of the Legacy Web Interface
Upon log-in, Snowflake displays a "getting started" worksheets pop-up, which can be dismissed. The host guides the viewer through the primary areas of the Web UI:

#### **1. Right-Hand Profile & Context Dropdown (Visual & Details):**
* Displays the active **Organization Name** (e.g., `PUGMXP`), **Edition** (`Enterprise`), **Cloud Provider** (`AWS`), and **Region** (`US East`).
* *Note:* Prior to late 2020, this information was hidden, and users had to run SQL commands (like `current_region()`) to find out where their instance was hosted.
* **Role-Switching Menu:** Clicking the profile dropdown shows five default system roles: `ACCOUNTADMIN`, `SYSADMIN`, `SECURITYADMIN`, `USERADMIN`, and `PUBLIC`. By default, the first user is logged in as a `SYSADMIN`.
* **User Preferences:** Allows the user to configure settings, including **enabling Multi-Factor Authentication (MFA)**. 
  * *Security Rule:* MFA is supported across all Snowflake editions but must be activated individually by each user from their account preferences; an administrator cannot force-enable it for another user's account.

#### **2. Main Navigation Tabs (Top Bar Visuals):**
* **Databases Tab:** Lists all active databases. By default, a new instance comes with three pre-loaded databases: `DEMO_DB`, `UTIL_DB`, and `SNOWFLAKE_SAMPLE_DATA`.
* **Shares Tab:** Handles data sharing. 
  * To view shared objects, the user must first switch their active role to **ACCOUNTADMIN**.
  * **Outbound Shares:** Empty, as no local data has been shared with outside accounts.
  * **Inbound Shares:** Displays two read-only database shares provided directly by Snowflake: `ACCOUNT_USAGE` and `SAMPLE_DATA`.
* **Marketplace Tab:** Allows browsing and purchasing external datasets.
* **Warehouses Tab:** Used for managing and scaling virtual warehouses (compute resources).
  * **Enterprise Edition Validation:** Creating a new warehouse displays fields for **Maximum Clusters**, **Minimum Clusters**, and **Scaling Policy** (Multi-cluster settings). If these options are missing and only Name, Size, and Auto Suspend are shown, the account was misconfigured as Standard Edition.
* **Worksheets Tab:** The primary screen for writing SQL queries.
  * Features a **"+" icon** to open multiple tabs/worksheets.
  * Shows context dropdowns at the top right to dynamically set or modify the active Role, Warehouse, Database, and Schema.
  * Features a **"Resume"** button next to the warehouse setting to quickly spin up a suspended virtual warehouse directly from the worksheet.
* **Help Tab:** Features links to documentation and the **Downloads panel**, where users can download various client connectors (Python, Go, Spark, ODBC/JDBC, etc.).

---

### Important SaaS Platform Disclaimer
Because Snowflake is a Software as a Service (SaaS) platform, features, bug fixes, and visual layouts are updated on a weekly basis. The host includes a visual of a Snowflake weekly release note and cautions that some UI options, menus, or features shown in the video may have shifted, upgraded, or become obsolete over time, recommending that viewers refer to the latest Snowflake documentation.

---

🗂️ Since we’ve mapped out the entire registration process and the Legacy Web UI tabs, I can create a set of digital flashcards to help you quickly memorize the core differences between Standard, Enterprise, and Business Critical editions before you dive into the next chapter on architecture. Let me know if you would like me to generate those!