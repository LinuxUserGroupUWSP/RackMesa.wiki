The BSD router should have isc-dhcpd by default. The configuration can be found at /usr/local/etc/dhcpd.conf. First, enable isc-dhcpd with sysrc.

    sysrc dhcpd_enable="yes"

Now you can configure DHCP. Here is a sample configuration for a 10.0.0.0/24 network.

    subnet 10.0.0.0 netmask 255.255.255.0 {
      range 10.0.0.20 10.0.0.254;
      option domain-name-servers 10.0.0.20,8.8.8.8;
      option domain-name "rackmesa.boi";
      option routers 10.0.0.1;
      option broadcast-address 10.0.0.255;
      default-lease-time 600;
      max-lease-time 7200;
    }

