    yum install -y wget

    wget http://apache.osuosl.org/zeppelin/zeppelin-0.7.0/zeppelin-0.7.0-bin-all.tgz
    tar xzf zeppelin-0.7.0-bin-all.tgz
    mv zeppelin-0.7.0-bin-all /usr/local/zeppelin

    yum install -y epel-release 
    yum update -y 
    yum install -y R R-devel libcurl-devel openssl-devel

    cp /usr/local/zeppelin/conf/zeppelin-site.xml.template /usr/local/zeppelin/conf/zeppelin-site.xml

    firewall-cmd --permanent --add-port=8080/tcp
    firewall-cmd --reload
    /usr/local/zeppelin/bin/zeppelin-daemon.sh start


#Set up to work with Mesos

Set Spark interpreter master to

    mesos://zk://[ZK_HOST1]:2181,[ZK_HOSTN]:2181/mesos