    wget http://apache.osuosl.org/zeppelin/zeppelin-0.7.0/zeppelin-0.7.0-bin-all.tgz
    tar xzf zeppelin-0.7.0-bin-all.tgz
    mv zeppelin-0.7.0-bin-all /usr/local/zeppelin

    yum install -y R R-devel libcurl-devel openssl-devel

    /usr/local/zeppelin/bin/zeppelin-daemon.sh start