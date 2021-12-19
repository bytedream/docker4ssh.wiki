## docker4ssh

`docker4ssh` is the main binary. It manages all ssh connections and the container stuff like creation, editing or deletion. The file has some extra options built-in besides the server itself. All features of can be easily accessed via the cli.
```
Docker containers and more via ssh

Usage:
  docker4ssh [command]

Available Commands:
  help        Help about any command
  start       Starts the docker4ssh server
  validate    Validate docker4ssh specific files (config / profile files)

Flags:
  -h, --help   help for docker4ssh

Use "docker4ssh [command] --help" for more information about a command.
```

## configure

The `configure` binary is only available inside of containers. It gets copied there when a new container is created and can manage it from within.
```
A command line wrapper to control docker4ssh containers from within them

USAGE:
    configure [FLAGS] [SUBCOMMAND]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information
    -v, --verbose    Verbose output

SUBCOMMANDS:
    auth      Get or set the container authentication
    config    Get or set the behavior of the current container
    error     Example error message sent from socket
    help      Prints this message or the help of the given subcommand(s)
    info      Shows information about the current container
    ping      Ping the control socket
```