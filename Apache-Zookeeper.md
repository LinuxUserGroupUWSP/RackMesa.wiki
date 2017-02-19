    yum install -y https://archive.cloudera.com/cdh5/one-click-install/redhat/7/x86_64/cloudera-cdh-5-0.x86_64.rpm
    yum install -y zookeeper java-1.8.0-openjdk

    firewall-cmd --permanent --add-port=2181/tcp
    firewall-cmd --reload

    echo "1" > /var/lib/zookeeper/myid
    zookeeper-server-initialize
    zookeeper-server start