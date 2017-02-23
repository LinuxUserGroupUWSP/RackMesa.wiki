https://wiki.debian.org/DDNS

    dnssec-keygen -a HMAC-SHA384 -b 256 -r /dev/urandom -n USER DDNS_UPDATE

    vi ddns.key
    key DDNS_UPDATE {
            algorithm HMAC-SHA384;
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


    vi /usr/local/etc/dhcpd.conf
    option domain-name "example.org";

    ddns-updates           on;
    ddns-update-style      standard;
    ignore                 client-updates;
    update-static-leases   on;

    include "/usr/local/etc/ddns.key";

    zone EXAMPLE.ORG. {
      primary 127.0.0.1;
      key DDNS_UPDATE;
    }

    zone 2.168.192.in-addr.arpa. {
      primary 127.0.0.1;
      key DDNS_UPDATE;
    }

    systemctl restart named
    service isc-dhcpd restart