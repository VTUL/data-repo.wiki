* Export data from Fedora 4 site A and import data to Fedora 4 site B

Step1: Create backup from Fedora 4 site A
```
> ssh site-A-ip
> curl -X POST "http://site-A-ip:8080/rest/fcr:backup"
# Return response: backup folder location. e.g. /private/var/folders/zr/hchc67ln4n19x3wbnw_0nnc40000gn/T/1523312633981-0
```

Step2: Transfer the file to Fedora 4 site B

Step3: Import backup file to Fedora 4 site B 
```
> ssh site-B-ip
> curl -X POST --data-binary "/path/to/backupfile" "http://site-B-ip:8080/rest/fcr:restore"
```

Note: If there is an error occured during export, try increase (double) the server memory.
