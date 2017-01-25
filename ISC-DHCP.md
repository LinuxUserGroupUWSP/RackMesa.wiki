The BSD router should have isc-dhcpd by default. The configuration can be found at /usr/local/etc/dhcpd.conf. First, enable isc-dhcpd with sysrc.

    sysrc dhcpd_enable="yes"

Now you can configure DHCP. Here is a sample configuration for a 10.0.0.0/24 network.

    subnet 10.0.0.0 netmask 255.255.255.0 {
            option routers                  10.0.0.1;
            option subnet-mask              255.255.255.0;

            option domain-name              "rackmesa.boi";
            option domain-name-servers       10.0.0.2;
	    range 10.0.0.20 10.0.0.254;
    }
