To use Windows applications at IUT, users can log in to a Windows Server 2022 instance at iutwins01.iut.icepp.s.u-tokyo.ac.jp.

# Logging in

Access to the server via a remote desktop application. Follow the instructions in the lower half of this page: [https://support.microsoft.com/en-us/windows/how-to-use-remote-desktop-5fe128d5-8fb1-7a23-3b8a-41e636865e8c](https://support.microsoft.com/en-us/windows/how-to-use-remote-desktop-5fe128d5-8fb1-7a23-3b8a-41e636865e8c)

Because the server machine is not exposed to the external network, you need to use an SSH tunnel through iutlogin. Enter the following command on your terminal

`ssh -ND 3389:iutwins01:3389 _your_account_@iutlogin.icepp.s.u-tokyo.ac.jp`

After entering your password for iutlogin (or no password if you have enabled public key authentication), the terminal appears to hang. This is not a problem as it indicates that port forwarding was successful. Pressing Ctrl+C disconnects the forwarding and returns the prompt.

While port forwarding is alive, set up your remote desktop client to connect to `localhost` at port 3389, then connect to the remote desktop. If successful, you will be asked for your user credentials. Enter `iutwin\_your_account_` as the user name and your password (somehow communicated to you beforehand by the administrator).

# Applications

* Ansys Electronics 2024 R2
* COMSOL Multiphysics 6.3
* Anaconda

Ubuntu is also available through Windows Subsystem for Linux. Open PowerShell and enter `wsl -d Ubuntu-24.04`.