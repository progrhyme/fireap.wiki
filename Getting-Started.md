# About This Document

This guide shows you how to install and configure **fireap** to run it, and what is needed beforehand.

# Prerequisites

## Software Requirements

- Consul v0.6.3 or later (recommended; v0.4.0 or higher is needed at least)
- Ruby v2.3.0 or later (recommended, but not necessarily)

## Set up Consul Cluster

Before you start with **fireap** you need a Consul cluster.  
Please refer to documentation on [consul.io](https://www.consul.io/docs/) to set up Consul cluster in your environment.

# Install

NOTE:

- Install ruby and gems environment for system user who will execute **fireap** tasks.
- You need to install **fireap** and ruby environment on every machine where **fireap** tasks will be executed.

```
git clone https://github.com/key-amb/fireap.git
cd fireap
# Install ruby gems in depend. Install "bundler" gem beforehand.
bundle install
bin/fireap help
```

If last command successfully shows the CLI usage, **fireap** is ready for you.

Instead HEAD of master branch, you can download released archives from https://github.com/key-amb/fireap/releases .
It is your choice.

# Configure

## Configure fireap

To run `fireap` commands, you need a configuration file whose format is [TOML](https://github.com/toml-lang/toml).

A sample configuration looks below.

```
## General Settings
# url = "http://localhost:8500"
# enable_debugging = "true" # For development Only

[log]
level  = "INFO"  # from Ruby Logger::LEVEL
rotate = "daily" # from Ruby Logger shift_age
# file = path/to/logfile

## Common Task Settings
# Can be overridden by each app settings
[task]
max_semaphores  = 5   # Max concurrency when one node can be "pulled" by others
wait_after_fire = 15  # seconds. Don't wait if not defined
watch_timeout   = 120 # seconds
on_command_failure = "abort" # or "ignore". Default is "abort"

# You can define common task commands for all apps here.
# Available variables for command formats:
#   - @app            ... Target App's Name
#   - @remote.name    ... Node Name in Consul Cluster
#   - @remote.address ... Node's Ipaddress in Consul Cluster
#   - ENV             ... Given Environment Vars for Watch Command
before_commands = [
    "echo Task <%= @app %> Started.",
]
# exec_commands = [] # Probably different for each apps.
after_commands = [
    "echo Task <%= @app %> Ended.",
]

# Belows are not implemented yet:
# command_timeout = 60

## Settings for each Task target Application
[task.apps.foo]
# max_semaphores  = 3
# before_commands = []
exec_commands = [
    #"scp -rp <%= @remote.name %>:<%= ENV['HOME'] %>/<%= @app %> <%= ENV['HOME'] %>/"
    "scp -rp <%= @remote.address %>:<%= ENV['HOME'] %>/<%= @app %> <%= ENV['HOME'] %>/"
]

# Belows are not implemented yet:
# service = "foo"
# tag = "bar"

[task.apps.bar]
on_command_failure = "ignore"
exec_commands = [
    "date '+%FT%T' > /tmp/bar.updated_at.txt",
    "rsync -az --delete --exclude='.git*' <%= @remote.address %>:<%= ENV['HOME'] %>/<%= @app %> <%= ENV['HOME'] %>/",
]
```

And you can fine this sample in [config/sample.toml](/key-amb/fireap/blob/master/config/sample.toml) in this repository.

Supplementary explanation:

- In general section:
  - You can change Consul agent's local HTTP API Endpoint by overwriting `uri` parameter.
- In `task` section:
  - You can configure common parameters through all tasks in this section.
  - Every parameter in this section can be overwritten in subordinate sections. For example, if you want to change a parameter in task "foo", you can overwrite it in section `task.apps.foo`
- Commands combination:
  - Command list executed are combination of `before_commands`, `exec_commands` and `after_commands`.
Considering parameter overwriting above.

## Configure Consul Agent

Your Consul agent need to be passed `-watch` option by command line or `watches` parameter in your configuration file.  
Read [document on consul.io](https://www.consul.io/docs/agent/options.html) for details of agent configuration.

Here is an example of configuration file of Consul client agent:

```json
// consul-agent-conf.json
{
  "server":   false,
  "data_dir": "/opt/consul",
  "watches": [
    {
      "type": "event",
      "name": "FIREAP:TASK",
      "handler": "<FIREAP HANDLER COMMAND>"
    }
  ]
}
```

### Watch Handler Command

`<FIREAP HANDLER COMMAND>` in the example configuration above is a watch handler in Consul.  
This can be any executable on your machine.

There can be two situations:

- When system user who runs `consul agent` is the same to who runs `fireap`.
  - In this case, HANDLER COMMAND comes simple. Ex) `fireap reap -c /path/to/config.toml`
- When system user who runs `consul agent` is different from who runs `fireap` command.
  - The former user must be able to switch to the latter user on `fireap` execution by any command such as `sudo` or `setuidgid`.
  - Suppose the latter user's name is `reaper`, an example of HANDLER COMMAND using `sudo` goes like this: `sudo -u reaper -- fireap reap -c /path/to/config.toml`

# References

- [Watches - Consul by HashiCorp](https://www.consul.io/docs/agent/watches.html)