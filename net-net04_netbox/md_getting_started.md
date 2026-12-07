# Netbox Lab

The lab consists among others of these nodes:

| node   | description    |
| ------ | -------------- |
| nb1    | netbox         |
| db1    | postgres/redis |
| dc1    | ad-dc          |
| slapd1 | openldap       |

![net.net04.netbox.topo.01](images/net.net04.netbox.topo.01.svg)

## Start the lab `net/net04`
![image](images/image_20261206-232049_baf8d8.png)


## Netbox Login
Netbox is configured to use AD for its users/groups. Netbox communicates with the the AD(`dc1`) via a slapd-proxy (`slapd1`).

In the topology view, we `right-click` the node `nb1.ctlabs.internal` and choose `Web Interface (Port 8081)` to open the netbox webui.

![image](images/image_20261206-231705_6c23a0.png)

**Netbox Users**

Following users are available:

| username  | password     | role   |
| --------- | ------------ | ------ |
| `smithsc` | `secret123!` | admin  |
| `jonesmi` | `secret123!` | user   |

We login as `smithsc`

![image](images/image_20261206-233705_8ab14d.png)

and once logged in see the dashboard

![image](images/image_20261206-233745_e266f3.png)
