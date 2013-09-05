# Brief Summary (for Linux)

* WMCore unittest requires setting up db, (mysql/oracle and couchdb) other various external library, cherrypy etc. The easiest way getting or required external sources is deploying wmagent rpm from cmsrep.
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs and git client. (Some unittest require these to run the unit test - i.e. BossAirt_t package
* Deployment of wmagent rpm is only used for setting up external sources. Actual WMCore code will be checked out from git and linked with symbolic link.

# Unittest set up for WMCore

### 1. setting up the directory structure. 
   (follows wmagent deployment directory structure but can be changed)
   `> mkdir -p /data/admin/wmagent  # for env script`

### 2. get deployment script
   > cd /data
   > git clone git@github.com:dmwm/deployment.git
   > git checkout branch/tag  (optional if need specific tag or branch)

### 3. Deploy wmagent rpm (example shows 0.9.79 version)
   > cd /data/deployment
   > ./Deploy -r comp=comp -s prep -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent_unittest wmagent@0.9.79
   > ./Deploy -r comp=comp -s sw -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent_unittest wmagent@0.9.79
   > ./Deploy -r comp=comp -s post -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent_unittest wmagent@0.9.79
   
*** -t option

   

