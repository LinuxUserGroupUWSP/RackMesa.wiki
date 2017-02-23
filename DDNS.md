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