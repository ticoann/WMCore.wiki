# Brief Summary (for Linux)

* WMCore unittest requires setting up db, (mysql/oracle and couchdb) other various external library, cherrypy etc. The easiest way getting or required external sources is deploying wmagent rpm from cmsrep.
* This tutorial assumes condor is installed in the testing machine and proper cert is available to submit the jobs and git client. (Some unittest require these to run the unit test - i.e. BossAirt_t package
* Deployment of wmagent rpm is only used for setting up external sources. Actual WMCore code will be checked out from git and linked with symbolic link.

# Unittest set up for WMCore

## Get external sources: mysql, couchdb and other python library

### 1. setting up the directory structure. 

   (follows wmagent deployment directory structure - change to your convenient location )

   `$ mkdir -p /data/admin/wmagent`  # for env script. 

### 2. get deployment script

   `$ cd /data`

   `$ git clone git@github.com:dmwm/deployment.git`

   `$ git checkout branch/tag`  (optional if need specific tag or branch)

### 3. Deploy wmagent rpm (example shows 0.9.79 version)

   `$ cd /data/deployment`

   `$ ./Deploy -r comp=comp -s prep -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent wmagent@0.9.79`

   `$ ./Deploy -r comp=comp -s sw -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent wmagent@0.9.79`

   `$ ./Deploy -r comp=comp -s post -A slc5_amd64_gcc461  -t v0.9.79 /data/srv/wmagent wmagent@0.9.79`

## checkout the source code

   `mkdir /data/wmagent_unittest/`
 
   `cd /data/wmagent_unittest/`

   ``
   
## Setting up environment

### 1. create secrete file (set db password and port)
   
   `$ cd /data/admin/wmagent`

   `$ vi WMAgent.secretes`
       
       type following information (change user/password and port)
       
       MYSQL_USER=devrecoagent
       MYSQL_PASS=passwd
       COUCH_USER=devrecoagent
       COUCH_PASS=passwd
       COUCH_PORT=5994
       COUCH_HOST=131.225.206.104
       GLOBAL_WORKQUEUE_URL=http://devrecoagent:passwd@131.225.206.104:5994/globalwq
       GLOBAL_WORKQUEUE_DBNAME=globalwq
       LOCAL_WORKQUEUE_DBNAME=localwq
       WORKLOAD_SUMMARY_HOSTNAME=131.225.206.104
       WORKLOAD_SUMMARY_PORT=5994
       REQMGR_HOSTNAME=131.225.206.104
       REQMGR_PORT=8687
       WMSTATS_URL=http://devrecoagent:passwd@131.225.206.104:5994/wmstats
       COUCH_CERT_FILE=/data/certs/servicecert.pem
       COUCH_KEY_FILE=/data/certs/servicekey.pem

### 2. set the environment variables

   `$ cd /data/admin/wmagent`

   `$ vi envunittest.sh`

        export WMAGENT_SECRETS_LOCATION=/data/admin/wmagent/WMAgent.secrets
        export X509_HOST_CERT=/data/certs/servicecert.pem
        export X509_HOST_KEY=/data/certs/servicekey.pem
        export X509_USER_CERT=/data/certs/servicecert.pem
        export X509_USER_KEY=/data/certs/servicekey.pem
        source /data/srv/wmagent/current/apps/wmagent/etc/profile.d/init.sh




   

