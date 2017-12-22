On this page all the HDFS connections are listed

# Access HDFS remotely
## Python hdfs
hdfs has also a build in cli application to test connection.
Install it with: <br>
`pip install hdfs`

More Information about this package: https://pypi.python.org/pypi/hdfs 
Documentation and quick start guide: https://hdfscli.readthedocs.io/en/latest/quickstart.html

Local configuration to set the hdfs remote host (namenode):<br>
~/.hdfscli.cfg<br>
`[global]
default.alias = dev

[dev.alias]
url = http://nh-01.ip-plus.net:50070
user = hdfs
`
Save a file on remote hdfs:<br>
`hdfscli upload -f test.txt user/hdfs/`