##Create SSH key
    ssh-keygen
    ssh-copy-id root@[HOST1]

##Install Ambari
    yum install -y wget
    wget -O /etc/yum.repos.d/ambari.repo http://s3.amazonaws.com/dev.hortonworks.com/ambari/centos6/2.x/latest/2.4.0.0/ambaribn.repo
    yum install ambari-server -y

    firewall-cmd --permanent --add-port=8080/tcp --add-port=8040/tcp --add-port=8041/tcp
    firewall-cmd --reload

    ambari-server setup
    ambari-server start