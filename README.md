# Cloud Pak for Data Environment Deployer (`deployer-cp4d`)

This repository serves as the authoritative collection of **IBM Technology Zone certified deployment assets** for IBM Cloud Pak for Data (CP4D) environments.

### What's Inside?
This project is an internal pipeline designed to ensure integrity and reliability for all users. The assets contained here include:
* **Versioned Deployments:** We maintain certified deployment packages for the current version and **the two previous minor releases** of Cloud Pak for Data (e.g., if the current release is 5.2.1, we maintain 5.2.1, 5.2.0, and 5.1.3).
* **Private Maintenance:** The deployment pipeline is **privately maintained** to ensure a consistent and verified experience for every deployment.

---

### How to Use This Repository

This repository is specifically for use with the **IBM Technology Zone Deployer Operator**, enabling a fully automated, end-to-end deployment of certified CP4D environments.

### The Single Point of Configuration

Our goal is simplicity for the end user. While the underlying deployment is complex, your interaction is streamlined to one configuration file:

| Component | Role | User Interaction |
| :--- | :--- | :--- |
| **`defaults.yaml`** | **Your Configuration File.** This acts as the **single point of contact** for end users, defining all environment-specific details, such as storage classes, cluster size, and more. | **Edit this file only.** |
| **CP4D Deployer Metadata (`base-cpd-x.x.x.yaml`)** | The immutable configuration file required by the Cloud Pak Deployer itself. | **Do not edit.** This is an immutable copy maintained by the team for pipeline integrity. |

This separation ensures the core metadata remains immutable while giving you a clean, simplified wrapper for environment configuration.

### Finding Your Deployment Package

All deployment assets (including the Tekton pipelines and required metadata) are organized by the specific CP4D version and configuration.

| Location | Purpose | How to Access |
| :--- | :--- | :--- |
| **`main` Branch** | Contains the **latest documentation** and common schemas. | `git checkout main` |
| **Other Branches & Tags** | Contain the **executable packages** for specific CP4D versions. | **Switch branches** or check **tags** to access the exact deployment package you need. |

-----

### Utilizing This Repository in IBM Technology Zone

To connect your deployment environment to our certified asset packages, you must configure the **Terraform overrides** provided by IBM Technology Zone.

1.  Locate the **`custom_values`** field within the Terraform overrides section of your environment configuration.
2.  Provide the following information in JSON format to specify the repository, the release tag, and the configuration file to use:

<!-- end list -->

```json
{
  "deployer": {
    "repoName": "deployer-cp4d",
    "release": "base-5.2.0",
    "parameters": "defaults.yaml"
  }
}
```

This ensures your deployment pipeline targets the correct, certified version (`base-5.2.0` in this example) from this repository and uses your customized **`defaults.yaml`** file for environment parameters.

Here is a clean and polished way to present that crucial note, highlighting the importance of using Git tags:

---

### A Note on Release Integrity

The `release` field **will only accept a Git tag**.

This is by design to ensure the **immutability** of every certified deployment package. Unlike Git branches, which can be updated at any time, a tag represents a permanent, unchanging snapshot of the code. Relying on tags guarantees that once an environment is certified and deployed, the underlying deployment assets remain consistent and tamper-proof.