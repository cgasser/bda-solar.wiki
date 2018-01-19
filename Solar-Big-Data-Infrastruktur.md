# Übersicht
Zur Speicherung und Verarbeitung der Solardaten wird auf eine Cloudera Hadoop Installation gesetzt. Die Server Infrastruktur wird mit der Swisscom Cloud Lösung "Dynamic Computing Services" DCS realsiert. 

[Gemäss Cloudera](https://www.cloudera.com/documentation/enterprise/latest/topics/cm_ig_host_allocations.html#Untitled1) empfiehlt es sich für ein sehr kleines Setup und ohne hohe Verfügbarkeit folgendes Setup:
* 1 Master Host
* 1 Edge Host
* 3-10 Worker Host 

# Setup
Die folgenden VM’s wurden mit der Swisscom Cloud Produkt DCS in der vAPP_Solar erstellt:

| Server Name | Beschreibung | IP Adresse | User |
| -- | -- | -- | -- |
| sh-01 |Source Host: Kafka und Data Sourcing und Bereitstellungs Aufgaben | 193.246.208.181 172.16.10.103 |**Admin:** root **pw:** siehe DCS<br> **User:** bda **pw:** ask claude (sudo rechte) |
| eh-01 | Edge/Utility Host: Cloudera Server |193.246.208.147 172.16.10.100 |**Admin:** root **pw:** siehe DCS<br> **User:** bda **pw:** ask claude (sudo rechte) |
| nh-01 | Name Host: Cloudera  Server | 172.16.10.105 |  |
| wh-01 | Worker Host1: Cloudera  Server | 172.16.10.106 |  |
| wh-02 | Worker Host2: Cloudera  Server | 172.16.10.102 |  |
| wh03 | Worker Host3: Cloudera  Server | 172.16.10.104 |  |
| wah-01| Analytics Host runns Jupyterhub | 172.16.10.111 |  |

Auf den Server EN-01, NH-01 und WH-01-3  ist die Hadoop distribution Cloudera installiert. Welche die Daten aus dem Kafka (SH-01) bezieht.

Für einen schnellen Einstieg lohnt es sich zuerst mal die quick starts single host's von Cloudera anzuschauen und zu benutzen (VM's, Docker).
Beschreibung: https://www.cloudera.com/documentation/enterprise/5-6-x/topics/quickstart.html
Docker: https://www.cloudera.com/documentation/enterprise/5-6-x/topics/quickstart_docker_container.html

## Tips
### Resizing the virtual disk
### Easy with CD
1. Step 
See https://askubuntu.com/questions/56443/how-to-increase-the-disk-space-of-a-vmware-virtual-disk
Use iso in DCS catalog.

- On vmware use F2 to start boot loader. Than set cd to top
- add iso Ubuntu to vm in order to start from it.

2. Step
* Gparted-live extend the volume
* vgdisplay -v # see the name of the Logical volume has to be extendet
* lvresize -r -l+100%FREE /dev/ubuntu1404x64-vg/root


https://stackoverflow.com/questions/26305376/resize2fs-bad-magic-number-in-super-block-while-trying-to-open
#### Manual (not used)
https://www.brianchristner.io/how-to-resize-ubuntu-root-partition/ <br>
Alternative: <br>
- You need to increas the allocated size over vm manager
-  You need to change the partition sd5 see https://askubuntu.com/questions/116351/increase-partition-size-on-which-ubuntu-is-installed#116367

## Known Issues
### CM guid error
_ERROR Error, CM server guid updated, expected ae313033-319d-4add-af2f-d0529482f457, received 3802237f-7b14-4dcf-8c16-74842330185b_

### Solution <br>
Remove guid file on each host and restart cloudera agent with following commands: <br>
* _rm /var/lib/cloudera-scm-agent/cm_guid_ <br>
* _service cloudera-scm-agent restart_ <br>

### Hosts Cloudera Agent (nh-01 wh-01-03)
Ubuntu has default wrong hosts setting therefor on each host the /etc/hosts has to be changed as following: <br> <br>
127.0.0.1  <tb>       localhost <br>
172.16.10.104 <tb>   wh03.ip-plus.net wh03 <br>

### Hosts Cloudera Server (eh-01)
Folowing entry hst to be don on /etc/hosts:

127.0.0.1       localhost

172.16.10.100 <tb> <tb>  eh-01.ip-plus.net eh-01 <br>
172.16.10.105 <tb> <tb>  nh-01.ip-plus.net nh-01 <br>
172.16.10.101 <tb> <tb>  wh-01.ip-plus.net wh-01 <br>
172.16.10.102 <tb> <tb>  wh-02.ip-plus.net wh-02 <br>
172.16.10.104 <tb> <tb>  wh03.ip-plus.net wh03 <br>

### host is already known
Remove host and uninstall any cloudera agent packages/lib's
see https://www.cloudera.com/documentation/enterprise/5-9-x/topics/cm_ig_uninstall_cm.html

uninstall haddop hdfs:
sudo apt-get purge hadoop-2.4.*

### Heart Beat
Follow instuction here :