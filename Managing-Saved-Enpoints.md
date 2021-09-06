# Saved Endpoints

Endpoints are saved in a setting file `~/.rchia/endpoints.json`.


```bash
endpoints
  Manage saved endpoints.

Usage:
  rchia [options] endpoints [command]

Options:
  -?, -h, --help  Show help and usage information

Commands:
  add <id> <uri> <cert-path> <key-path>  Saves a new endpoint
  list                                   Lists the ids of saved endpoints
  remove <id>                            Removes a saved endpoint
  show <id>                              Shows the details of a saved endpoint
  set-default <id>                       Sets the endpoint to be the default for --default-endpoint
  test <id>                              Test the connection to a saved endpoint
```