### Simple case - rare case (There is no merge job)

* User give logical file name (LFN - A.root)

1. Search the document A.root is in OuputLfNs list.
2. Check the JobType (in case it is not Merge, it should be either Processing or Production)
3. Find the file which ends with logArchive.tar.gz in InputLFNs lists in the same documents
4. Search all the documents with job type == LogCollect and contains logArchive.tar.gz file above as input file.
5. return its output file (LFN/PFN) - this is final result.

### There is a merge job

* User give logical file name (LFN - A.root)
1. Search the document A.root is in OuputLfNs list.
2. Check the job type, if it is Merge 
3. Retrieve all input files (it should be multiple input files) 
4. go to step 1 in simple case above for each input files found. (These files are the A.root in simple case)