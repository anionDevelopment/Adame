# Configuration

## Adame.configuration

This file is the main configuration-file for an application-environment managed by Adame.

The following configuration-items are available in the section `general`:

| Configuration-item             | Default-value        | Description                                                                                                                                |
| ------------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `formatversion`                | Version of Adame     | Version of the repository-format. It is maintained by Adame and used to migrate the repository automatically, so it should not be edited.  |
| `repositoryversion`            | `1.0.0`              | Version of the repository. It is currently not evaluated by Adame.                                                                         |
| `name`                         | Argument of `create` | Name of the application. The lowercase name is used as name of the docker-compose-project.                                                 |
| `owner`                        | Argument of `create` | Name of the owner of the repository. It is only evaluated by the `create`-command.                                                         |
| `maximalexpectedstartduration` | `0`                  | Time in seconds which Adame waits after starting the container.                                                                            |
| `repositoryid`                 | Random UUID          | Unique id of the repository.                                                                                                               |
| `networkinterface`             | `eth0`               | Name of the network-interface which is observed by the IDS.                                                                                |
| `prestartscript`               | (empty)              | See [Hook-scripts](#hook-scripts).                                                                                                         |
| `poststartscript`              | (empty)              | See [Hook-scripts](#hook-scripts).                                                                                                         |
| `prestopscript`                | (empty)              | See [Hook-scripts](#hook-scripts).                                                                                                         |
| `poststopscript`               | (empty)              | See [Hook-scripts](#hook-scripts).                                                                                                         |
| `logtargetfolder`              | (empty)              | Folder to which the log-files are moved when the logs are exported. If the value is empty then the log-files are not exported to a folder. |

### Hook-scripts

The following configuration-items in the section `general` allow to run a custom shell-script (executed with `sh`) at certain points in time when the container gets started or stopped (for example by the commands `start`, `stop`, `startadvanced` and `stopadvanced`):

| Configuration-item | Point in time when the script will be executed |
| ------------------ | ---------------------------------------------- |
| `prestartscript`   | Before the container will be started.          |
| `poststartscript`  | After the container was started.               |
| `prestopscript`    | Before the container will be stopped.          |
| `poststopscript`   | After the container was stopped.               |

If the value of a configuration-item is empty then no script will be executed.
A relative path will be resolved relative to the folder `Configuration`.
The script will also be executed with the folder `Configuration` as working-directory.

If a script terminates with an exitcode other than `0` then the executed command will be aborted and results in the exitcode `1`.
This means especially that the container will not be started if `prestartscript` failed and that the container will not be stopped if `prestopscript` failed.

The script `poststartscript` will also be executed if the start of the container failed.
The script `poststopscript` will not be executed if the stop of the container failed.

These configuration-items replace the configuration-items `prescript` (now `prestartscript`) and `postscript` (now `poststopscript`) which were used before Adame v2.1.0.
Existing repositories will be migrated automatically.

## ApplicationProvidedSecurityInformation.xml

This file is intended to contain security-related information which is provided by the application.
It is created as an empty file and is currently not evaluated by Adame.

## Networktraffic.Custom.rules

This is the file where custom application-related rules (typically one rule per line) for the used IDS can be stored in.

`__localipaddress__` can be used in this file as placeholder for the IP-address of the network-interface defined in the file `Adame.configuration`.
Adame will automatically replace this placeholder in the file `Networktraffic.Generated.rules` when the configuration will be re-applied.

## Security.configuration

This file contains the security-related configuration.

The following configuration-items are available in the section `general`:

| Configuration-item | Default-value                | Description                                                                                                                                |
| ------------------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `gpgkeyofowner`    | Argument of `create`         | GPG-key of the owner of the repository. It is used by the `checkintegrity`-command to check the signatures of the commits.                 |
| `remoteaddress`    | (empty)                      | Address of the remote git-repository to which the repository is pushed as backup. If the value is empty then the repository is not pushed. |
| `remotename`       | `Backup`                     | Name of the git-remote which is used for the backup.                                                                                       |
| `remotebranch`     | `main`                       | Name of the branch which is pushed to the remote git-repository.                                                                           |
| `enableids`        | `true`                       | Defines whether the IDS is started and stopped together with the container.                                                                |
| `idsname`          | `snort`                      | Name of the used IDS. Currently only `snort` is supported.                                                                                 |
| `siemaddress`      | (empty)                      | Address of the SIEM-server to which the log-files are exported using rsync.                                                                |
| `siemfolder`       | `/var/log/<hostname>/<name>` | Target-folder for the log-files on the SIEM-server.                                                                                        |
| `siemuser`         | `username_on_siem_system`    | Name of the user which is used to connect to the SIEM-server.                                                                              |

The log-files are only exported to the SIEM-server if `siemaddress`, `siemfolder` and `siemuser` are not empty.

The section `snort` contains the configuration-item `globalconfigurationfile` (default-value: `/etc/snort/snort.conf`), which is intended to define the global configuration-file of snort.
It is currently not evaluated by Adame.

## docker-compose.yml

This file can be edited arbitrarily as long as it satisfies the [specification for docker-compose-files](https://docs.docker.com/compose/compose-file/) provided by docker.
