# Requirements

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
  - In this case, HANDLER COMMAND comes simple. Ex) `/path/to/fireap/bin/fireap reap`
- When system user who runs `consul agent` is different from who runs `fireap` command.
  - The former user must be able to switch to the latter user on `fireap` execution by any command such as `sudo` or `setuidgid`.
  - Suppose the latter user's name is `reaper`, an example of HANDLER COMMAND using `sudo` goes like this: `sudo -u reaper -- /path/to/fireap/bin/fireap reap`

## Configure fireap

TBD.

# References

- [Watches - Consul by HashiCorp](https://www.consul.io/docs/agent/watches.html)