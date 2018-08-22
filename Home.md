### WMArchive wiki pages
WMArchive is [CMS](http://cms.web.cern.ch/) data-service to store FrameWork JobReport (FWJR) documents. It provides a set of tools to store FWJR into short-term (MongoDB) and long-term (HDFS) storages, to convert FWJR from JSON to AVRO data-formats and end-user tools (myspark) to run a spark job to find FWJR on HDFS. Please use side bar to search for specific topic.

### Managing the service
WMArchive has two nodes, vocms0181 (pre-production) and vocms0182 (production). To start, stop the service you need only two stpes:

```
# login to wma account
sudo -i -u wma /bin/bash
# service command (start|stop|status)
/data/vm_manage.sh start
```

If you do not want to use this wrapper, then you can use the standard commands for managing
services in our VMs, like:
```
(A=/data/cfg/admin; cd /data; $A/InstallDev -s status:wmarchive)
(A=/data/cfg/admin; cd /data; $A/InstallDev -s stop:wmarchive)
(A=/data/cfg/admin; cd /data; $A/InstallDev -s start:wmarchive)
```

### Web interface
WMArchvie web interface is accessible via `/wmarchive/web/performance`, while its APIs via `/wmarchive/web/apis` URLs.

## Technologies

- Big-data storage backend: [Apache Hadoop](http://hadoop.apache.org)
- Aggregation pipeline: [Apache Spark](https://spark.apache.org), [MongoDB](https://www.mongodb.com), Python
- REST web server: [WMArchive](https://github.com/dmwm/WMArchive), Python
- Frontend: JavaScript with [Backbone.js](http://backbonejs.org), HTML, CSS, [Sass](http://sass-lang.com)
- Visualization: [D3.js](https://d3js.org)


## Documentation

**Preparation:**
- [Running the WMArchive Server](https://github.com/dmwm/WMArchive/blob/master/doc/running-wmarchive-server.md)
- [Generating sample data](https://github.com/dmwm/WMArchive/blob/master/doc/generating-sample-data.md)

**Usage and Implementation:**
- [Performance data REST endpoint](https://github.com/dmwm/WMArchive/blob/master/doc/performance-data-rest-endpoint.md)
- [Performance UI architecture](https://github.com/dmwm/WMArchive/blob/master/doc/performance-ui-architecture.md)
- [Common tasks](https://github.com/dmwm/WMArchive/blob/master/doc/common-tasks.md)

**Aggregation and Data**:
- [Performance data structure](https://github.com/dmwm/WMArchive/blob/master/doc/performance-data-structure.md)
- [Aggregation procedure](https://github.com/dmwm/WMArchive/blob/master/doc/aggregation-procedure.md)

**Dashboard and  Explantion**:
- [Time & CPU](https://monit-kibana.cern.ch/kibana/goto/6edab98d4163b8da0cff1610e0a416f6)
- [Host & All](https://monit-kibana.cern.ch/kibana/goto/a913b3902db1c78c635275d80fe7ca33)
- [Notes for Time & CPU Plots](https://github.com/dmwm/WMArchive/blob/master/doc/explanationOfPlotsOfDashboard.md)

**Outlook:**
- [Pending improvements](https://github.com/dmwm/WMArchive/blob/master/doc/pending-improvements.md)
- [Known issues](https://github.com/dmwm/WMArchive/blob/master/doc/known-issues.md)