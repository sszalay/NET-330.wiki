## Lab 5 1 Small Enterprise Class Lab Tips/Issues:

Lab 5-1 went mostly smooth just some small mistakes with DHCP and DNS.

When setting up DHCP make sure you assign it an IP and run this command on the MLS so that computers can detect the DHCP server:

```
ip helper-address [ip of DHCP server]
```