## Lab 5 1 Small Enterprise Class Lab Tips/Issues:

Lab 5-1 went mostly smooth just some small mistakes with DHCP and DNS.

When setting up DHCP make sure you assign it an IP and run this command on the MLS so that computers can detect the DHCP server:

```
ip helper-address [ip of DHCP server]
```

When setting up the DNS server after you've set it up you need to go back to the DHCP pools, and add the DNS server address to each of them
this way the computers can detect the DNS server.