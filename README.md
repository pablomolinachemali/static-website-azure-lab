## 🎬 Watch Me Build This Lab!
(https://www.loom.com/share/a9b04e38ed054a12a67621a18bc21718)

# Lab 01 | Hosting a Static Website in Azure

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)
![Storage](https://img.shields.io/badge/Service-Blob%20Storage-0078D4)
![Level](https://img.shields.io/badge/Difficulty-Beginner-2E7D32)
![Deployment](https://img.shields.io/badge/Deployment-Azure%20Portal-555555)

## Project overview

This lab explores how to deploy a public-facing static website using Microsoft Azure Blob Storage without provisioning a virtual machine or managing a web server. Azure handles the underlying hosting infrastructure, while the developer manages the website content and resource configuration.

The project introduces managed cloud services, resource organization, object storage, HTTPS endpoints, and the security implications of exposing content to the internet.

| Project details | Configuration |
| --- | --- |
| Cloud provider | Microsoft Azure |
| Hosting model | Managed static content hosting |
| Deployment method | Azure Portal |
| Region | East US |
| Difficulty | Beginner |
| Estimated duration | 30 minutes |
| Original lab author | Jhante Charles |

## Learning objectives

- Create and organize Azure resources using a resource group.
- Provision a general-purpose v2 storage account.
- Configure static website hosting and deploy an HTML file.
- Understand the difference between management access and public website access.
- Validate the deployment, troubleshoot common issues, and remove resources responsibly.

## Architecture

```mermaid
flowchart TB
    U[Website visitor / browser]
    D[Developer workstation / VS Code]
    P[Azure Portal]
    subgraph AZ[Microsoft Azure]
        subgraph RG[Resource group - East US]
            subgraph SA[Storage account - Standard LRS]
                E[Static website HTTPS endpoint]
                subgraph W[Blob container: $web]
                    I[index.html]
                    F[404.html - optional]
                end
            end
        end
    end
    U -->|Anonymous HTTPS GET| E
    E -->|Serve requested content| I
    E -.->|Missing page| F
    D -->|Authenticated sign-in| P
    P -->|Configure storage account| SA
    P -->|Authorized file upload| I
```

The diagram represents the lab design, not an independently inspected Azure deployment. The optional error page is shown separately because it is not required for the main website.

**Request flow:** A visitor opens the static website endpoint in a browser. Azure reads the requested file from the `$web` container and returns it over HTTPS. The root URL serves `index.html` by default. Visitors do not need an Azure account to read the public content. Resource configuration and file uploads are separate, authorized operations.

## Prerequisites

- Active Azure subscription and permission to create resources and upload blobs.
- Access to the [Azure Portal](https://portal.azure.com/).
- Basic HTML familiarity and a text editor such as Visual Studio Code.
- Completion of introductory cloud modules (recommended for the mentorship lab).

## Resource configuration

The following names are reusable examples; replace `yourname` with your own identifier.

| Resource or setting | Value |
| --- | --- |
| Resource group | `rg-lab01-yourname` |
| Storage account | `stlab01yourname` |
| Region | East US |
| Account type | Standard general-purpose v2 (StorageV2) |
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |
| Website container | `$web` (automatically created) |
| Index document | `index.html` |
| Error document | `404.html` (optional) |

Storage account names must be globally unique, contain 3–24 characters, and use only lowercase letters and numbers. LRS maintains copies within a single physical location in the primary region; it does not provide geographic redundancy.

## Deployment walkthrough

### 1. Create a resource group

1. Sign in to the Azure Portal and search for **Resource groups**.
2. Select **Create** and choose your subscription.
3. Enter `rg-lab01-yourname` as the resource group name.
4. Select **East US**, then **Review + create** and **Create**.

A resource group provides a logical boundary for organizing, managing, and cleaning up related resources.

### 2. Provision the storage account

1. Search for **Storage accounts** and select **Create**.
2. Choose the resource group created in Step 1.
3. Enter a globally unique storage account name, using `stlab01yourname` as the naming pattern.
4. Select **East US**, **Standard** performance, and **Locally redundant storage (LRS)**. Use a general-purpose v2 account; if the portal asks for a preferred storage type, select Azure Blob Storage or the general-purpose option as appropriate.
5. Keep the lab publicly reachable through its website endpoint; do not enable anonymous access to ordinary blob containers unnecessarily.
6. Select **Review + create**, review the settings, and select **Create**. Open the resource after deployment completes.

### 3. Enable static website hosting

1. In the storage account, find **Static website** (typically under **Data management**; use the resource menu search if needed).
2. Set static website hosting to **Enabled**.
3. Set the index document name to `index.html`.
4. Optionally set the error document path to `404.html` if you intend to upload that file.
5. Select **Save** and copy the **Primary endpoint** displayed by Azure.

Azure creates the `$web` container automatically. The endpoint is the public website address; it is different from the regular Blob service endpoint.

### 4. Create the website content

Create an `index.html` file in VS Code using the following example. Replace `Your Name` with your own name.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Cloud Site</title>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            margin-top: 50px;
            background-color: #f0f0f0;
        }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Your Name</p>
</body>
</html>
```

Save the file with **Cmd + S** on macOS or **Ctrl + S** on Windows. Confirm it is named exactly `index.html`, contains the HTML, and is not a zero-byte file. Preview it locally before uploading.

If configuring a custom error page, also create a nonempty `404.html` file containing a helpful page-not-found message.

### 5. Upload the website files

1. Open the storage account in Azure Portal.
2. Navigate to **Containers** under **Data storage** and open `$web`.
3. Select **Upload**, browse for `index.html`, and upload it.
4. Upload `404.html` if configured.
5. Verify the file name, size, and content type (`text/html` for HTML files).

### 6. Validate the deployment

Open the copied primary endpoint in a new browser window. The expected page displays **Hello from the Cloud!**, the hosting description, and the developer's name.

For an optional command-line check, replace the placeholder with your actual endpoint:

```bash
curl -I 'https://YOUR-ACTUAL-STATIC-WEBSITE-ENDPOINT/'
```

A working root page should return HTTP `200` and an HTML content type. Use a private browser window to confirm public access without relying on an authenticated Azure Portal session.

## Validation and evidence

| Test | Expected result |
| --- | --- |
| Storage account provisioning | Resource exists in the intended resource group |
| Static website configuration | Hosting is enabled and a primary endpoint is available |
| Blob upload | `index.html` exists in `$web` and is not empty |
| Website availability | Root HTTPS URL returns HTTP 200 and displays the page |
| Anonymous access | Website loads without Azure authentication |
| Missing page (optional) | HTTP 404 and custom error content if configured |
| Resource cleanup | Dedicated lab resource group and its resources are removed |

Actual endpoint, screenshots, HTTP test output, and cleanup confirmation were not supplied with the lab documentation. The table records expected results rather than independently verified test outcomes.

<!-- Portfolio evidence: add your own screenshots to a screenshots/ folder, then uncomment and adjust these links.
![Storage account overview](screenshots/storage-account.png)
![Static website settings](screenshots/static-website-settings.png)
![Uploaded website files](screenshots/web-container.png)
![Website running in browser](screenshots/website-validation.png)
-->

## Security considerations

This lab deliberately exposes static content to the internet. Public access is a design requirement, not a reason to expose unrelated storage data.

| Security area | Consideration |
| --- | --- |
| Transport security | Use the Azure-provided HTTPS website endpoint. |
| Identity and authorization | Prefer Microsoft Entra ID and least-privilege Azure RBAC for management and upload operations. Storage Blob Data Contributor is an example data-plane upload role when scoped appropriately. |
| Public exposure | The website endpoint supports anonymous read access. Disabling ordinary anonymous blob access does not make the static website endpoint private. |
| Sensitive information | Never upload secrets, access keys, credentials, private data, or configuration files containing sensitive values to `$web`. |
| Availability | LRS is suitable for this introductory lab but does not address regional disasters. |
| Access limitations | Static website hosting alone does not provide application-level user authentication or server-side execution. |

These are security considerations and recommended practices, not claims that additional controls were deployed or tested in this lab.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| HTTP 404 / page not found | Confirm that the configured index name matches `index.html` exactly and that the file is in the root of `$web`. Names are case-sensitive. |
| Blank website or zero-byte file | Save the HTML in the editor, verify the local file size and content, then upload the corrected file and overwrite the old blob if needed. |
| Storage account name unavailable | Choose a different globally unique name, for example by adding a numeric suffix. |
| HTTP 403 / access denied | Verify the URL and storage networking settings. For upload errors, also check your data-plane permissions. Do not broadly relax security settings without identifying the cause. |
| HTML downloads or displays incorrectly | Check the file extension and blob content type; HTML files should use `text/html`. |
| Changes are not visible | Confirm the updated blob was uploaded and try a hard refresh or a private browser window. |

## Cost management and cleanup

Static website hosting has no separate enablement charge, but storage capacity, operations, and applicable data transfer can incur charges. Standard LRS is a cost-conscious lab configuration; actual charges depend on usage and subscription terms. See [Azure Blob Storage pricing](https://azure.microsoft.com/pricing/details/storage/blobs/).

When the lab is finished:

1. Open **Resource groups** and select the dedicated lab resource group.
2. Review all resources inside it. Save any evidence or files you wish to keep.
3. Select **Delete resource group**, enter its exact name to confirm, and submit the deletion.
4. Verify that deletion completes successfully.

**Warning:** Deleting a resource group deletes its contained resources. Do not delete a shared resource group or unrelated infrastructure. The website will no longer be available after its storage account is removed.

## Skills and key takeaways

- Azure resource provisioning and lifecycle management
- Object storage and managed static website hosting
- Resource naming conventions and redundancy selection
- Public HTTPS endpoints and cloud access boundaries
- Deployment validation, troubleshooting, and cost awareness

A static website does not require a dedicated virtual machine. Managed storage can serve static content directly, reducing infrastructure administration while leaving content security and access configuration as important customer responsibilities.

## Future improvements

The following are potential extensions, not part of the original lab deployment:

- Automate resource provisioning with Azure CLI, Bicep, or Terraform.
- Build a GitHub Actions deployment workflow using federated identity instead of long-lived secrets.
- Evaluate Azure Front Door and WAF for edge delivery and protection, with appropriate origin access controls.
- Explore diagnostic logging, monitoring, and budget alerts.
- Add a custom domain and evaluate Azure Static Web Apps if authentication or application features are needed.

## References and attribution

- [Static website hosting in Azure Storage — Microsoft Learn](https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website)
- [Configure a static website — Microsoft Learn](https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website-how-to)
- [Azure resource naming rules — Microsoft Learn](https://learn.microsoft.com/azure/azure-resource-manager/management/resource-name-rules)
- [Azure Storage account overview — Microsoft Learn](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
- [Azure Blob Storage pricing](https://azure.microsoft.com/pricing/details/storage/blobs/)

Original lab: **Lab 01: Hosting Your First Static Website in Azure**, authored by **Jhante Charles**. This README adapts the original exercise for a technical portfolio and adds architecture, validation, security, and operational guidance.
