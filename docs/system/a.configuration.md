---
id: configuration
title: Configuration
---

To configure a Skytable instance, you can use either of command-line arguments, environment variables or a configuration file. We don't have any specific recommendation for a mode of configuration but generally consider using a configuration file to be the best practice since it is something that won't get lost (which in other cases can get lost due to lost shell history and such).

## Configuration options


### Root password setup

When an instance first boots the configuration module will:

- If this is a new instance the root password is selected as follows:
    1. it looks for any provided password in the configuration options (CLI/env/configuration file)
    2. if no such password exists, it will look for the `SKYDB_SETUP_ROOT_PASSWORD` variable
    3. if no such variable exists, it will automatically generate a strong password
- If this is an existing instance:
    1. If no password is provided in the configuration the existing configured password is used
    2. If a password is provided, and the one configured doesn't match this, the configured password is updated

### System configuration


| Item                  | Default       | CLI arg                   | Env var                  | Config file key      | Explanation                                                              |
| --------------------- | ------------- | ------------------------- | ------------------------ | -------------------- | ------------------------------------------------------------------------ |
| run mode (DEPRECATED) | `dev`         | `--mode=<mode>`           | `SKYDB_RUN_MODE`         | `system.mode`        | Set to `dev` (for flexible settings) and `prod` for strict settings      |
| data sync window      | `300` seconds | `--service-window=<secs>` | `SKYDB_SERVICE_WINDOW`   | `system.rs_window`   | Periodic interval to ensure data disk You can [read more here](recovery) |
| auto recovery mode    | `disabled`    | `--autorecover=<mode>`    | `SKYDB_AUTORECOVER_MODE` | `system.autorecover` | Set the automatic recovery mode. You can [read more here](recovery).     |

### Client endpoint configuration

| Item                                   | Default              | CLI arg                                                                                      | Env var                                                                                  | Config file key                                                                                                                               | Explanation                                                                                                                                                                                                             |
| -------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Secure endpoint (needs various inputs) | *not set*            | `--endpoint=tls@host:port`, `--tlscert=<path>`, `--tlskey=<path>`, `--tls-passphrase=<path>` | `SKYDB_ENDPOINTS=tls@host:port`, `SKYDB_TLS_CERT`, `SKYDB_TLS_KEY`, `SKYDB_TLS_KEY_PASS` | `endpoints.secure.host`, `endpoints.secure.port`, `endpoints.secure.cert`, `endpoints.secure.private_key`, `endpoints.secure.pkey_passphrase` | Use these to set the client endpoint TLS host, port, certificate file path, private key file path, and private key passphrase file path. Do note that to use a TLS endpoint you **must provide *all*** of those options |
| Insecure endpoint                      | `tcp@127.0.0.1:2003` | `--endpoint=tcp@host:port`                                                                   | `SKYDB_ENDPOINTS=tcp@host:port`                                                          | `endpoints.insecure.host`, `endpoints.insecure.port`                                                                                          | Use these to set the client endpoint TCP host and port.                                                                                                                                                                 |

#### Multi endpoint deployments

To use both TCP and TLS endpoints, for example where the TLS port serves clients over insecure channels (such as public networks) while the TCP port serves clients over trusted channels (such as private networks) you will need to use a multi-port setup. This is fairly straightforward:

1. If using the configuration file, simply add the options for *both* the secure and insecure ports. This will end up looking like the configuration file example toward the bottom of this page.

2. If using environment variables or CLI args supply all the necessary values for TLS and then when setting endpoints (`--endpoint` if using CLI args or `SKYDB_ENDPOINTS` if using env variables) use `tcp@host:port,tls@host:port` (in any order).

   

This will activate the TLS port based on the provided settings along with the usual TCP port.

### Auth configuration


| Item          | Default | CLI arg                       | Env var                    | Config file key  | Explanation                                                                              |
| ------------- | ------- | ----------------------------- | -------------------------- | ---------------- | ---------------------------------------------------------------------------------------- |
| plugin        | `pwd`   | `--auth-plugin=<plugin>`      | `SKYDB_AUTH_PLUGIN`        | `auth.plugin`    | Sets the auth plugin. Currently only limited to `pwd` (standard password authentication) |
| root password | not set | `--auth-root-password=<pass>` | `SKYDB_AUTH_ROOT_PASSWORD` | `auth.root_pass` | Set the root password. [Read more here](#root-password-setup)                            |


Here's an explanation of all the keys:

- `auth`:
  - `plugin`: this is the authentication plugin. we currently only have `pwd` that is a simple password based authentication system where the password is stored as an [`rcrypt` hash](https://github.com/ohsayan/rcrypt) on disk. More `plugin` options are set to be implemented for more advanced authentication, especially in enterprise settings
  - `root_pass`: this is the root account password. **It must have atleast 16 characters**

## Configuration file template

The configuration file is a simple YAML file. Use this as your configuration file template:

```yaml
system:
  mode: prod
  rs_window: 300
  autorecover: disabled

auth:
  plugin: pwd
  # replace with your root password of choice
  root_pass: password

endpoints:
  secure:
    host: 127.0.0.1
    port: 2004
    # replace `cert` with the path to your self-signed certificate
    cert: cert.pem
    # replace `private_key` with the path to your private key
    private_key: private.key
    # replace `passphrase.txt` with the path to your private key passphrase
    pkey_passphrase: passphrase.txt
  insecure:
    host: 127.0.0.1
    port: 2003
```

:::info Starting the server with a configuration file
To start the server with a configuration file, simply run `skyd --config <path to config>.yaml`
:::
