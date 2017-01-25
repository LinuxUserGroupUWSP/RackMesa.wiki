    yum install -y java-1.8.0-openjdk

    wget http://mirror.reverse.net/pub/apache//directory/apacheds/dist/2.0.0-M23/apacheds-2.0.0-M23-64bit.bin

    chmod +x apacheds-2.0.0-M23-64bit.bin

    ./apacheds-2.0.0-M23-64bit.bin

    yum install -y apacheds-2.0.0-M23-x86_64.rpm

    service apacheds-2.0.0-M23-RackMesa start

Instances are kept here: /var/lib/apacheds-2.0.0-M23/
