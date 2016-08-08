### Simple case - rare case (There is no merge job)

* Users give a logical file name. (LFN - i.e. A.root)

1. Search the document A.root is in "LFNArray".
2. if it is exist in "LFNArray" check it is out of the job by checking "steps[0...].output.outputLFNs"
2. Check the meta_data.jobtype (if it not "Merge" follow the next step if it is "Merge" follow merge job case below)
3. Find the file which ends with logArchive.tar.gz in LFNArray lists in the same documents 
   (Don't need to check this is output of logArchive since it should always output file in step0[]..output.outputLFNs)
4. Search again the documents with job type == LogCollect and contains logArchive.tar.gz file above as input file. Check whether that file is in "LFNArray"

5. return its output file (LFN/PFN)  - steps[...].outputLFNs - this is final result.

### For Merge job type case

* User give logical file name (LFN - A.root)
1. Search the document A.root is in "LFNArray" list.
2. Check the job type, if it is  meta_data.jobtype == "Merge" 
3. Retrieve all input files (it should be multiple input files) 
   * you can check the file name without unmerged string and exclude logArchive.tar.gz file
   * Of get from steps[...].input[...].lfn
4. go to step 1 in simple case above for each input files found. (These files are the A.root in simple case)