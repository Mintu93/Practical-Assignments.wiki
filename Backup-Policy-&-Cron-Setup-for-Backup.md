# Introduction

Backup is one of the most critical responsibilities of a DBA. A proper backup policy ensures:

* Data protection

* Disaster recovery readiness

* Business continuity

* Compliance requirements

In Oracle environments, backups are typically performed using Recovery Manager (RMAN), which provides block-level backup and recovery.

* Backup Policy Concept

* A Backup Policy defines:

# Backup type

* Backup frequency

* Retention period

* Storage location

* Recovery objectives

# Types of Backups

* Full Database Backup

Backs up entire database including:

* Datafiles

* Control file

* SPFILE


Command to take backup and connect to rman tool:


<img width="790" height="211" alt="image" src="https://github.com/user-attachments/assets/fcb4886b-b0c5-4422-8f38-e26c09a876e1" />



* FULL BACKUP RMAN TOOL

<img width="1276" height="578" alt="image" src="https://github.com/user-attachments/assets/eea902b0-f6fe-4728-8e1f-33f482215c02" />


# DATAFILE BACKUP 

* First we will check what number my data file has

<img width="537" height="219" alt="image" src="https://github.com/user-attachments/assets/f841d637-ad05-4f1e-982e-f2a487a8c657" />


 * Now we will take backup from the number

* 1 +DATA/PROD/system01.dbf
* 3 +DATA/PROD/sysaux01.dbf
* 4 +DATA/PROD/undotbs01.dbf
* 7 +DATA/PROD/users01.dbf

<img width="1251" height="496" alt="image" src="https://github.com/user-attachments/assets/560df93a-47fe-43ae-a3f7-9c7ce9b5b313" />



# Incremental Backup

Backs up only changed blocks since last backup.

# Level 0 (Base Backup)

<img width="706" height="263" alt="image" src="https://github.com/user-attachments/assets/14b8008e-8c81-4758-8150-3251dbd00bef" />


# Level 1 (Changed Blocks)


<img width="713" height="266" alt="image" src="https://github.com/user-attachments/assets/3e91abeb-f1ed-4e52-a853-287070cbb2fc" />


# Archive Log Backup

* Required in ARCHIVELOG mode.

* First, we'll check the archived log.

<img width="635" height="202" alt="image" src="https://github.com/user-attachments/assets/873a6901-7299-4e3f-8b6a-e397ad98ae24" />


* Backup archive logs:

<img width="1245" height="473" alt="image" src="https://github.com/user-attachments/assets/9c320e8c-9992-440c-afb2-a940ea97f7a5" />


# Controlfile & SPFILE Backup

<img width="1286" height="363" alt="image" src="https://github.com/user-attachments/assets/d53954d2-518e-4610-8107-f2b52cd998fd" />



<img width="1268" height="380" alt="image" src="https://github.com/user-attachments/assets/25017047-3f1d-4cbf-9d65-634a31a65261" />


* Enable autobackup:


<img width="617" height="168" alt="image" src="https://github.com/user-attachments/assets/0931cbc7-c73a-4f95-b5a9-18d5aace8e36" />


* disseble autobackup:


<img width="616" height="200" alt="image" src="https://github.com/user-attachments/assets/7763ed67-a93b-4eb5-9002-7ed76c7f3b1c" />


# Configure Retention Policy of 7 days 


<img width="680" height="168" alt="image" src="https://github.com/user-attachments/assets/2131b135-4f94-43b6-a27f-0920d5a7a346" />


#  reConfigure dundancy policy


<img width="653" height="204" alt="image" src="https://github.com/user-attachments/assets/b108348d-0561-43fd-b8ee-45eb3c863746" />



# Delete Obsolete Backups


<img width="1238" height="534" alt="image" src="https://github.com/user-attachments/assets/5b639772-0ed7-4f22-8ce9-3e8a4797e3b1" />


# Configure Backup Format

# Backup Shell Script Creation




