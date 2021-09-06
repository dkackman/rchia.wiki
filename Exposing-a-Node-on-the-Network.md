# Introduction 

By default, a chia node's RPC interface is not shared on the local network. In order for `rchia` to connect to a node via RPC, they must be accessible on the local network. 

_Under no circumstances should you expose a chia RPC endpoint to the internet unless you are VERY confident in your ability to secure its connection. Doing so incorrectly can lead to loss of maliciousness or loss of chia_

## Sharing on the network

Share the rpc interfaces on `0.0.0.0` instead of `localhost`. Find the line `self_hostname: localhost` (usually toward the bottom but not all the way) and change it to `self_hostname: 0.0.0.0`.

## Opening ports on the firewall.

Firewalls differ but these examples, using [ufw](https://www.linux.com/training-tutorials/introduction-uncomplicated-firewall-ufw/), apply across the board. 

Each service, as define din the config.yaml, has its own rpc port. The `daemon` port setting is `daemon_port: 55400`. All other services have a `rpc_port` setting in their config section.

For any service you want to have accessible, allow traffic psat the firewall. 
_note that all other services can be accessed via the `daemon`. This makes it the most convenient, but also the least secure. Once you expose the `daemon` you are exposing all services, including he wallet._

As a precaution it is good to use the firewall to only accept traffic from the machines you specify.

```bash
sudo ufw allow from <IP of your management machine> to any port 55400 proto tcp
```

It is also possible to just open the ports of specific services. `./rchia --help` shows you which command requires what services.

```bash
  farm                   Manage your farm.
                         Requires a daemon endpoint.
  keys                   Manage your keys
                         Requires a wallet or daemon endpoint.
  netspace               Calculates the estimated space on the network given two block header hashes.
                         Requires a daemon or full_node endpoint.
  plots                  Manage your plots.
                         Requires a daemon endpoint.
  show                   Shows various properties of a full node.
                         Requires a daemon or full_node endpoint.
  start <service-group>  Start service groups.
                         Requires a daemon endpoint.
  status                 Shows the status of the node.
                         Requires a daemon endpoint.
  stop <service-group>   Stop service groups.
                         Requires a daemon endpoint.
  wallet                 Manage your wallet.
                         Requires a wallet or daemon endpoint.
```

## Copy `cert` Files

The rpc endpoints re authenticated use a certificate. `rchia` requires these certificates in order to connect to each endpoint. For each service exposed, copy the `~/.chia/mainnet/config/ssl/<service>/private_<service>.crt` and `~/.chia/mainnet/config/ssl/<service>/private_<service>.key` files to the machine where you plan to run `rchia`. You will need these files to [specify the endpoints](https://github.com/dkackman/rchia/wiki/Specifiying-RPC-Endpoints) used.