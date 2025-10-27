# Permissions

Assigned to files or other objects that users might wish to access

Determine which accounts are allowed to access particular resource and which level of access each account is granted

Example: 
* Permission to read, write, or delete a file 
* Permission to send a print job to a printer

<img width="303" height="366" alt="image" src="https://github.com/user-attachments/assets/1788e790-1c1a-466a-9545-463e5007d57a" />

## Share vs. File Permissions

File permissions:
* Always checked whenever a file on an NTFS volume is accessed
* Regardless from where the user accesses a resource
* on the same system Or  from a remote system

Share permissions:
* Checked only when a file is accessed across a MS share 
* * Remote connection using the Server Message Block (SMB) protocol
* Not checked when a request is made from an account that is logged on interactively
* “Apply to the entire share”
* “share permissions cannot grant a higher level of access than the active NTFS permission. It can only be used to further restrict the NTFS permission.”
* https://www.tenfold-security.com/en/ntfs-permissions-and-share-permissions-whats-the-difference/#:~:text=NTFS%20permissions%20govern%20access%20to,is%20made%20via%20the%20network.


## File Permissions

<img width="676" height="418" alt="image" src="https://github.com/user-attachments/assets/ad1fcb54-2ebf-4ee3-8863-d1a19fa6b8a0" />

## Share Permissions

Govern who has access to shared resources over a network
* Remote access

<img width="382" height="380" alt="image" src="https://github.com/user-attachments/assets/65fc88cc-f3ed-499e-90a1-5847cf994624" />

## Share vs. File Permissions

<img width="677" height="357" alt="image" src="https://github.com/user-attachments/assets/7281657c-e9b7-447c-9137-99d880e72154" />

Example 1: 
* In a scenario where the sharing permission is configured to file1 as "Read" and the NTFS permission is established as "Full Control," the user will be limited to "Read" access to the file. This is due to the more restrictive share permission preventing "Full Control" access through the network.

Example 2: 
* In a scenario where the sharing permission is configured to file1 as "Full Control" and the NTFS permission is specified as "Read," the user's access to the file will be confined to "Read" only. Despite the share permission allowing complete access, the NTFS permission limits it to read-only access.

## Standard Permission Types

NTFS permissions
* Full Control
* Modify
* Read & Execute
* List Folder Contents
* Read
* Write
* Special permissions


Share Permissions
* Full Access
* Modify
* Read

## Permissions

“permission inheritance means that access rights propagate from parent to child objects”

<img width="567" height="387" alt="image" src="https://github.com/user-attachments/assets/2ab48bda-7f2e-474a-a804-dc5670d9d3c5" />










