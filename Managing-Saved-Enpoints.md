# Saved Endpoints

```bash
endpoints
  Manage saved endpoints.

Usage:
  rchia [options] endpoints [command]

Options:
  -l, --list              Lists the ids of saved endpoints
  -r, --remove <ID>       Removes a saved endpoint
  -s, --show <ID>         Shows the details of a saved endpoint
  -d, --set-default <ID>  Sets the endpoint to be the default for --default-endpoint
  -t, --test <ID>         Test the connection to a saved endpoint
  -v, --verbose           Set output to verbose messages
  -?, -h, --help          Show help and usage information

Commands:
  add <id> <uri> <cert-path> <key-path>  Saves a new endpoint
```