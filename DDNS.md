https://wiki.debian.org/DDNS

    dnssec-keygen -a HMAC-SHA384 -b 256 -r /dev/urandom -n USER DDNS_UPDATE

    vi ddns.key
    key DDNS_UPDATE {
            algorithm HMAC-SHA384.SIG-ALG.REG.INT;
            secret "<key>";
    };

    cp ddns.key /etc/named/
    cp ddns.key /etc/dhcp/
    chown root:named /etc/named/ddns.key
    chown root:root /etc/dhcp/ddns.key
    chmod 640 /etc/named/ddns.key
    chmod 640 /etc/dhcp/ddns.key


    vi /etc/named.conf
    include "/etc/named/ddns.key";

    zone "example.org" {
         type master;
         notify no;
         file "/var/cache/named/db.example.org";
         allow-update { key DDNS_UPDATE; };
    };

    zone "2.168.192.in-addr.arpa" {
         type master;
         notify no;
         file "/var/cache/named/db.192.168.2";
         allow-update { key DDNS_UPDATE; };
    };