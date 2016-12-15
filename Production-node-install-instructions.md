## Instructions to install WMArchive on production node (vocms071)

**1** Login to vocms071 and switch to wma account:
```
sudo -u wma /bin/bash
```

**2** Update /data/cfg area
```
cd /data
cp -r cfg cfg.`date +%Y%m%d`
cd cfg
git pull
```

**3** Adjust necessary files
- if we use custom version of mongodb add to `/data/cfg/mongodb/deploy` the following line `deploy_pkg comp external+mongo 3.2.10`
- if we use custom config for WMArchive, adjust `/data/cfg/wmarchive/wmarchive_conf.py`

**4** You may need to adjust `/data/cfg/admin/ProxySeed` and comment last line which copies a proxy file:
```
#try scp -p /tmp/x509up_u$(id -u) $dest/seed-$me.cert
```
this is necessary since scp command is invoked from a service (wma) account for which we don't know a password. But since WMArchive does not require proxy seed we just comment it out (instead of manual copy).

**5** proceed with normal installation procedure or better use `/data/vm_manage.sh` wrapper script as following:
```
/data/vm_manage.sh stop
/data/vm_manage.sh install
/data/vm_manage.sh start
```

**6** Verify that logs are updated with 200 OK status in POST requests
```
tail /data/srv/logs/wmarchive/wmarchive-`date +%T%m%d`.log
```