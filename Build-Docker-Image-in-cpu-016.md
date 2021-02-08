# Build-Docker-Image-in-cpu-016
## 1, To setup the build environment (i.e., Sirepo and SRW) ( need do it on cpu-016 for the first time):
```
su - vagrant
mkdir -p ~/src/radiasoft
cd radiasoft
git clone https://github.com/radiasoft/sirepo
cd ~/src
mkdir -p ochubar
cd ochubar
git clone https://github.com/ochubar/SRW
```
## 2, To build a new image on cpu-016 (do the following for every time):
```
systemctl stop sirepo
systemctl stop sirepo_job_supervisor

su - vagrant
cd ~/src/radiasoft/sirepo/etc
bash build-nsls2.sh
```
## 3, Then as root, to restart sirepo (every time):
```
systemctl restart sirepo
systemctl restart sirepo_job_supervisor
```

## 4, Where to change the enviroment parameters:
for example to change the landing page and turn off the warning message
modify /srv/sirepo/env to contain:
```
export SIREPO_FEATURE_CONFIG_SRW_APP_URL=/light
export SIREPO_FEATURE_CONFIG_SRW_HIDE_GUEST_WARNING=1
```
## 5, check image version

```
docker ps
docker exec -it <image_hash_code> '/bin/bash'
```
then run `cat /VERSION.txt`

    heads/ab-master-0-g4fd8b88-dirty
    Fri Sep 11 13:09:01 EDT 2020

## 6, to see full log from systemctl status service
```
journalctl -u sirepo
```