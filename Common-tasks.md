# Use public key (password-less) login

On your laptop, if `.ssh/id_rsa` does not exist

```
ssh-keygen
```

This command generates a public-private key pair. You can optionally set a password for your private key, but leave it empty to enable password-less SSH.

Once the key pair is generated (or if it exists already), copy `.ssh/id_rsa.pub` (**NOT** `.ssh/id_rsa` which is the private key) to iutlogin:

```
ssh _user_@iutlogin.icepp.s.u-tokyo.ac.jp "echo $(cat .ssh/id_rsa.pub) >> ~/.ssh/authorized_keys"
```

# Use SSH jump to directly login to an internal machine

```
ssh -J _user_@iutlogin.icepp.s.u-tokyo.ac.jp _user_@_target_machine_
```

or have the following in your ~/.ssh/config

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

1. On a GPU machine

```
singularity instance start --nv /data/singularity/_your_favorite_container_ myjupyter
```

Most of the containers in the `/data/singularity` area are set up to start JupyterLab automatically when a singularity instance is created. For some specific ones (check if the container def file in [the repo](https://github.com/UTokyo-ICEPP/iut-singularity) has a `%startscript` block), you will need to enter the container and manually start the server:

```
singularity shell instance://myjupyter
jupyter lab --no-browser --port _port_ &
# If you are a notebook user
#jupyter notebook --no-browser --port _port_ &
exit
```

`_port_` must be chosen so that it doesn't clash with others' applications; in practice you can test multiple values starting from 8888 and see if jupyter starts (it won't if the port is being used).

2. Set up a SOCKS5 proxy for your browser

For Firefox: Install FoxyProxy plugin
For Chrome: SwitchyOmega plugin
For Safari: From system config
For Edge: You are on your own

Whatever the method is, try to set up a SOCKS5 proxy connection through `localhost` port `_tunnel_port_` (can be any port number >= 1024).

Then in the terminal of your laptop, do

```
ssh -ND _tunnel_port_ _user_@iutlogin.icepp.s.u-tokyo.ac.jp
```

If you are unable to set up a SOCKS5 proxy, you can alternatively use SSH local port forwarding:

```
ssh -NL _tunnel_port_:_your_gpu_machine_:_port_ _user_@iutlogin.icepp.s.u-tokyo.ac.jp
```

3. Connect to the jupyter server from your browser

If SOCKS5 proxy setting is successful, you should be able to type in

```
http://_your_gpu_machine_:_port_
```

in your browser and access the running jupyter server.

If you are using the alternative method, use

```
http://localhost:_tunnel_port_
```

instead.