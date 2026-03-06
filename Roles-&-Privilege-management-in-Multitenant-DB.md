# Introduction

In Oracle Multitenant architecture (CDB/PDB model), role and privilege management is divided into two levels:

* Container Database (CDB$ROOT)

* Pluggable Database (PDB)

This separation ensures proper security isolation between containers while allowing centralized administration.

Multitenant architecture was introduced in Oracle Database 12c.


# Types of Users in Multitenant

* There are two types of users:


# Common Users

* Created in CDB$ROOT Prefix must be C## Exist in all PDBs Can have common privileges


* Create common user (from root):

<img width="503" height="85" alt="image" src="https://github.com/user-attachments/assets/3f075f10-6237-4ec0-ae42-780732cbf049" />

* Grant privilege commonly:

<img width="459" height="129" alt="image" src="https://github.com/user-attachments/assets/d63fbf88-48de-4f0a-8a03-bd514bc54afe" />

# Local Users

* Created inside specific PDB

* Exist only in that PDB

* Do not require C## prefix

Switch to PDB:

<img width="429" height="82" alt="image" src="https://github.com/user-attachments/assets/550beacb-9a4b-4794-9b52-7bb48f2a492d" />

* Create local user:

<img width="489" height="132" alt="image" src="https://github.com/user-attachments/assets/7f6072f9-e03a-419b-b13d-dca3175ba8fc" />

* Grant privilege:

<img width="399" height="134" alt="image" src="https://github.com/user-attachments/assets/a4faf1c7-18b9-466c-9dc9-8846094e3bd5" />



# Privileges in Multitenant Database

Privileges are divided into:


* System Privileges

* Object Privileges

* System Privileges

Allow users to perform administrative actions.

Examples:

* CREATE TABLE

* CREATE USER

* ALTER SYSTEM

Grant system privilege:

<img width="399" height="134" alt="image" src="https://github.com/user-attachments/assets/8a0d8ef3-113d-4eb0-84b2-8d18bae1b6bc" />


Grant commonly (from root):


<img width="478" height="117" alt="image" src="https://github.com/user-attachments/assets/20a31985-032e-425f-be20-71b964da5ba5" />


# Object Privileges

Allow users to access specific objects.

Examples:

* SELECT

* INSERT

* UPDATE

* DELETE

Grant object privilege:






