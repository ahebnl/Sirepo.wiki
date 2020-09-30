from Rob's message:
=======================================================================
# this is how you should build and deploy:
```
sudo su -
cd ~/src/radiasoft/sirepo/etc
git pull
bash build-nsls2.sh
systemctl restart sirepo_job_supervisor
systemctl restart sirepo
```
# if you want to pull from your repo:
1, do it only once
````
sudo su -
cd /root/src/radiasoft/sirepo
git remote add ahebnl https://github.com/ahebnl/sirepo.git
git fetch ahebnl
git checkout -t ahebnl/ab-master
````
2, do it when updating the new development
````
sudo su -
cd /root/src/radiasoft/sirepo
pull
systemctl stop sirepo_job_supervisor
systemctl stop sirepo
bash /root/src/radiasoft/sirepo/etc/build-nsls2.sh
systemctl restart sirepo_job_supervisor
systemctl restart sirepo
````
### You should not do development in /root/src. Rather, you should do development in your environment, commit the changes to a branch, and then pull that branch on gpu-002.
===============================================================================================

````
[root@gpu-002 etc]# git checkout -t ahebnl/ab-master
Branch ab-master set up to track remote branch ab-master from ahebnl.
Switched to a new branch 'ab-master'
[root@gpu-002 etc]# git branch -vv
* ab-master 16d7459 [ahebnl/ab-master] add CSX beamline to light page
  master    e66c74c [origin/master] Merge pull request #2936 from radiasoft/issue/2935
````