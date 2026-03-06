* **In a multitenant database, Oracle separates users based on where they exist and operate. Some users work across the entire database, while others are**
**limited to a single PDB.**


 Because of this, Oracle defines two types of users:

* Common Users

* Local Users

# Common User

# What is a Common User?

A common user is a database user that exists in the CDB and all PDBs.


Once created, the user is automatically visible everywhere inside the multitenant database.


Think of a common user as a global user.

# Key Characteristics of Common Users

* Created only in CDB$ROOT

* Automatically available in all PDBs

* Also appears in future PDBs

* Username must begin with C##

* Usually created for administration purposes

* Not recommended to store application objects

* Privileges may differ between CDB and PDBs

# Creating a Common User

Make sure you are in the root container:
 
* not show plugble database only container  

<img width="526" height="206" alt="image" src="https://github.com/user-attachments/assets/ad628ec9-c26c-4ecd-9020-fb74a7d81758" />

* then create user normal without c##
<img width="758" height="210" alt="image" src="https://github.com/user-attachments/assets/a6eecaaf-fd0c-4096-b54e-45b8c7b51ee6" />

****Checking Whether a User Is Common and local user
***


* Result meaning:

1. COMMON = YES → Common user

   COMMON = NO → Local user

<img width="475" height="311" alt="image" src="https://github.com/user-attachments/assets/660355fb-7207-49f3-b3ee-92449830436a" />


# connect to cdb

<img width="725" height="233" alt="image" src="https://github.com/user-attachments/assets/b483e63c-d330-44c8-91e9-93e58d4568d7" />

* This ensures the user can connect to:


* CDB$ROOT

* All PDBs
<img width="661" height="157" alt="image" src="https://github.com/user-attachments/assets/813630cf-91dc-4a27-8de6-44b0fb8c533c" />

# Local User

# What is a Local User?

* A local user is a database user that belongs to only one PDB.


* It cannot be seen or used outside that PDB.


* Local users are typically used for applications and developers.


**Key Characteristics of Local Users**

* Created inside a PDB

* Exists only in that PDB

* Not visible in other PDBs

* Not visible in CDB$ROOT

* Does not require C## prefix

* Can access common-user objects if permissions are granted

# Creating a Local User

Step 1: Switch to the Required PDB

* ALTER SESSION SET CONTAINER = pdb1;

Step 2: Ensure PDB Is Open

* ALTER PLUGGABLE DATABASE PROD_PDB OPEN;

Step 3: Create the User

* CREATE USER ananya IDENTIFIED BY annaya ;

Step 4: Grant Login Privilege

GRANT CREATE SESSION TO ananya ;

* Verifying Local User

SELECT username, common FROM dba_users;

If COMMON = NO, the user is a local user.

 * switch to pdb 

<img width="440" height="121" alt="image" src="https://github.com/user-attachments/assets/036d0af3-56e7-46df-976a-673ed82ab694" />


* PDB Is Open


<img width="717" height="323" alt="image" src="https://github.com/user-attachments/assets/3123aedb-c7e4-4b48-a6a9-ab03ea31414f" />


* Create the User

<img width="475" height="116" alt="image" src="https://github.com/user-attachments/assets/f255237e-fc25-43b5-a1b5-954ace2d1290" />

* Grant Login Privilege

<img width="442" height="119" alt="image" src="https://github.com/user-attachments/assets/3acc1643-96f4-4d27-a6af-2cc2e43d2d42" />

* Verifying Local User

<img width="274" height="328" alt="image" src="https://github.com/user-attachments/assets/1f256096-f917-4da4-b3a2-f5d84479cb9f" />

rahul is a common user 

If COMMON = NO, the user is a local user.