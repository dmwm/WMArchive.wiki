### Searching for the logArchive
Here is the procedure to find where are the logs for a specific job/LFN. The initial use case is, for instance,
give me the logArchive for the job that produced this file
`/store/unmerged/RunIISummer15wmLHEGS/ST_FCNC-TLL_Tleptonic_kappa_zut-MadGraph5-pythia8/LHE/MCRUN2_71_V1-v1/130000/A685DDD8-5CA1-E611-9020-A0000420FE80.root`

* Then you have to first log in into vocms013 (or the production WMArchive node)
* cd to your working area, e.g.: 

`/data/user/amaltaro/`

* create a CERN kerberos token with `kinit`
* setup the spark/WMArchive environment:

`source /data/wma/setup.sh`

* copy a python script - that will find the tarball - to your own area:

`cd /data/wma/test/FindLogTarball.py /data/user/amaltaro/`

Or, take code from github repository:
https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/PySpark/LogFinder.py

* construct a json spec file with your query. This query must have the LFN that you are looking for and a time range to be searched. In this case it would be (e.g. lfn.json):

`{"spec":{"lfn":"/store/unmerged/RunIISummer15wmLHEGS/ST_FCNC-TLL_Tleptonic_kappa_zut-MadGraph5-pythia8/LHE/MCRUN2_71_V1-v1/130000/A685DDD8-5CA1-E611-9020-A0000420FE80.root","timerange":[20160801,20160802]}, "fields":["wmaid"]}`

* finally, run your spark job with the `myspark` script. Depending on the time range, it can take > 10min.

`myspark --schema=hdfs:///cms/wmarchive/avro/fwjr_prod.avsc --script=FindLogTarball.py --spec=lfn.json --hdir=hdfs:///cms/wmarchive/avro/2016/11/*`


where we specify the HDFS area to be scanned with `--hdir`, which also accepts wildcards/regex.
In the end, you get an output like

`{'fields': [u'wmaid'], 'spec': {'query': [u'/store/unmerged/logs/prod/2016/11/3/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417/Production/0000/0/1e19574a-a152-11e6-a6e4-02163e017c3c-749-0-logArchive.tar.gz'], 'timerange': [20160801, 20160802]}, 'queries': [[u'/store/unmerged/logs/prod/2016/11/3/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417/Production/0000/0/1e19574a-a152-11e6-a6e4-02163e017c3c-749-0-logArchive.tar.gz']]}`


which contains the logArchive that you were looking for. 

### Searching for the logCollect
HOWEVER, this tarball was located in a site storage and it's likely gone by now. Thus what we really want is to have the location of the `logCollect` tarball instead, which we know is always placed at CERN Castor (and EOS for most of the cases).

In order to find the logCollect PFN, we have to perform exactly the same procedure, but replacing the root LFN by the logArchive LFN inside the json spec file (lfn.json, in this example). Once you run the `myspark` script, you should get an output like:

`{"logCollect": ["root://castorcms.cern.ch//castor/cern.ch/cms/store/logs/prod/2016/11/WMAgent/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417-LogCollect-conte-a428-27-logs.tar"], "queries": []}`


which points to Castor, but we do know that these files are both in castor AND in eos, so we can use the following command (connected from a lxplus machine) to retrieve this logCollect tarball:

`xrdcp root://eoscms.cern.ch//eos/cms//store/logs/prod/2016/11/WMAgent/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417/pdmvserv_TOP-RunIISummer15wmLHEGS-00054_00206_v0__161102_162051_8417-LogCollect-conte-a428-27-logs.tar .`

