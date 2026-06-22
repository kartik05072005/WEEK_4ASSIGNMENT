# Azure Cloud Fundamentals and Data Pipeline Implementation using ADF

## Task 1: Explore Azure Portal

### Objective

Create a Resource Group.

### Work Done

* Logged in to Azure Portal.
* Created Resource Group **RG-ADF-Assignment**.

### Deliverable

* Screenshot of Resource Group.

---

## Task 2: Storage Setup

### Objective

Create Storage Account and upload dataset.

### Work Done

* Created Storage Account **kartikstorage2026**.
* Created Blob Containers:

  * source-data
  * destination-data
* Uploaded **Superstore_Clean.csv** to source-data container.

### Deliverable

* Screenshot of Storage Account.
* Screenshot of Containers.
* Screenshot of Uploaded Dataset.

---

## Task 3: Azure Data Factory Setup

### Objective

Create Azure Data Factory and connect it with Storage Account.

### Work Done

* Created Azure Data Factory **adfkartik2026**.
* Created Linked Service for Azure Blob Storage.
* Verified successful connection.

### Deliverable

* Screenshot of Azure Data Factory.
* Screenshot of Linked Service configuration.

---

## Task 4: Dataset Creation

### Objective

Create Source and Destination datasets.

### Work Done

* Created **DS_Source_CSV** dataset.
* Created **DS_Destination_CSV** dataset.
* Configured source and destination file paths.

### Deliverable

* Screenshot of Source Dataset.
* Screenshot of Destination Dataset.

---

## Task 5: Copy Data Pipeline

### Objective

Copy data from source container to destination container.

### Work Done

* Created pipeline **PL_CopyData**.
* Added Copy Data activity.
* Connected source and destination datasets.
* Validated and published the pipeline.

### Deliverable

* Screenshot of Pipeline Design.
* Screenshot of Successful Pipeline Run.

---

## Task 6: Get Metadata Activity

### Objective

Retrieve metadata of the copied file.

### Work Done

* Created MetadataPipeline.
* Added Get Metadata activity.
* Configured dataset and metadata fields.
* Executed pipeline successfully.

### Deliverable

* Screenshot of Get Metadata activity.
* Screenshot of Successful Metadata Pipeline Run.

---

## Task 7: Access Control (IAM)

### Objective

Assign required permissions.

### Work Done

* Assigned Data Factory Contributor role.
* Assigned Storage Blob Data Contributor role.

### Deliverable

* Screenshot of IAM Role Assignments.

---

## Result

Successfully implemented an end-to-end Azure Data Pipeline using Azure Blob Storage and Azure Data Factory. The dataset was copied successfully and metadata was retrieved using the Get Metadata activity.
