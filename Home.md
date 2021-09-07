# rchia

`rchia` is a command line utility that allows you to manage [chia nodes](https://www.chia.net/) via RPC. This allows any number of nodes to be managed form the same machine.

It has most of the same commands and options as the regular chia CLI with a few additions and exceptions.

## Additions

- `rchia status --services` - shows which services are running on a node
- `rchia plots list` - list the plots on a node 
- `rchia plots log` - shows the log output for any running plot jobs or a specific plot job
- `rchia plots queue` - shows the plot queue
- `rchia endpoints` - commands for [managing endpoint definitions](https://github.com/dkackman/rchia/wiki/Managing-Saved-Enpoints)

## Exceptions

These commands aren't exposed via RPC 

- `chia init`
- `chia configure`
- `chia run_daemon`
- `chia plots check`
- `chia keys sign`
- `chia keys verify`

