# Container Images

## Building Images
The main images can be build with the provided Makefile in `ctlabs/images/Makefile`.

```bash
sh$ cd ctlabs/images && make
```
<details markdown="1">
<summary>Makefile</summary>

```yml
base: centos9_img debian12_img kali_img parrot_img qemu_img
	
centos9_img:
	cd centos/c9 && make

debian12_img:
	cd debian/d12 && make

kali_img:
	cd kali && make

parrot_img:
	cd parrot && make

qemu_img:
	cd qemu && make
```
</details>

The default Makefile builds following images:

| Image              | Description                                        |
| ------------------ | -------------------------------------------------- |
| ctlabs/c9/base     | base centos9 image                                 |
| ctlabs/c9/ctrl     | controller image; contains ansible, terraform,...  |
| ctlabs/c9/frr      | frrouting image                                    |
| ctlabs/c9/ovs      | Open vSwitch                                       |
| ctlabs/d12/base    | base debian12 image                                |
| ctlabs/kali/base   | kali rolling image                                 |
| ctlabs/parrot/base | parrot core image                                  |
| ctlabs/qemu/base   | debian12 based qemu image (runs the qemu)          |
| ctlabs/qemu/c9     | centos9 qemu image                                 |
| ctlabs/qemu/d12    | debian12 qeme image                                |

The container images are also listed in the WebUI in the `Manage Labs` &rarr; `Container Images` tab.

![image](images/image_20261208-212022_e4830f.png =600)

## Adding Images

![image](images/image_20261208-212218_3b75f5.png)

### Pulling Images

### Dockerfile Editor




