The following steps assume that you have an Ubuntu 14.04 computer available with you:

Login with root user:

sudo apt-get update
sudo apt-get install default-jre
sudo apt-get install openjdk-7-jdk
sudo apt-get install gcc
sudo apt-get install unzip
sudo addgroup hdfs
sudo adduser --ingroup hdfs hdfs
sudo mkdir  -p /app/hadoop/data
sudo chown  -R hdfs:hdfs /app/hadoop

Login with hdfs user

su - hdfs
ssh-keygen -t rsa – P “”
cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
exit

Login with root user:
cd /tmp
wget http://www-eu.apache.org/dist/hadoop/common/hadoop-2.8.0/hadoop-2.8.0.tar.gz
cd /usr/local
sudo tar  xzf  /tmp/ hadoop-2.8.0.tar.gz
sudo  mv  hadoop-2.8.0  hadoop
sudo chown  –R  hdfs:hdfs  Hadoop

Login with hdfs

su  -  hdfs
cd
nano ~/.bashrc

add below lines end of .bashrc file
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/bin
export PATH=$PATH:$HADOOP_HOME/sbin
use below commands for saving .bashrc
. ./.bashrc


Done Hadoop Installation!!!!!!!
Check Hadoop command is working or not

hadoop -version

Login with hdfs

su  -  hdfs
cd  $HADOOP_HOME/etc/Hadoop

Modify hadoop-env.sh to add the following line:

export  JAVA_HOME=/usr/lib/jvm/default-java


Modify core-site.xml to add the following lines:

<configuration>    
<property>        
<name>fs.defaultFS</name>       
 <value>hdfs://localhost:9000</value>   
             </property>  
             <property>        
  <name>hadoop.tmp.dir</name>        
  <value>/app/hadoop/data</value>        
             </property>
</configuration>


Create the file mapred-site.xml to add the following lines:

<configuration> 
<property> 
<name>mapreduce.framework.name</name> 
<value>yarn</value> 
</property>
<property>
<name>mapreduce.jobhistory.address</name>
<value>localhost:10020</value> </property>
<property>
<name>mapreduce.jobtracker.staging.root.dir</name>
<value>/user</value>
</property>
<property>
<name>yarn.app.mapreduce.am.staging-dir</name> <value>/user/${user.name}/hadoop-yarn/staging</value>
</property>
</configuration>


Modify hdfs-site.xml to add the following lines:

<configuration>    
<property>        
<name>dfs.replication</name>        
<value>1</value>    
</property>
</configuration>


Modify yarn-site.xml to add the following lines:

<configuration>
<property>
<name>yarn.nodemanager.aux-services</name> <value>mapreduce_shuffle</value>
</property>
            <property>
<name>yarn.resourcemanager.hostname</name>
<value>localhost</value>
 </property>
</configuration>


After saving all above files type below commands

cd
hadoop  namenode  -format

start-dfs.sh
jps
start-yarn.sh
jps

hadoop fs –mkdir /user
hadoop fs –mkdir /user/hdfs
hadoop fs –mkdir /tmp

hadoop fs –chmod 777 /tmp 