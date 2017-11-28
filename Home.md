### WMArchive wiki pages
WMArchive is [CMS](http://cms.web.cern.ch/) data-service to store FrameWork JobReport (FWJR) documents. It provides a set of tools to store FWJR into short-term (MongoDB) and long-term (HDFS) storages, to convert FWJR from JSON to AVRO data-formats and end-user tools (myspark) to run a spark job to find FWJR on HDFS. Please use side bar to search for specific topic.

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
- [Time & CPU](https://monit-kibana.cern.ch/kibana/app/kibana#/dashboard/6e5e8240-c4bd-11e7-821d-c78760bdf61b?_g=h@e3739c2&_a=h@ef2ebbd)
- [Host & All](https://monit-kibana.cern.ch/kibana/app/kibana#/dashboard/bad80050-c590-11e7-a148-83a648580871?_g=h@e3739c2&_a=h@2b8465a)

**Outlook:**
- [Pending improvements](https://github.com/dmwm/WMArchive/blob/master/doc/pending-improvements.md)
- [Known issues](https://github.com/dmwm/WMArchive/blob/master/doc/known-issues.md)