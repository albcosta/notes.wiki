# Crontab

**See what crontabs are currently running**

sudo crontab -l

**Save actual crontab file**

crontab -l > cronfile.dat

**Remove crontab file**

crontab -r

**Restore all jobs**

crontab < cronfile.dat
