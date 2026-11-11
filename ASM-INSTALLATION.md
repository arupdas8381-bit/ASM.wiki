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
* chown -R oracle:oinstall /u01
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

# Step 3 .Configure Oracle ASM & restart
* oracleasm configure -i
* Default user to own the driver interface []: grid
* Default group to own the driver interface []: dba
* Start Oracle ASM library driver on boot (y/n) [n]: y
* Scan for Oracle ASM disks on boot (y/n): y
* Writing Oracle ASM library driver configuration: done
<img width="1090" height="306" alt="image" src="https://github.com/user-attachments/assets/4a178922-941b-4d11-8919-7298cd4f0977" />
***

# Step 4 .Add 25 GB HDD to virtual machine which we will use to create 3 partitions of 5,10,10 GB each for our ASM disks.
* Open Virtual machine >> Settings >> Storage >> Controller: SATA >> Create new disk
<img width="1526" height="769" alt="image" src="https://github.com/user-attachments/assets/68021774-d8cb-4bf3-a673-bd9370d9a53c" />
<img width="777" height="648" alt="image" src="https://github.com/user-attachments/assets/eab3c212-154c-413e-8eea-bb13df5c74bb" />
<img width="790" height="660" alt="image" src="https://github.com/user-attachments/assets/0971daea-2920-4e28-a012-1e01387b56ea" />
***

# Step 5 .Format the newly added disk.
* fdisk -l
* fdisk /dev/sdb
<img width="730" height="609" alt="image" src="https://github.com/user-attachments/assets/6786726b-d081-4588-8dbc-bec1e830c2fd" />
<img width="826" height="198" alt="image" src="https://github.com/user-attachments/assets/7dca66eb-223b-4db5-8702-cf6e9cc72b68" />
***

#### Create new Partition
* n
* ENTER
* ENTER
* ENTER
* +10G
* n
* ENTER
* ENTER
* ENTER
* ENTER
#### Save the partition table & see
* w
* fdisk -l /dev/sdb
<img width="958" height="566" alt="image" src="https://github.com/user-attachments/assets/1093af1d-2c5a-470c-8efd-07b8a48e75ca" />
<img width="800" height="230" alt="image" src="https://github.com/user-attachments/assets/1d4bc699-3fe1-4688-bab6-16499a8245b3" />
***

# Step 6 .Create separate ASM Disk for each partition & Check
* oracleasm createdisk DATA /dev/sdb1
* oracleasm createdisk FRA /dev/sdb2
* oracleasm scandisks
* oracleasm listdisks
<img width="616" height="277" alt="image" src="https://github.com/user-attachments/assets/18baec92-5bc0-4804-b0a1-9e49a9b8e093" />
***

# Step 7 (A) .Install Grid Software
* cd /u01/app/grid/product/19.0.0/grid_home/
* ll
* ./gridSetup.sh
<img width="1526" height="682" alt="image" src="https://github.com/user-attachments/assets/cb673f79-923a-428d-9278-979cf223a852" />
<img width="1526" height="192" alt="image" src="https://github.com/user-attachments/assets/3d8013af-2376-4f47-a856-c8a68a81d6d5" />
***

# Step 7 (B) .follow step by step
<img width="669" height="500" alt="image" src="https://github.com/user-attachments/assets/6b6eeac5-d54e-4828-9251-e5b9419c3e04" />
<img width="652" height="493" alt="image" src="https://github.com/user-attachments/assets/7aa81b3a-829a-4e31-9cef-35ee919d2956" />
<img width="666" height="496" alt="image" src="https://github.com/user-attachments/assets/8e0ff11e-b037-4e3e-bf11-fb720e30cf0c" />
<img width="662" height="506" alt="image" src="https://github.com/user-attachments/assets/f955941d-9b6d-4453-9e08-896879562595" />
<img width="477" height="258" alt="image" src="https://github.com/user-attachments/assets/6de4b190-ce1f-4a0a-8896-80078355c0b6" />
<img width="652" height="497" alt="image" src="https://github.com/user-attachments/assets/df9c68ef-c54e-4cba-ba4c-dd81b5424f9a" />
<img width="653" height="500" alt="image" src="https://github.com/user-attachments/assets/4ef13b10-d309-4780-bcde-5debea03093e" />
<img width="656" height="498" alt="image" src="https://github.com/user-attachments/assets/38ea4a7d-353b-45a2-8196-126e3b301cd1" />
<img width="654" height="490" alt="image" src="https://github.com/user-attachments/assets/a7a15bd9-0ff9-4f4d-baad-bd785141f572" />
<img width="657" height="490" alt="image" src="https://github.com/user-attachments/assets/0fd3f3db-6a6c-4f6b-9e02-50a990723e60" />
<img width="585" height="262" alt="image" src="https://github.com/user-attachments/assets/cd769727-2190-404b-8e49-afb7bc702012" />
<img width="653" height="496" alt="image" src="https://github.com/user-attachments/assets/f99b8a85-3a98-4830-ad26-ee4cff4953bb" />
<img width="648" height="486" alt="image" src="https://github.com/user-attachments/assets/bdb109ad-4ba1-4a36-9e00-4f2babf7b4d7" />
<img width="1044" height="168" alt="image" src="https://github.com/user-attachments/assets/4266e8e1-4975-40b2-8a97-2f7d904e7527" />
<img width="658" height="497" alt="image" src="https://github.com/user-attachments/assets/5a1a5628-be30-4337-8c22-f56902a6b715" />
<img width="657" height="484" alt="image" src="https://github.com/user-attachments/assets/3800fee3-feba-423b-8abc-6e15edfe48b8" />
<img width="650" height="490" alt="image" src="https://github.com/user-attachments/assets/1895f43f-46d7-48ca-92ed-570f87f3b966" />
<img width="758" height="494" alt="image" src="https://github.com/user-attachments/assets/61dc6aaa-482b-43e8-9d3b-ab75119f3eb3" />
<img width="700" height="142" alt="image" src="https://github.com/user-attachments/assets/9ed41269-24e0-4b11-9702-02f69997be2b" />
<img width="1390" height="617" alt="image" src="https://github.com/user-attachments/assets/263a7af3-cacc-46ca-b11d-d9e3b20de778" />
<img width="662" height="494" alt="image" src="https://github.com/user-attachments/assets/078df227-4d06-464f-a7e8-f319cfa82fef" />
***

# Step 8 .Logging in to ASM & configure ASM disk groups
* Logging in to Grid & open bin
* cd /u01/app/grid/product/19.0.0/grid_home/bin
* ll
* ./asmca
* . oraenv
* +ASM
* asmcmd
* lsdg
<img width="1152" height="676" alt="image" src="https://github.com/user-attachments/assets/7349d9a5-b24e-43a2-82af-b89ceb45bb81" />
<img width="782" height="290" alt="image" src="https://github.com/user-attachments/assets/45cf7c19-9dbe-4b25-bf98-c1c7776fd4fe" />
<img width="860" height="534" alt="image" src="https://github.com/user-attachments/assets/a501672c-c486-4ec2-ae69-9930ed14ac38" />
<img width="794" height="502" alt="image" src="https://github.com/user-attachments/assets/5b58dd62-df0a-40f2-b906-3aa059e0d8d0" />
<img width="812" height="494" alt="image" src="https://github.com/user-attachments/assets/2475ad6f-4dec-4261-8850-d2d611cc80c5" />
<img width="869" height="522" alt="image" src="https://github.com/user-attachments/assets/97d4d650-3c27-4b93-b90f-5c0c72b17de3" />
<img width="786" height="494" alt="image" src="https://github.com/user-attachments/assets/a606b7d3-27d2-4982-ab3e-bcbeac1105d3" />
<img width="792" height="497" alt="image" src="https://github.com/user-attachments/assets/44878199-d900-4bdb-a7d2-2b1811a6d179" />
<img width="1518" height="193" alt="image" src="https://github.com/user-attachments/assets/76667b4f-2bec-4318-b57e-5ae2cf38d578" />


