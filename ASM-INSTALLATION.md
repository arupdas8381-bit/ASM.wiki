# PART 1 .Prerequisites (Step by Step)
### Connect to OEL 7.9 server via putty and install the below packages
* yum install -y oracle-database-preinstall-19c
* yum -y install oracleasm
* yum -y install kmod-oracleasm
<img width="1912" height="900" alt="image" src="https://github.com/user-attachments/assets/372ca946-1df1-47e4-95cb-bc159b5b99f9" />
<img width="1917" height="767" alt="image" src="https://github.com/user-attachments/assets/f9cdfad3-5115-4167-91e1-f700efa20c13" />
<img width="1902" height="772" alt="image" src="https://github.com/user-attachments/assets/a2ce741e-2514-4cb1-8d75-33922822abdc" />
***

### Add below OS groups
* groupadd -g 54327 asmdba
* groupadd -g 54328 asmoper
* groupadd -g 54329 asmadmin
<img width="1915" height="215" alt="image" src="https://github.com/user-attachments/assets/00f3bad7-31c8-444a-8e6e-611e7ecc64cf" />
***

### Addasmdba as secondary group to Oracle user
* usermod -a -G asmdba oracle
<img width="1902" height="127" alt="image" src="https://github.com/user-attachments/assets/0b7136e7-36ca-4e97-9e37-85750f287ce1" />
***

### Create Grid User
* useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid
<img width="1902" height="160" alt="image" src="https://github.com/user-attachments/assets/23f90568-547c-481a-868e-ad75453b6b2c" />
***

### Change the password for Oracle and Grid user
* passwd oracle
* passwd grid
<img width="1902" height="360" alt="image" src="https://github.com/user-attachments/assets/7f8df6c9-f72e-4e55-bc01-43e39aa527fc" />
***

# PART 2 .Create the Directories for Oracle Database installation 
* mkdir -p /u01/app/oracle
* mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
* chwon -R oracle:oinstall /u01
<img width="1907" height="187" alt="image" src="https://github.com/user-attachments/assets/428e5a73-572c-4a75-b104-b95a02828ce5" />
