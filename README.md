

**Task -1 **
System Monitoring Setup


Set up system monitoring tools to track:

CPU usage
Memory usage
Running processes
Disk usage
And document the setup with proper logging

>Command: run the htop to get to know the CPU and Memory usage 
>Command : Run the df-kh , to know the files/folder size in the path 
>Command : Run the du -s /folder_name/* , To get to know the which particular folder is consumed space 
>Command : To check the CPU and the Memory Resources 
ps aux –sort=-%cpu |head -10
ps aux -sort=-%mem |head -10
>Make the folder and created the files into that ,
>Command : Used the crontab -e  and created the automatic log collecting for the top command 
>


**Task - 2**

Create users → Sarah & Mike
Create secure working directories
Restrict access (no one else can enter)
Apply password policies (expiry + security)


> sudo adduser sarah ---------------------------
                                                 ] -----add the user
>sudo adduser mike -----------------------------

> sudo passwd sarah ---------------------------
                                               ] --------set the password if required 
> sudo passwd mike ----------------------------

> sudo mkdir -p /home/sarah/workspace ------------------
                                                        ]----create the direcorty 									
> sudo mkdir -p /home/mike/workspace -------------------

> sudo chown -R sarah:sarah /home/sarah -------------------
															]----- assign the group and user to the directory 
> sudo chown -R mike:mike /home/mike -----------------------

> sudo chmod 700 /home/sarah ------------------------------
															]---- given the permission for read and write of the user 
> sudo chmod 700 /home/mike --------------------------------

>sudo chage -M 30 sarah  ----------------------------------
                                                           ]-------set  the password for every 30 days 
> sudo chage -M 30 mike -----------------------------------


**Task -3**

For Sarah (Apache) and Mike (Nginx):

Create backup scripts  for both ngnix and Apache
Compress important folders -need to creat foder for the every backup file 
Save in /backups/ with date --
Schedule using cron (Tuesday 12 AM) ---need to schedue the crone tab schedule it 
Verify backup (important for marks) --verfy backup 




Abi@13777
sarha - Avaya@123
Mike --AAvaya@123


Task -3 :

Open the Sarah account and Mike account

creat a folder "backups"

>"mkdir backups"

>Open the "vim apache_backup.sh"

Write the bash script below for apache



=====================

#!/bin/bash

DATE=$(date +%F)
BACKUP_DIR="/home/sarah/backups"
BACKUP_FILE="$BACKUP_DIR/apache_backup_$DATE.tar.gz"
LOG_FILE="$BACKUP_DIR/apache_backup_log.txt"

mkdir -p $BACKUP_DIR

echo "------ $(date) ------" >> $LOG_FILE

# Create backup (use accessible paths)
tar -czf $BACKUP_FILE /var/www/html 2>>$LOG_FILE

echo "Backup created: $BACKUP_FILE" >> $LOG_FILE

# Verify backup
tar -tzf $BACKUP_FILE >> $LOG_FILE 2>>$LOG_FILE

echo "------------------------" >> $LOG_FILE

> Same ting creat "vim nginx_backup.sh" 
write the bash script for  ngnix
~============================

#!/bin/bash

DATE=$(date +%F)
BACKUP_DIR="/home/mike/backups"
BACKUP_FILE="$BACKUP_DIR/nginx_backup_$DATE.tar.gz"
LOG_FILE="$BACKUP_DIR/nginx_backup_log.txt"

mkdir -p $BACKUP_DIR

echo "------ $(date) ------" >> $LOG_FILE

# Create backup (use accessible paths)
tar -czf $BACKUP_FILE /var/www/html 2>>$LOG_FILE

echo "Backup created: $BACKUP_FILE" >> $LOG_FILE

# Verify backup
tar -tzf $BACKUP_FILE >> $LOG_FILE 2>>$LOG_FILE

echo "------------------------" >> $LOG_FILE
~

> Check in the both accounts 

Run " ./nginx_backup.sh" " ./apache_backup.sh"
 "ls /home/mike/backups/"  "ls /home/sarah/backups"  --- check the .txt and tar file in the paths
 
 "cat /home/sarah/backups/apache_backup_log.txt"  ---- check the logs in both 
 
 
 Set the schedule job for the sarah and mike web and ngnix server backup
 
 > "sudo crontab -e"  ---edit the cron tab and enter 
 "30 0 * * 2 /home/sarah/apache_backup.sh
30 0 * * 2 /home/mike/nginx_backup.sh

in my case i used 12:30 and sunday for confirm the job status ,

Command to check the status "sudo service cron status"
later check the file in the backup folder 
