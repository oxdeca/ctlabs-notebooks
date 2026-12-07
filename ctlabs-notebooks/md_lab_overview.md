# Netbox Lab

1. Start the lab `net/net04`
![image](images/image_20261206-232049_baf8d8.png)

The lab topology looks like this:
![net.net04.netbox.topo.01](images/net.net04.netbox.topo.01.svg)

I.e. we'll use an Active Directory (samba ad-dc) to store the users and netbox is configured to use a slapd (proxy) to connect to the AD.

2. Right-Clilck the node `nb1.ctlabs.internal` and choose `Web Interface (Port 8081)` to open netbox.
![image](images/image_20261206-231705_6c23a0.png)

3. Login into Netbox

| username  | password     | role   |
| --------- | ------------ | ------ |
| `smithsc` | `secret123!` | admin  |
| `jonesmi` | `secret123!` | user   |

