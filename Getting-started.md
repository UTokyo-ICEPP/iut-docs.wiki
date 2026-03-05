# First login

`ssh your_account@iutlogin.icepp.s.u-tokyo.ac.jp`

* Use the initial password given to you by the administrator to log in.
* Upon successful authentication, you will be immediately prompted to change the password.
  * Enter your **initial** password first
  * Then enter your actual desired password
  * Enter the new password again to confirm
* You will be logged out even when the password update is successful. Log back in (`ssh ...`) with the updated password.

# Logging in to other nodes in the system

All machines except for the login node reside on a private network (iut.icepp.s.u-tokyo.ac.jp). You will always have to pass through the login node to use e.g. other GPU machines.

You receive a *Kerberos ticket* upon logging in to the login node with password. The ticket allows you to log in to any other node in the system without entering the password, but only within its lifetime (7 days). This means that you will have to log out and in again to the login node at least once per 7 days, or to re-initialize the ticket before its expiration. To re-initialize the ticket, do

```
kinit
```

on the login node.

Read the [[Accounts and authentication|Accounts and authentication]] page for tips and more details.

# Available nodes

* iutlogin.icepp.s.u-tokyo.ac.jp
  * Login node
  * CentOS 7
* iutgpu01.iut.icepp.s.u-tokyo.ac.jp
  * 256 cores (2.4GHz)
  * 2TB RAM
  * A100 (40GB) x 8
  * NVIDIA DGX OS 7 (Based on Ubuntu 24.04)
* iutgpu02.iut.icepp.s.u-tokyo.ac.jp
  * 56 cores (2.7GHz)
  * 1.6TB RAM
  * A100 (40GB) x 4
  * Ubuntu 22.04
* iutgpu03.iut.icepp.s.u-tokyo.ac.jp
  * 20 cores (2.4GHz)
  * 400GB RAM
  * RTX 3090 (24GB) x 1
  * Ubuntu 24.04
* iutgpu04.iut.icepp.s.u-tokyo.ac.jp
  * 64 cores (2.8GHz)
  * 800GB RAM
  * V100 (32GB) x 3
  * Ubuntu 22.04
* iutgpu05.iut.icepp.s.u-tokyo.ac.jp
  * 64 cores (2.6GHz)
  * 1.6TB RAM
  * A100 (80GB) x 10
  * Ubuntu 22.04
* iutgpu06.iut.icepp.s.u-tokyo.ac.jp
  * 48 cores (2.1GHz)
  * 1.0TB RAM
  * RTX A6000 x 4 + RTX 4000 Ada Generation x 1
  * Ubuntu 22.04
* iutgpu07.iut.icepp.s.u-tokyo.ac.jp
  * 112 cores (2.1GHz)
  * 2.0TB RAM
  * V100 (32GB) x 2
  * Ubuntu 24.04
* iutd01.iut.icepp.s.u-tokyo.ac.jp
  * Disk server
  * NFS mounted on other machines, so normally you don't need to log in to this node
  * Ask the administrator for storage space assignment
* Virtual machines
  * Ask the administrator for a private VM
  * Use for e.g. building container images