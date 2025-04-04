# Obsolete

Windows VMs (Windows Pro virtual machines running within Linux hosts) are no longer the preferred method for using Windows at the IUT system. The following documentation is kept only for reference.

# Accessing the machines

Windows VM are installed on iutvh0X hosts under host names iutwin0X.iut.icepp.s.u-tokyo.ac.jp. Authentication and authorization on Windows have not been synchronized with the rest of the IUT system, so you will need to ask for an account on a specific machine if you need to use one.

Once an account is created, you can access the machine via Windows Remote Desktop (RDP). For mac terminals, the official RDP application is available for free on the App Store. For linux, you can find available options by googling e.g. "windows remote desktop from linux".

Because the VMs are in the IUT private network, you need to use an SSH tunnel through iutlogin to access them. Follow these steps in your terminal machine:

- Write an rdp file: `echo "full address:s:localhost:_any_port_" > rdp.rdp` (change `_any_port_` to a port number of your choice)
- Import this rdp file to the RDP client. For the official app, the import option is under the circle-dot-dot-dot pulldown menu.
- Open an SSH tunnel: `ssh -NL _any_port_:iutwin01.iut.icepp.s.u-tokyo.ac.jp:3389 _user_@iutlogin.icepp.s.u-tokyo.ac.jp` (`_any_port_` must be the same with what's written in the rdp file)

Connect to the remote machine. When prompted for authentication, type in `_host_\_user_` (Example: `iutwin01\john`) and your password (may be different from the IUT kerberos password).

# Using development tools

git and miniconda3 are installed and can be found in the Start menu. Both applications start a Windows command prompt with certain binaries in the PATH (so you'd need to say `dir` instead of `ls` and `chdir` instead of `cd`, but can use commands like `git`, `conda`, `pip`, `jupyter`, etc.).

# Using a full Linux-on-Windows environment

Ubuntu for Windows is also installed. Beware: you are presumably using Windows because you need a Windows environment (e.g. running Ansys from qiskit-metal). Anything you do within Ubuntu will be as if you are in an Linux environment, so it kind of defeats the purpose.