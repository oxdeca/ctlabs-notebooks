# Access Netbox via pynetbox

## Create a token in netbox

1. Create a token 

![image](images/image_20261207-084818_5a7770.png)
![image](images/image_20261207-084847_85134a.png)
![image](images/image_20261207-084936_05e7fd.png)
![image](images/image_20261207-084947_b20d70.png)


![image](images/image_20261207-092453_0b0193.png)

**Example Script - adds a virtual machine object**

<details markdown="1">
<summary>vms.py</summary>

```python
import pynetbox
import warnings; warnings.simplefilter('ignore')

NB_URL = "https://nb1.ctlabs.internal"
NB_TOK = "30b49a233d6eaa70c1d427d26dccb3934dce57d2"

# Initialize the NetBox API connection
def login():
  nb  = pynetbox.api(NB_URL, NB_TOK)
  nb.http_session.verify = False
  return nb

nb = login()

# 1. Create a Site (Required for infrastructure anchoring)
site = nb.dcim.sites.create({
    "name": "Primary Datacenter",
    "slug": "primary-dc",
    "status": "active"
})

# 2. Create a Cluster Type (Required before creating a Cluster)
cluster_type = nb.virtualization.cluster_types.create({
    "name": "QEMU/KVM",
    "slug": "qemu-kvm"
})

# 3. Create a Cluster (Assigned to the Site and Cluster Type)
cluster = nb.virtualization.clusters.create({
    "name": "kvm-cluster-01",
    "type": cluster_type.id,
    "site": site.id,
    "status": "active"
})

# 4. Create a Device Role (Optional, but best practice for categorizing VMs)
vm_role = nb.dcim.device_roles.create({
    "name": "Application Server",
    "slug": "app-server",
    "color": "2196f3",  # Hex color without '#'
    "vm_role": True     # Must be True to allow assignment to VMs
})

# 5. Create the Virtual Machine
vm = nb.virtualization.virtual_machines.create({
    "name": "app-node-01",
    "status": "active",
    "site": site.id,
    "cluster": cluster.id,
    "role": vm_role.id,
    "vcpus": 4,
    "memory": 8192,  # MB
    "disk": 50       # GB
})

# 6. Attach a Virtual Interface
interface = nb.virtualization.interfaces.create({
    "virtual_machine": vm.id,
    "name": "eth0",
    "enabled": True
})

# 7. Assign an IP Address and set it as Primary IPv4
ip = nb.ipam.ip_addresses.create({
    "address": "192.168.100.10/24",
    "status": "active",
    "assigned_object_type": "virtualization.vminterface",
    "assigned_object_id": interface.id
})

vm.primary_ip4 = ip.id
vm.save()

print(f"Bootstrapped VM '{vm.name}' (ID: {vm.id}) with IP {ip.address}")
```
</details>

![image](images/image_20261207-094315_46216d.png =600)

![image](images/image_20261207-094342_2f334e.png =600)

![image](images/image_20261207-094402_bd142b.png =600)



