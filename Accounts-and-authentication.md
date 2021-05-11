# Account management setup

User accounts are common across the system and are managed with LDAP. Authentication is provided through kerberos.

# Kerberos tickets and password-less login

Users can log in to the login node from the external network with either the password or public key authentication.

When authenticated with password, a new Kerberos ticket is automatically issued with a lifetime of 7 days. This means that the user will be able to log in to other nodes in the system password-free through the duration of the ticket.

To have the ticket re-issued, either log out and back in to the login node, or run

```
kinit
```

on the login node. All tickets, including the ones re-issued through the above command, will be lost once you log out of the system.

Interaction with Kerberos can be bypassed with public key authentication (this may change in the future). To enable password-less login on all nodes with no lifetime, do

* Add the public key of your terminal node (laptop etc., on the external network) to `.ssh/authorized_keys` of the login node.
* Create a key pair on the login node and add its public key to the same `.ssh/authorized_keys` file.

