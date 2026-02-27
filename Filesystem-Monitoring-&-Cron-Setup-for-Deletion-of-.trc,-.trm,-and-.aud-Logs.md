# Introduction

In Oracle environments, diagnostic and audit files are continuously generated. These include:

* trc (Trace files)

* trm (Trace metadata files)

* aud (Audit files)

# If not monitored and cleaned regularly, these files can:

* Fill up filesystem

* Cause database hang

* Stop archiver process

* Lead to production outage

Therefore, filesystem monitoring and automated cleanup using cron is a critical DBA responsibility.

# Location of Log Files

# Trace Files (.trc, .trm)

Trace files are stored under ADR (Automatic Diagnostic Repository):

ADR introduced in Oracle Database 11g

Typical location:

<img width="710" height="392" alt="image" src="https://github.com/user-attachments/assets/e199ec38-b214-47e3-a76d-0bbd6a6bf708" />

# Audit Files (.aud)

Traditional audit files location:

<img width="848" height="271" alt="image" src="https://github.com/user-attachments/assets/936a1cce-3081-46f8-9f6b-cc1af4f00791" />



# Filesystem Monitoring
# Check Filesystem Usage (Linux)

<img width="862" height="292" alt="image" src="https://github.com/user-attachments/assets/0f1a738a-f71a-4a4f-856d-80fd1cee06d1" />


To check specific mount point:

<img width="634" height="126" alt="image" src="https://github.com/user-attachments/assets/50ce7c7c-cca0-4871-8d78-f662cf19daf3" />

# Check Directory Size

<img width="417" height="107" alt="image" src="https://github.com/user-attachments/assets/85b54096-60e8-431f-b29d-df77a2ba79ff" />

Check trace directory:

<img width="781" height="70" alt="image" src="https://github.com/user-attachments/assets/fb5dec58-b343-49c3-8ab5-584d5d8e50d9" />

# Find Large Files
<img width="1170" height="116" alt="image" src="https://github.com/user-attachments/assets/d9076bfe-d212-4bd5-973c-19186038977b" />

# Cleanup Strategy

Best practice:

* Keep last 7–15 days files

* Delete older than 15 or 30 days

* Never delete active files

* Take backup before large cleanup

# Script for Deleting Old .trc, .trm, .aud Files


