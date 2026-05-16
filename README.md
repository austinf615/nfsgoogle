
<h1>Cloud File Sharing and Access Control using Google Drive</h1>
In this project, we observe the permissions behavior of files using Google Drive. <br />

<h2>Environments and Technologies Used</h2>

- Google Drive

<h2>Operating Systems Used </h2>

- macOS Tahoe 26.4.1

<h2>High-Level Steps</h2>

- Step 1: Create and Test Google Drive Document Sharing Permissions
- Step 2: Modify Public Access Levels and Validate Permission Behavior
- Step 3: Configure Folder-Level Sharing Permissions and Inheritance

<h2>Actions and Observations</h2>

---

Step 1: Create and Test Google Drive Document Sharing Permissions

---

<p>
<img width="1624" height="976" alt="GD-Add File" src="https://github.com/user-attachments/assets/4e24d43b-c4f2-491a-926e-1cc7cfc0dcec" />
</p>
<p>

- Signed into Google Drive using a gmail account and created a new document to begin testing cloud-based file sharing permissions and access behavior.

</p>
<br />

<p>
<img width="1512" height="982" alt="GD-File Default" src="https://github.com/user-attachments/assets/79791cf7-7035-4e34-b019-b29ed3bcf0bf" />
</p>
<p>

- Opened the document link in a private browser window to simulate an unauthenticated external user, confirming that the file was inaccessible by default because access was restricted to the document owner.

- Why this matters: Restricted access is the default security model, preventing unauthorized users from viewing or modifying private files.

</p>
<br />

---

## Step 2: Modify Public Access Levels and Validate Permission Behavior

---

<p>
<img width="1512" height="982" alt="GD-File Viewer" src="https://github.com/user-attachments/assets/67c768ec-7d94-433e-b9fe-e2947813af54" />
</p>
<p>

- Modified the document’s sharing settings to Anyone with the link → Viewer, granting public read-only access while preventing unauthorized modifications.

- Permission explanation: Viewer access allows users to open and read the file, but does not allow editing, commenting, or ownership changes.

</p>
<br />


<p>
<img width="1512" height="982" alt="GD-Viewer Verify" src="https://github.com/user-attachments/assets/bb49943d-50e2-476a-893d-fd8e9fc5cc85" />
</p>
<p>

- Verified in the private browser session that an external user could successfully open and view the document while remaining unable to make changes.

</p>
<br />


<p>
<img width="1512" height="982" alt="GD-Editor" src="https://github.com/user-attachments/assets/2ff8643f-c3ce-466c-8587-47f22cddee4a" />
</p>
<p>

- Updated the document’s sharing permissions from Viewer to Editor, granting public users both read and write access for collaboration testing.

- Permission explanation: Editor access allows users to modify document content, create changes, and collaborate directly within the file.

</p>
<br />


<p>
<img width="1512" height="982" alt="GD-Editor Verify" src="https://github.com/user-attachments/assets/f556093e-e28f-4a10-baf9-9b0133633975" />
</p>
<p>

- Confirmed that the external user could successfully edit the document, validating that the updated sharing permissions were functioning as expected.

</p>
<br />

---

## Step 3: Configure Folder-Level Sharing Permissions and Inheritance

---

<p>
<img width="1512" height="982" alt="GD-Folder Default" src="https://github.com/user-attachments/assets/3aa65b50-50cb-413c-90d6-544a2db0fb15" />
</p>
<p>

- Created a new Google Drive folder named Public Access to test folder-level sharing permissions and inheritance behavior. Initially, the folder remained restricted to the owner, preventing external access.

</p>
<br />


<p>
<img width="1512" height="982" alt="GD-Folder Update" src="https://github.com/user-attachments/assets/4854c5d9-b42b-4c98-985f-1cf02df3f30e" />
</p>
<p>

- Modified the folder’s sharing settings to Anyone with the link, then validated that external users could access the folder and its contents based on inherited sharing permissions.

-Why this matters: Folder-level sharing demonstrates how parent access permissions can affect contained resources, similar to permission inheritance concepts used in enterprise file-sharing environments such as Windows file shares, SharePoint, and cloud collaboration platforms.

</p>
<br />

---

## Skills Developed

### Cloud File Sharing Administration

Gained hands-on experience configuring and managing file sharing permissions within a cloud-based storage environment using Google Drive.

### Access Control Management

Configured and tested different access levels including Restricted, Viewer, and Editor, developing practical understanding of permission-based access control.

### Identity and Access Management (IAM) Fundamentals

Applied core IAM concepts including access provisioning, permission restrictions, public sharing controls, and access validation for cloud-hosted resources.

### Permission Validation and Troubleshooting

Tested file access from an unauthenticated/private browser session to validate how permission changes affected external user access.

### File and Folder Permission Inheritance

Observed how folder-level sharing permissions can affect access to contained files, developing familiarity with permission inheritance concepts commonly used in enterprise file-sharing systems.

### Cloud Collaboration Security Awareness

Developed awareness of the security implications of public sharing settings, understanding the difference between read-only access and full modification permissions.

### Cloud Productivity Platform Familiarity

Worked within a modern cloud collaboration platform, demonstrating familiarity with document sharing, access management, and cloud-based file administration workflows.

### User Access Testing

Simulated external user access scenarios to verify expected behavior for anonymous/public users under different permission configurations.

### Access Provisioning Concepts

Practiced granting and restricting access based on role and permission level, mirroring concepts used in enterprise collaboration platforms such as SharePoint, OneDrive, and Google Workspace.

### Technical Documentation

Documented cloud file sharing workflows, permission changes, access validation, and inheritance behavior using structured technical documentation and screenshots.
