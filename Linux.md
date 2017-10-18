# Crontab

**See what crontabs are currently running**

sudo crontab -l

**Save actual crontab file**

crontab -l > cronfile.dat

**Remove crontab file**

crontab -r

**Restore all jobs**

crontab < cronfile.dat

**Edit the list of cronjobs you can run**

sudo crontab -e

**Scheduling explained**
minute (from 0 to 59)

hour (from 0 to 23)

day of month (from 1 to 31)

month (from 1 to 12)

day of week (from 0 to 6) (0=Sunday)


