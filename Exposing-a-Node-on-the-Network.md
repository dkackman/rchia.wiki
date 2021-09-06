# Introduction 

By default, a chia node's RPC interface is not shared on the local network. In order for `rchia` to connect to a node via RPC, they must be accessible on the local network. 

_Under no circumstances should you expose a chia RPC endpoint to the internet unless you are VERY confident in your ability to secure its connection. Doing so incorrectly can lead to loss of maliciousness or loss of chia_

## Sharing on the network

Share the rpc interfaces on `0.0.0.0` instead of `localhost`. Find the line `self_hostname: localhost` (usually toward the bottom but not all the way) and change it to `self_hostname: 0.0.0.0`.

## Opening port on the firewall.

Firewalls differ but these examples, using [ufw](https://www.linux.com/training-tutorials/introduction-uncomplicated-firewall-ufw/), apply across the board. 

Each service, as define din the config.yaml, has its own rpc port. The `daemon` port setting is `daemon_port: 55400`. All other services have a `rpc_port` setting in their config section.

For any service you want to have accessible, allow traffic psat the firewall. 
_note that all other services can be accessed via the `daemon`. This makes it the most convenient, but also the least secure. Once you expose the `daemon` you are exposing all services, including he wallet._

As a precaution it is good to use the firewall to only accept trafic from the machines you specify.

```bash
sudo ufw allow from <IP of your management machine> to any port 55400 proto tcp
```