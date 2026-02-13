

 # 1. Prerequisites

# 1 Prerequisites 2. Configure Oracle ASM 3. Install Grid Software 4. Configure ASM Diskgroups 5. Install Oracle Software 6. DBCA Create Database on ASM


# Root user-

Install the below packages,


<img width="958" height="27" alt="image" src="https://github.com/user-attachments/assets/c45f4742-a69f-4f43-8a53-68dc37daf108" />

<img width="925" height="27" alt="image" src="https://github.com/user-attachments/assets/bcaed0b9-de7c-40d4-99dd-b7f4b52335e4" />

<img width="1005" height="30" alt="image" src="https://github.com/user-attachments/assets/6fa33729-9105-4a2b-b4ad-aae6a9a24b1e" />

 Add below OS groups

<img width="1001" height="68" alt="image" src="https://github.com/user-attachments/assets/67a9b84c-e86d-4f14-8c49-4df97b5e3f6b" />


# Add asmdba as secondary group to Oracle user

<img width="906" height="22" alt="image" src="https://github.com/user-attachments/assets/101f9933-746e-400f-b89b-720c6163cd0b" />


# Create Grid User

<img width="1132" height="32" alt="image" src="https://github.com/user-attachments/assets/f7062d6a-3ee0-4e02-9da6-7dff156597e0" />

Change the password for Oracle and Grid user


<img width="1015" height="290" alt="image" src="https://github.com/user-attachments/assets/eae0fe58-07ca-416f-a2cf-1f2b36c73a34" />


# Create the Directories for Oracle Database installation


<img width="1118" height="75" alt="image" src="https://github.com/user-attachments/assets/23ccdd77-5e22-4c63-a047-cd0b9f681ea8" />




# Create the Directories for Oracle Grid installation


<img width="1060" height="98" alt="image" src="https://github.com/user-attachments/assets/b666aaa9-f9d6-46bb-93b6-bd55a2127251" />





# Configure Oracle ASM

<img width="1088" height="385" alt="image" src="https://github.com/user-attachments/assets/2dfddb7f-ed2f-47c6-882a-b274f700c9d0" />


# Load / initiate Oracle ASM



<img width="1007" height="162" alt="image" src="https://github.com/user-attachments/assets/c4666135-e8a2-4322-909f-2ae2fec16849" />


# Add 50GB Harddisk


<img width="1052" height="222" alt="image" src="https://github.com/user-attachments/assets/261aaccf-28f3-4aa6-97aa-35f7517fe19f" />




# Start virtual machine and login as root user to format the newly added disk


<img width="1268" height="765" alt="image" src="https://github.com/user-attachments/assets/d8d760ce-9e0d-46c5-9424-d1c6edaf3571" />




# In the above output the/dev/sdb is not yet formatted. Let's create 2 partitions on sdb



<img width="1133" height="262" alt="image" src="https://github.com/user-attachments/assets/eb5c220d-92f0-418e-9d3e-bda582774e55" />



<img width="1243" height="768" alt="image" src="https://github.com/user-attachments/assets/c1b0d86d-ca1c-4458-91eb-3cadc718b536" />\



<img width="1133" height="262" alt="image" src="https://github.com/user-attachments/assets/53af7ec6-4eb0-4fd1-921e-1258a82d9c1b" />



# Create separate ASM Disk for each partition



<img width="1010" height="286" alt="image" src="https://github.com/user-attachments/assets/047cc80b-0e40-4fe7-b774-1f531e84b980" />


# check pertiton 


<img width="1158" height="202" alt="image" src="https://github.com/user-attachments/assets/6d1e5581-fd64-4ba3-9905-906e9e929293" />



# Install Grid Software

# From Grid user,

<img width="1035" height="31" alt="image" src="https://github.com/user-attachments/assets/181ae7ac-7d0a-49e5-8334-b8f09ff366c8" />

<img width="1161" height="86" alt="image" src="https://github.com/user-attachments/assets/f82c46e7-7bc7-40a2-9da5-184beadbacd4" />

<img width="1062" height="32" alt="image" src="https://github.com/user-attachments/assets/9a01e490-cf7b-4faa-b6cd-a1038e738231" />



<img width="1237" height="523" alt="image" src="https://github.com/user-attachments/assets/5b26c1d8-3004-49cb-9839-c1964badcc42" />


# Save and close vi editor. Execute the bash profile and check the environment variables

<img width="1157" height="180" alt="image" src="https://github.com/user-attachments/assets/4e175e74-6655-47bb-acb9-9aed2446a8a4" />



# From Root user,

<img width="1228" height="342" alt="image" src="https://github.com/user-attachments/assets/8951ec77-5920-47d8-a563-1ce020d435ed" />


# Unzip 19c grid software under grid home


<img width="1320" height="68" alt="image" src="https://github.com/user-attachments/assets/13c23adb-4570-48d7-8c31-827f3b163b8e" />


<img width="1122" height="36" alt="image" src="https://github.com/user-attachments/assets/1e402a1d-b551-45dc-8959-39b146a84d8c" />


# From Grid user,


# tart the gridSetup.sh which will install grid software

<img width="1137" height="111" alt="image" src="https://github.com/user-attachments/assets/52cf1060-d676-4b17-bbbc-a0a0601ecf98" />

<img width="1007" height="312" alt="image" src="https://github.com/user-attachments/assets/893c5866-c59a-4a72-b46b-85238d719ea9" />



![WhatsApp Image 2026-02-12 at 8 33 59 AM](https://github.com/user-attachments/assets/52106812-774f-4480-a616-c61ef76cb740)



<img width="804" height="615" alt="image" src="https://github.com/user-attachments/assets/e20d65a9-c9a7-47ff-adaf-b09af3a8ab02" />

<img width="805" height="621" alt="image" src="https://github.com/user-attachments/assets/a47e7625-01af-43a7-bcf0-1f379d1d2a89" />

<img width="808" height="613" alt="image" src="https://github.com/user-attachments/assets/0ba96238-56c0-4b1b-8315-9d269468f120" />

<img width="805" height="616" alt="image" src="https://github.com/user-attachments/assets/6cb05c44-ef2d-4de4-8246-76b804547d61" />


<img width="804" height="617" alt="image" src="https://github.com/user-attachments/assets/ce075e30-8562-43bd-9aa3-fc8b6d45e1e5" />

<img width="803" height="617" alt="image" src="https://github.com/user-attachments/assets/7ca94963-d818-4718-b001-3781f57e98d2" />

<img width="797" height="608" alt="image" src="https://github.com/user-attachments/assets/3d6a9468-e0a6-4963-b0e1-246dca7df11e" />



<img width="808" height="606" alt="image" src="https://github.com/user-attachments/assets/429fcce5-ee88-4c78-bb2b-8efef928b69f" />


<img width="881" height="118" alt="image" src="https://github.com/user-attachments/assets/f80d5e8e-72f5-4279-a92a-1afce18cccf3" />


<img width="811" height="605" alt="image" src="https://github.com/user-attachments/assets/074b9594-b0fc-4af0-aaf3-20ab7d718160" />


<img width="810" height="611" alt="image" src="https://github.com/user-attachments/assets/67576721-c546-4d4c-8032-f2690932b65d" />


<img width="806" height="618" alt="image" src="https://github.com/user-attachments/assets/76897729-95aa-48ca-88f5-8666c1845f6e" />

# Configure ASM Diskgroups

<img width="1017" height="120" alt="image" src="https://github.com/user-attachments/assets/7d501f0f-65c8-4693-84c3-56deb41660d8" />

<img width="978" height="633" alt="image" src="https://github.com/user-attachments/assets/bcbeb64d-4c3c-4e38-9a21-96d6c1c0f5b0" />


<img width="699" height="496" alt="image" src="https://github.com/user-attachments/assets/d16e1dec-dab0-422f-9557-16c29c91327f" />


<img width="952" height="608" alt="image" src="https://github.com/user-attachments/assets/57ea54ce-dc13-41fa-a14a-38aa3eabbc26" />

<img width="1086" height="784" alt="image" src="https://github.com/user-attachments/assets/be0c0235-6309-4c6e-bb06-42e81ab50aae" />


# Install Oracle Software


# than run ./dbca 

<img width="801" height="608" alt="image" src="https://github.com/user-attachments/assets/3d157d6d-72c5-4fad-820f-e8f91d139a98" />
<img width="801" height="624" alt="image" src="https://github.com/user-attachments/assets/b31883dd-d0ed-4210-9f3c-d00c6d4ea929" />
<img width="798" height="613" alt="image" src="https://github.com/user-attachments/assets/47ff8170-3b62-448f-a605-bab48f0be8ea" />
<img width="802" height="625" alt="image" src="https://github.com/user-attachments/assets/e63bc141-9199-46b0-bc91-ffd2e14b4b7d" />
<img width="811" height="627" alt="image" src="https://github.com/user-attachments/assets/2d11d032-8553-4465-9311-1f2e21a8d834" />

<img width="805" height="611" alt="image" src="https://github.com/user-attachments/assets/6b88c00c-ff22-4844-91ba-f9406119ca3e" />
<img width="808" height="614" alt="image" src="https://github.com/user-attachments/assets/f2021c3e-58b8-4f96-923a-595fc1da11f9" />
<img width="804" height="621" alt="image" src="https://github.com/user-attachments/assets/4084f90e-dd5c-40e4-9873-5c302c7ae82c" />
<img width="813" height="619" alt="image" src="https://github.com/user-attachments/assets/31da2711-01f9-45a6-8e9e-dd7599d81945" />

# then uncheck OMF 

<img width="803" height="621" alt="image" src="https://github.com/user-attachments/assets/94206417-d7e5-478d-a128-21769e400def" />


<img width="808" height="615" alt="image" src="https://github.com/user-attachments/assets/055332fb-b42a-4cb6-8ab9-ffd79ab71f15" />

<img width="830" height="634" alt="image" src="https://github.com/user-attachments/assets/412daee0-8d24-477e-b140-e7a4f07e5cb0" />
<img width="814" height="614" alt="image" src="https://github.com/user-attachments/assets/6c6c500b-ed67-4b1b-9e3b-a55dc00dd030" />
<img width="816" height="620" alt="image" src="https://github.com/user-attachments/assets/3e74ce0f-7c1f-42f9-9f9d-a99ea84a3bd8" />
<img width="820" height="638" alt="image" src="https://github.com/user-attachments/assets/423cd1cb-b11f-4810-9cc7-5c994a023479" />




# complete ASM configer 


