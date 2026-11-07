# PART 1 .Prerequisites (Step by Step)
### Connect to OEL 7.9 server and install the below packages
#### First logging to 'root' user and run
* yum install -y oracle-database-preinstall-19c
* yum -y install oracleasm*
* yum -y install kmod-oracleasm*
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
***

<img width="1907" height="187" alt="image" src="https://github.com/user-attachments/assets/428e5a73-572c-4a75-b104-b95a02828ce5" />
***

# Create the Directories for Oracle Grid installation
* mkdir -p /u01/app/grid
* mkdir -p /u01/app/grid/product/19.0.0/grid_home
* chown -R grid:oinstall /u01/app/grid
* chmod-R 775 /u01
<img width="1906" height="237" alt="image" src="https://github.com/user-attachments/assets/1e1749d6-0a44-48d9-a0fb-cc487ab576b4" />
***

# Step 2 .Unzip grid file
* df -h 
* cd /media/sf_C_DRIVE
* ll
* unzip LINUX.X64_193000_grid_home.zip -d /u01/app/grid/product/19.0.0/grid_home
<img width="1906" height="712" alt="image" src="https://github.com/user-attachments/assets/ac45bce7-2ab5-4ddd-81d8-7ccaad0f88e6" />
<img width="1901" height="579" alt="image" src="https://github.com/user-attachments/assets/2108ff4b-5326-46f6-b901-5f4b2ee4180d" />

***

# Step2 .Configure Oracle ASM
* Let us configure Oracle ASM
* oracleasm configure -i
* Default user to own the driver interface []: grid
* Default group to own the driver interface []: dba
* Start Oracle ASM library driver on boot (y/n) [n]: y
* Scan for Oracle ASM disks on boot (y/n): y
* Writing Oracle ASM library driver configuration: done