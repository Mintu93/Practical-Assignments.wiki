# Introduction to Multitenant Architecture

* Multitenant Architecture में CDB (Container Database) और PDB (Pluggable Database) का concept Oracle Database में use होता है। इसमें एक CDB के अंदर कई PDBs होते हैं।
***


* cdb = main  container database
* pdb = cdb ke ander alag alag database bana sakte hai


 # in this architecture

* A Container Database (CDB) contains:

* Root container (CDB$ROOT)

* Seed database (PDB$SEED)

* One or more Pluggable Databases (PDBs)


# Multitenant architecture improves:

* Resource utilization

* Manageability

* Consolidation

* Fast provisioning 


# Container Database (CDB)

# What is CDB?

A Container Database (CDB) is the main database that contains:

* System metadata

* Oracle background processes

* Shared memory structures (SGA)

* Data dictionary at root level

* All PDBs

The CDB acts as the primary database instance.


# CDB$ROOT

CDB$ROOT is the root container of the CDB.


It stores:

* Oracle system metadata

* Common users

* Shared data dictionary information

* System-level configurations

DBA operations such as patching, user creation (common users), and parameter changes are usually performed at the root level.

# Pluggable Database (PDB)

# What is PDB?

A Pluggable Database (PDB) is a portable database that contains:

* User data

* Application objects

* Local users

* Local tablespaces

Each PDB behaves like a separate database but shares:


* Memory (SGA)

* Background processes

* Oracle binaries

PDBs reduce resource usage compared to multiple standalone databases.


# PDB$SEED

PDB$SEED is a template database.

It is:

* Read-only

* Used to create new PDBs

* Automatically created during CDB creation

It cannot be modified directly.


# Connection Process in Multitenant Database

# Connecting to CDB

When connecting to the CDB:


* User connects to CDB$ROOT container.

* Common users (like SYS, SYSTEM) exist here.

* System-level administration is performed here.


# Connection can be:

* Local (OS authentication)

* Remote (using service name)

**ager mujhe cdb se connection karna hai to sabse pahle ham check karnge ki root me hai ki nai** 

# CDB se connetion 

<img width="369" height="116" alt="image" src="https://github.com/user-attachments/assets/08abc9e2-6a8b-4c0d-9325-126df2289f02" />

# 1.  PDB se connetion 

 * first check availble PDB

<img width="705" height="150" alt="image" src="https://github.com/user-attachments/assets/1f0a0543-e079-4815-b053-f7be3f1b76e8" />

* switch to target PDB

alter session set container=pdb_01;

<img width="511" height="111" alt="image" src="https://github.com/user-attachments/assets/b057b1f7-71bd-4fd3-a226-5a91ea1f2be9" />

* again try to check:

<img width="730" height="239" alt="image" src="https://github.com/user-attachments/assets/effd4a41-f7ee-406e-a08b-81cbff9bb89f" />


*** ab ham PDB database me work kar sakte hai** 


# 2. Startup Process in Multitenant Database

* जब database start होता है तो CDB पहले start होता है फिर PDB open होते हैं।

**startup karne se** 

* Instance start होगा

* CDB open होगा

* लेकिन PDB automatically open नहीं होते (unless save state)

<img width="716" height="154" alt="image" src="https://github.com/user-attachments/assets/13a127e7-9233-416e-9bdf-33aff526b189" />


<img width="518" height="158" alt="image" src="https://github.com/user-attachments/assets/64767d9c-568f-48f9-be5b-ce82f5239eb9" />


# Check PDB Status

<img width="439" height="179" alt="image" src="https://github.com/user-attachments/assets/9ae67a1b-f09c-41aa-94cd-80dea2a3ce1f" />

**Possible status**:

* MOUNTED

* READ WRITE

* READ ONLY

 * to Open PDB

* ager pdb mount hai to apen karna hoga 

<img width="469" height="126" alt="image" src="https://github.com/user-attachments/assets/a8d58b68-4d05-45a4-9dec-69127dddbe6c" />

* this pdb open 

<img width="474" height="179" alt="image" src="https://github.com/user-attachments/assets/aed71a7d-2ad6-4a4f-80d1-0d470c07e965" />


* all pluggble database ke liye  all open karna hoga 

* ager ham chahe to pdb open auto ho sakta hai 
* this command 
 ALTER PLUGGABLE DATABASE PDB_01 SAVE STATE;

Isse next startup par PDB automatically open ho jayega.


# first save state and database down:

<img width="512" height="207" alt="image" src="https://github.com/user-attachments/assets/f80c5881-8dfd-4dbe-89f7-767c8139134e" />

# database open and check the pdb is save if not or yes 



<img width="540" height="374" alt="image" src="https://github.com/user-attachments/assets/0e333c31-7ac8-400f-86f9-d0137d080d33" />


# 3.Shutdown Process in Multitenant Database

Shutdown bhi CDB level aur PDB level par ho sakta hai।


# Shutdown PDB

* Single PDB close:

<img width="471" height="119" alt="image" src="https://github.com/user-attachments/assets/512c4a2d-f60a-4c58-955d-802977a3f964" />


* PDB_01 is down and mount mode is down singnal

<img width="453" height="188" alt="image" src="https://github.com/user-attachments/assets/bfc78781-7466-49ef-bf75-29861b9b503c" />



* All PDB close:

<img width="469" height="115" alt="image" src="https://github.com/user-attachments/assets/4771a5f2-8269-4e51-8b87-7bae3494a2e7" />



# Shutdown CDB

Pehle PDB close honge, fir CDB shutdown hota hai

<img width="255" height="56" alt="image" src="https://github.com/user-attachments/assets/44619fb8-6aef-4c77-a036-232810934bbc" />


# Shutdown modes:

1️⃣ NORMAL

2️⃣ IMMEDIATE

3️⃣ TRANSACTIONAL

4️⃣ ABORT



* View                                        Use
* V$DATABASE                                1. | CDB status
* V$PDBS                                    1. | PDB status
* DBA_PDBS                                  1. |  PDB information






