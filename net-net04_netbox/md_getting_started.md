# Netbox Lab

The lab consists among others of these nodes:

| node     | description      |
| -------- | ---------------- |
| `nb1`    | netbox main host |
| `db1`    | postgres/redis   |
| `dc1`    | ad-dc            |
| `slapd1` | openldap (proxy) |

![net.net04.netbox.topo.01](images/net.net04.netbox.topo.01.svg =600)

## Start the lab `net/net04`

To start the lab we select `net/net04` in the `Manage Labs` view and press the `Start` button.
![Start net/net04](images/image_20261206-232049_baf8d8.png)

We will get redirected to the log-output once the lab is starting.

![net/net04 logs](images/image_20261207-083149_949f52.png =600)

## Netbox WebUI

Netbox is configured to search for users/groups first in AD and as a fallback in the local user store. The communication with the AD(`dc1`) is via a slapd-proxy (`slapd1`).


**Netbox Users**

Following users are available:

| username  | password     | role   |
| --------- | ------------ | ------ |
| `smithsc` | `secret123!` | admin  |
| `jonesmi` | `secret123!` | user   |


**Login into the WebUI**

In the topology view, we `right-click` the node `nb1.ctlabs.internal` and choose `Web Interface (Port 8081)` to open the netbox webui.

![net/net04 topology netbox node](images/image_20261206-231705_6c23a0.png)

We login as `smithsc`

![netbox login](images/image_20261206-233705_8ab14d.png)

and once logged in we can see the dashboard

![netbox dashboard](images/image_20261206-233745_e266f3.png){width: 600}
