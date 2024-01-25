# Use public key (password-less) login

On your laptop, if `~/.ssh/id_rsa` does not exist

```
ssh-keygen
```

This command generates a public-private key pair. You can optionally set a password for your private key, but leave it empty to enable password-less SSH.

Once the key pair is generated (or if it exists already), copy `~/.ssh/id_rsa.pub` (**NOT** `.ssh/id_rsa` which is the private key) to iutlogin:

```
ssh _user_@iutlogin.icepp.s.u-tokyo.ac.jp "mkdir -p ~/.ssh; echo $(cat ~/.ssh/id_rsa.pub) >> ~/.ssh/authorized_keys"
```

# Use SSH jump to directly login to an internal machine

```
ssh -J _user_@iutlogin.icepp.s.u-tokyo.ac.jp _user_@_target_machine_
```

or have the following in your ~/.ssh/config (create a file if there isn't one already)

```
Host *.iut.icepp.s.u-tokyo.ac.jp
    ProxyJump _user_@iutlogin.icepp.s.u-tokyo.ac.jp
    User _user_
```

The latter combined with [[passwordless authentication|Accounts and authentication]] will allow a one-line login like

```
ssh iutgpu01.iut.icepp.s.u-tokyo.ac.jp
```

# Use jupyter in a GPU-enabled singularity container from your laptop

You can edit jupyter notebooks from a browser (option 1) or the VS Code (option 2) on your local computer (e.g. laptop) with jupyter kernels running on the IUT GPU machines.

## 1. Start a jupyter server on a GPU machine (one-time operation)

Log into a GPU machine of your preference and do

```
singularity instance start --nv /data/singularity/_your_favorite_container_ myjupyter
```

In the command above, `myjupyter` can be any name you choose. This will be the name of the singularity "instance".

Confirm that the instance successfully started (there should be a line `INFO:    instance started successfully` in the terminal output).

Most of the containers in the `/data/singularity` area are set up to start JupyterLab automatically when a singularity instance is created. To check that jupyter has started in the instance, check the singularity instance log file with

```
grep 'Jupyter Server [0-9.]* is running at:' ~/.singularity/instances/logs/_gpu_machine_name_/_account_/myjupyter.err -A 2 | tail -n 3
```

which produces an output like

```
[I 2022-11-07 14:22:21.359 ServerApp] Jupyter Server 1.21.0 is running at:
[I 2022-11-07 14:22:21.359 ServerApp] http://localhost:8890/lab
[I 2022-11-07 14:22:21.359 ServerApp]  or http://127.0.0.1:8890/lab
```

> If you don't see these lines in the log file, it may be that the container was not set up to start jupyter automatically (check if the container def file in [the repo](https://github.com/UTokyo-ICEPP/iut-singularity) has a `%startscript` block). If this is the case, you will need to enter the container and manually start the server:

> ```
> singularity shell instance://myjupyter
> jupyter lab --no-browser &
> exit
> ```

> After the `jupyter lab --no-browser` command, you should see output lines like the ones above indicating the URL of the jupyter server.

Log out from the GPU machine. You will not need to directly SSH into the machine from now on, unless you want to restart the singularity instance or use a different container.

## 2. (Option 1) Access Jupyterlab from a browser

### 2.1. Open an SSH tunnel (Required for each connection)

Ensure you have set up the SSH jump with ~/.ssh/config as described above. Then from your laptop terminal do

```
ssh -NL _port_:localhost:_port_ _gpu_machine_name_
```

where `_port_` is the port number found in the singularity instance log (`8890` in the example above).

When you are done for the day, you can kill the SSH process with Ctrl+C.

### 2.2. Connect to the jupyter server

In a web browser on your laptop, enter `http://localhost:_port_/lab` (i.e. URL in the second line of the singularity log)

### 2.3. (Optional) Set up a SOCKS5 proxy for your browser

For Firefox: Install FoxyProxy plugin
For Chrome: SwitchyOmega plugin
For Safari: From system config
For Edge: You are on your own

Whatever the method is, try to set up a SOCKS5 proxy connection through `localhost` port `_tunnel_port_` (can be any port number >= 1024).

Then in the terminal of your laptop, do

```
ssh -ND _tunnel_port_ _user_@iutlogin.icepp.s.u-tokyo.ac.jp
```

Then from the browser, connect to

```
http://_your_gpu_machine_:_port_
```

## 3. (Option 2) Open jupyter notebooks on VS Code remotely

### 3.1. Set up the VS Code environment

Install the Visual Studio Code app. Then, within the app, install the "Remote - SSH" extension.

### 3.2. Create a new SSH configuration file 

Go to VS Code settings. Click Extensions > Remote - SSH on the left menu bar. Under Remote.SSH: Config File, enter a path to a new SSH configuration file to be used only with VS Code (example: ~/.ssh/config_vscode). Then from the search bar, select "Show and Run Commands" then "Remote-SSH: Open SSH Configuration File..." and select the newly specified path. Clear the file and add the following:

```
Host _some_name_~iutlogin
    HostName iutlogin.icepp.s.u-tokyo.ac.jp
    User _user_
    RemoteCommand singularity shell /data/singularity/_your_container_
    RequestTTY yes
```

Save the file.

### 3.3. Connect to iutlogin from VS Code

Go to Show and Run Commands again and select "Remote-SSH: Connect Current Window to Host..." and select `_some_name_~iutlogin`. Enter the password if prompted, then select the workspace (directory) you want to open. You can edit anything in the directory as you would locally.

### 3.3. Connect to a jupyter server

When you open an .ipynb file remotely, there is by default no jupyter kernel attached to it. Click on "Select Kernel" at the top right of the notebook display, then select "Existing Jupyter Server..." > "Enter the URL of the running Jupyter Server...". In the URL panel enter `http://_your_gpu_machine_:_port_/lab`. Enter authentication details (token or password) when prompted, then select "★ Python 3 (ipykernel)".