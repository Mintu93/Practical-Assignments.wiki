# 1 ASM Theory

Oracle ASM (Automatic Storage Management) is Oracle’s recommended storage management solution.
Earlier, databases were stored in traditional file systems like:

# 2 ASM is:

Oracle-managed
Fully supported by Oracle
Performance optimized
Shared-storage ready (for RAC)
It automatically:

Distributes data
Balances I/O
Handles mirroring (if configured)
Rebalances data when disks are added/dropped
What is an Instance?

An Instance = Memory (SGA) + Background Processes.

Single Instance DB:

1 instance
1 database
1 control file set
1 redo log set
RAC:

Multiple instances
Same database
Shared storage
Same datafiles
Same redo log structure (thread based)
In RAC:

SID1

SID2

SID3

All using same shared storage (ASM).

What is ASM Instance?
ASM itself runs as a separate instance.

It has:

Its own SID → +ASM
Its own SGA
Its own background processes
Its own SPFILE
Its own alert log

# 3 Switch to grid user
<img width="726" height="92" alt="image" src="https://github.com/user-attachments/assets/23c306bd-43f2-49b4-a29a-b2545f979f23" />

# ASM parameters:

<img width="839" height="131" alt="image" src="https://github.com/user-attachments/assets/78257649-9942-4d13-8d4b-b01801c91bbe" />


# check the used and free FRA and DATA :
# comand
SELECT name, state, type,
ROUND(total_mb/1024,2) AS size_gb
ROUND(free_mb/1024,2) AS free_gb,
ROUND((total_mb-free_mb)/total_mb*100,2) AS used_percent
FROM v$asm_diskgroup;
<img width="953" height="108" alt="image" src="https://github.com/user-attachments/assets/f70934d3-7f34-4ee9-afa0-e5bf001ff69f" />
# or this a comand os front 

<img width="1532" height="122" alt="image" src="https://github.com/user-attachments/assets/af5df891-d709-4934-b310-2cabd9c2bb5d" />

# FRA Monitoring
 .Check FRA usage

SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb
FROM v$recovery_file_dest;



<img width="624" height="87" alt="image" src="https://github.com/user-attachments/assets/ee488911-0343-4b83-ab2f-c78be3049441" />

# If FRA gets full:

Archiver stops
Database hangs
Backups fail

# We can clean using:(rman target/)


<img width="934" height="571" alt="image" src="https://github.com/user-attachments/assets/cbc87581-2d4a-4fbb-acff-7acad536aded" />

# re check FRA size 

before 


<img width="704" height="98" alt="image" src="https://github.com/user-attachments/assets/f28f5d38-1fec-493c-b683-973e8372e361" />


after 

<img width="663" height="239" alt="image" src="https://github.com/user-attachments/assets/e9edbd08-5e0d-4e58-b5fd-5aa08cb0f889" />


# ASM Power Limit
Power limit helps to reduce the time while adding and dropping of disk. Power limit controls speed of rebalancing.

Higher power:

Faster disk addition/drop
More CPU usage
Best practice: Power limit ≤ CPU cores

No downtime required.

Disk Redundancy, Disk Addition & Rebalancing

What is Rebalancing?

Rebalancing is ASM’s internal mechanism to distribute data evenly across disks.

Example:

# We have:

Disk1 → 15GB

It becomes 90% full.

# We add Disk2 → 15GB.

ASM automatically redistributes data:

Disk1 → 45%


Disk2 → 45%


This is called Rebalancing.

Unlike tablespace datafiles: Adding a new datafile does NOT redistribute old data.

ASM does automatic redistribution.

Best Practice When Dropping Disk
Never directly drop a disk if full.

Correct approach:

# Add a new disk

Let rebalancing complete
Drop old disk
This prevents data loss.

Types of Redundancy
External Redundancy
No mirroring
Only one copy of data
High risk of data corruption
Storage handles redundancy
Normal Redundancy
Two copies of data
Safer than External
Balanced approach
High Redundancy
Three copies of data
Highest safety
and the Highest storage cost
Flex Redundancy
Available in newer versions. ASM internally decides mirroring based on file type priority.

# How Data is Distributed Suppose:

Disk1 → 15GB

Disk2 → 15GB

Disk3 → 15GB

ASM stripes and distributes data uniformly.


# If Disk1 fails:


In Normal redundancy, Disk2 has mirror.
In High redundancy, two copies exist.
Disk Addition Process

# Check disk

<img width="784" height="269" alt="image" src="https://github.com/user-attachments/assets/456140f0-39e1-4fe8-8351-ddb361ab33dd" />

Create ASM disk:

oracleasm createdisk DATA /dev/vdb1

Add disk:

ALTER DISKGROUP DATA ADD DISK 'ORCL:DATA2';

ASM automatically rebalances.

Disk Drop

ALTER DISKGROUP DATA DROP DISK DATA1;

Force drop:

ALTER DISKGROUP DATA DROP DISK DATA1 FORCE;

Mount & Dismount

Mount:


ALTER DISKGROUP DATA MOUNT;

Dismount:

ALTER DISKGROUP DATA DISMOUNT;

Mount all:


ALTER DISKGROUP ALL MOUNT;

Shutdown Best Practice

For Standalone (Oracle Restart):


Stop ASM:


shutdown immediate;

Stop HAS:


crsctl stop has

To disable auto-start:


crsctl disable has











