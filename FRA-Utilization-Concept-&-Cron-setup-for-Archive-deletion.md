 #  1 FRA Utilization Concept

Fast Recovery Area (FRA) is a storage location (filesystem or ASM) used by Oracle to store:
> Archived Redo Logs
> RMAN Backups
> Controlfile Autobackups
 2 In ASM environment, FRA is usually assigned to a diskgroup (e.g., +FRA or +DATA)
# 2 How Oracle Knows Where FRA Is?

# +ASM


<img width="647" height="150" alt="image" src="https://github.com/user-attachments/assets/e7ba4652-42eb-430d-ac04-ab9650c0a1f5" />


# SINGLE DATABASE: 

<img width="811" height="168" alt="image" src="https://github.com/user-attachments/assets/8d8bf987-1088-4dd0-8d8f-20c5e7bb41c8" />


# 3 How to Check FRA Utilization

Step 1: Check Alert Log


As a DBA, first place to check is the alert log to understand:

Why it failed (space exhausted)

Step 2: Check FRA Usage


# Using v$recovery_file_dest and v$flash_recovery_area_usage.


# v$recovery_file_dest

# SINGLE DATABASE 

<img width="838" height="308" alt="image" src="https://github.com/user-attachments/assets/c4e08dc6-4ad4-41f2-9462-7723830a00be" />


 # +ASM


<img width="1057" height="249" alt="image" src="https://github.com/user-attachments/assets/8ee0d0c9-173e-4912-8325-f60ceb73d265" />



#  v$flash_recovery_area_usage.

SINGLE DATABASE

<img width="892" height="416" alt="image" src="https://github.com/user-attachments/assets/3234845c-6213-4901-9e04-2ca2f2b06b60" />


# +ASM


<img width="933" height="412" alt="image" src="https://github.com/user-attachments/assets/98d57086-0312-4d80-925a-a67369b04ef5" />


# This tells:

 * Which file type is using most space

 * How much can be reclaimed

#  * Step 3: Free Space Using RMAN

 This deletes old archive logs safely 7 day


<img width="1041" height="661" alt="image" src="https://github.com/user-attachments/assets/821df37a-93c8-4c1c-b153-ebec48b1794b" />


Step 4: Re-check FRA Usage

* before FRA usages 

<img width="1005" height="346" alt="image" src="https://github.com/user-attachments/assets/23d678f3-c35b-4487-91bc-f9e2ef2a2d41" />


* after FRA useges


<img width="909" height="422" alt="image" src="https://github.com/user-attachments/assets/ab42afd8-d3bc-486b-906d-966c2cfc30b8" />


* Run those SQL queries again to confirm space is freed.

* Other Possible DBA Actions

* Increase archive destination size

* Add new disk to ASM diskgroup (via Storage team)




