## 0.3.6
0.3.6 and before versions of Unfetter leveraged Docker Compose to build Unfetter.  This was fine, but really required alot of work to configure Unfetter properly.

Starting with 0.3.7, Unfetter moved to an Ansible build process that works significantly better.  We also did a few other things
* Ansible can be used to configure deployment specific variables used for initial user promotion, UAC integration, etc.
* Ansible allows us to use an orchestration server to manage the build process to a remote target system.  This is the desired deployment case for security and reusability purposes
* Like the Cloud? Use it
* Use ansible for all configuration and management of Unfetter including getting backups, upgrades, etc.

***

# 0.3.6 to - 0.3.7 Moving from Docker Compose to Ansible
Moving from 0.3.6 to 0.3.7 is the most difficult.  Our ansible build is using a few different docker concepts such as Docker named Volumes, backup directories that may include secret information, and docker tag versioning.

WARNING: This upgrade assumes you are building a production version of Unfetter and not development.

## READ THIS BEFORE CONTINUING: [Ansible In Unfetter](https://github.com/unfetter-discover/unfetter/wiki/Ansible-In-Unfetter)
To move from 0.3.6 to 0.3.7, please perform the following:
* Install Ansible
* Install docker-py.  You can use the Piplock file to manage this
* Read all about what you are getting with ansible in the [Ansible In Unfetter](https://github.com/unfetter-discover/unfetter/wiki/Ansible-In-Unfetter) page
* Take a snapshot of your current environment in case things go wrong
* Go into the Unfetter directory and get the latest version from github
``` 
git fetch
git pull origin master
cd ansible
```
* 0.3.6 deployed everything on a local system.  It is assumed that you will continue to run locally.
* Determine what deployment type you are running from the [Deployment Types](https://github.com/unfetter-discover/unfetter/wiki/Unfetter-Build-Types-&-Run-Modes)
* Using the "host_vars/demo.yml" as a guide, create a configuration file that matches your deployment type "dev.yml, prod-uac.yml, prod-demo.yml, prod-legacy-uac.yml, prod-legacy-demo.yml"
* Update this file with the variables you need to override.  
* Look at hosts.ini file, and verify that your desired deployment type is in the [deployed] group
* Make a backup of all config and volatile information.  Use the following command:
``` 
ansible-playbook task-backup-vol-container.yml
```
* Evaluate the backup directory, default is ansible/backup, to determine if you have the mongo database, and your certs
* Copy the backup directory to another location, so that it can't be overwritten.
* Upgrade to 0.3.7 with the following ansible command
``` 
ansible-playbook task-upgrade-0.3.7.yml
```
* Run the task-upgrade-*.*.*.yml, in order to bring Unfetter configuration files up to latest version
* Perform another backup of the database
```
ansible-playbook task-backup-vol-container.yml
```
* Now, need to delete all versions of Unfetter
```
docker stop $(docker ps -a)
docker rm $(docker ps -a -q)
docker rmi $(docker images -q)
```
* Now, rebuild Unfetter
```
ansible-playbook deploy.yml
```
* If you are running in UAC mode, you should be asked to re-enter your UAC values
* you should be deployed with the latest version
