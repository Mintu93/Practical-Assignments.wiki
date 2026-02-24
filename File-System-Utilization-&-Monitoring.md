# What is file system utilization?

It tells:

How much disk is used
How much disk is free

To check file system usage in Linux:

<img width="641" height="278" alt="image" src="https://github.com/user-attachments/assets/ac65d3f3-ebcb-471c-96d8-04a90a91bd54" />


# What Happens if a File System Reaches 100%?

If a file system becomes completely full:


Database cannot write new datafiles or redo logs

Archive log generation may fail (ORA-00257)

Backups may fail

Applications may hang


Database may become unresponsive

# Two possible approaches can be followed


 1 Increase disk size (requires storage team approval and takes lot of time.)

 2 Clear old / unnecessary data (immediate action)

Obsolete backups

Old trace files

Audit files

Unused logs
Installation zip files were occupying disk space in the server after successful software installation. Since these files were no longer required, they were safely removed to reclaim storage. Only removing them after i have the confirmation that those .zip file is unzipped and software is installed succesfully.

# Step 1 — Check Space Before

<img width="641" height="278" alt="image" src="https://github.com/user-attachments/assets/38f5df33-e835-4609-99f0-d5c6ad4606aa" />

# Step 2 - I find the zip file path

find /u01 -name LINUX*


# Step 3 — Check File Size


* cd /u01/app/oracle/product/19.0.0/dbhome_1/

* du -sh LINUX*.zip

* cd /u01/app/grid/product/19.0.0/grid_home/

* du -sh LINUX*.zip

# Step 4 — Remove Files

rm -f LINUX*.zip  (for linux.zip)

rm -f LINUX*.zip  (for grid.zip)


# Step 5 — Check Space again


<img width="665" height="280" alt="image" src="https://github.com/user-attachments/assets/b646eedc-5ebd-423e-8779-5d6fd1d063f7" />






