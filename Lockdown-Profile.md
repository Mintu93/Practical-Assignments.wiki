# Introduction to Lockdown Profile

* **Lockdown Profile ek security profile hota hai jo PDB (Pluggable Database) me kuch operations ko disable ya restrict karta hai.**

In Oracle Multitenant Architecture (CDB/PDB), security and control over Pluggable Databases (PDBs) is extremely important.

A Lockdown Profile is a security mechanism introduced in Oracle 12c (especially enhanced in 12.2 and later versions like 19c) that allows administrators to restrict certain operations within a PDB.

It is mainly used in:

* Cloud environments

* Database-as-a-Service (DBaaS)

* Multi-tenant hosting environments

Lockdown Profiles help control what a PDB can or cannot do inside a shared Container Database (CDB).

# Creating a Lockdown Profile

A Lockdown Profile must be created in the CDB$ROOT container by a common user (typically SYS).

First, switch to root container:

 check the container database:

<img width="355" height="157" alt="image" src="https://github.com/user-attachments/assets/841e67cb-4ffc-4a83-a471-24dd1a38761b" />


# Create Lockdown Profile

<img width="465" height="116" alt="image" src="https://github.com/user-attachments/assets/a08a9e77-a7b1-4f21-a9d0-7df0c9a2b565" />

This creates an empty lockdown profile named secure_profile.

# Adding Restrictions to Lockdown Profile

After creating the profile, restrictions must be defined.

# Restricting SQL Statements

**ALTER SYSTEM DISABLE **

<img width="870" height="125" alt="image" src="https://github.com/user-attachments/assets/936f5f06-d346-4625-8f1f-5a525fc2c633" />

**To disable multiple statements:**

<img width="1052" height="101" alt="image" src="https://github.com/user-attachments/assets/51ab550b-3d8a-4785-8ea1-2af95e61803a" />


# Restricting Features

* To disable external file access block (UTL_FILE)

<img width="776" height="126" alt="image" src="https://github.com/user-attachments/assets/c01f4ae1-0309-4ce6-8ab5-142dbbfa7fbf" />

* email sending block (UTL_SMTP)

<img width="752" height="117" alt="image" src="https://github.com/user-attachments/assets/33b8e2ac-1884-4d40-ad1f-a16d226322db" />

# Viewing Lockdown Profiles

<img width="841" height="322" alt="image" src="https://github.com/user-attachments/assets/32434fab-607f-433a-acfc-b2b8b22998fe" />


# Applying Lockdown Profile to a PDB

* pahle PDB me switch karna hoga 

   must switch to PDB first 

   **Switch to the target PDB**

<img width="483" height="126" alt="image" src="https://github.com/user-attachments/assets/cfb9f0c0-9e9a-4370-879b-2d52ce33dc20" />

This activates the lockdown profile for that PDB.

* fir profile apply karna hoga

<img width="553" height="131" alt="image" src="https://github.com/user-attachments/assets/b2eba4ce-0824-46ba-884a-bb970474c785" />

# lockdown profile check kare 

<img width="812" height="143" alt="image" src="https://github.com/user-attachments/assets/6f9c8881-a75e-4e4e-ba6f-13f5091eef33" />

ek aur comand hai 
select * from dba_lockdown_profiles;

# lockdown profile drop  ya reset karne ke liye comad:
 
* sabse pahle main bat ki hamko CDB$ROOT SE delete karna hoga 

* pdb_01 me alter karne se nahi hoga 


<img width="464" height="118" alt="image" src="https://github.com/user-attachments/assets/6fd9a327-63d0-4839-8051-f8a37187d1ad" />



<img width="341" height="145" alt="image" src="https://github.com/user-attachments/assets/3f02d91c-b108-44a9-805a-28fa3dce747d" />

* ab ham drop ya reset ka comad chala  sakte hai 

<img width="477" height="112" alt="image" src="https://github.com/user-attachments/assets/824168b5-63bd-460d-90f0-1b91438bddf3" />

# lockdown profile check kare lockdown laga hai ki nahi 

<img width="824" height="97" alt="image" src="https://github.com/user-attachments/assets/ad3a47ca-2bbe-4d2c-90e0-31faf9319c87" />

# Profile vs Lockdown Profile 

*  **Profile**                              *  **Lockdown Profile**

 * User password control                 * Feature restriction

* Login attempts                        * System command restriction

* Resource limits                      *  PDB securit


