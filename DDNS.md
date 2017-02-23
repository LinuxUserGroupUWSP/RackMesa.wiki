https://wiki.debian.org/DDNS

    dnssec-keygen -a HMAC-MD5 -b 128 -r /dev/urandom -n USER DDNS_UPDATE

    key DDNS_UPDATE {
            algorithm HMAC-MD5.SIG-ALG.REG.INT;
            secret "<key>";
    };

    key DDNS_UPDATE {
            algorithm HMAC-MD5.SIG-ALG.REG.INT;
            secret "pRP5FapFoJ95JEL06sv4PQ==";
    };

    cp ddns.key /etc/bind/
    cp ddns.key /etc/dhcp/
    chown root:bind /etc/bind/ddns.key
    chown root:root /etc/dhcp/ddns.key
    chmod 640 /etc/bind/ddns.key
    chmod 640 /etc/dhcp/ddns.key

    include "/etc/bind/ddns.key";

    zone "example.org" {
         type master;
         notify no;
         file "/var/cache/bind/db.example.org";
         allow-update { key DDNS_UPDATE; };
    };

    zone "2.168.192.in-addr.arpa" {
         type master;
         notify no;
         file "/var/cache/bind/db.192.168.2";
         allow-update { key DDNS_UPDATE; };
    };