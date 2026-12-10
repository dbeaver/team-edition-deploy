## Team Edition server manager

> **Note:** The Team Edition manager is available only on Linux.

`dbeaver-te` is a utility to manage a Team Edition server. Using this manager, you can start or stop the server, as well as update its version.

### Instalation

`dbeaver-te` will be installed automatically when using `install-manager.sh` script.

## How to use manager

Enter `dbeaver-te` or `dbeaver-te help` to see the help menu.

### Manager logs

The manager writes operation records to
`/opt/dbeaver-team-server/logs/dbeaver-te/manager.log` for the default installation.
For other installations, the `logs/dbeaver-te` directory is next to the deployment
repository. Run `dbeaver-te help` to see the exact path, even without a `.env` file.

Each record has a UTC timestamp and an operation ID. Records include command
names, version checks, backup steps, container start and stop steps, readiness
checks, rollback steps, duration, and exit codes. Container records include the
service, image, state, health status, restart count, exit code, and OOM status.
The manager records container state before destructive steps and after failures.

The log does not contain terminal output, configuration contents, environment
variables, command arguments, database dumps, certificates, or application logs.
It does not replace the application logs. Support can use the failed step and
container state to determine which application logs are needed next.

Only the directory owner can access the log directory. Log files have mode `600`.
At 5 MiB, the manager rotates the log and keeps up to five previous files.
Records from concurrent commands use a shared file lock. Logging uses the Linux
`flock`, `stat`, and `timeout` commands. If logging fails, the manager prints a
warning and continues the requested operation. Container checks have a timeout.

When you contact support, include `manager.log` and the rotated files for the
incident time. Review them before sharing. They contain deployment metadata.

The `stop` and `start` commands will help you easily manage the state of the cluster, stop or start it.

### Configuration

To configure your server, you can enter the command `dbeaver-te configure`.
This will open the `.env` file, where you can change the parameters you want, then press `Ctrl+S` to save variables and `Ctrl+X` to exit the editor.


### Version update procedure

1. Connect to your server through the terminal.
2. Enter `dbeaver-te update list`
3. Choose the version you want to update.
4. Run this command: `dbeaver-te update %version%`
5. Restart the server: run `dbeaver-te stop`, then `dbeaver-te start`


### Backup and restore cluster

You can easily make backups of your cluster state, which will include service volumes, database dumps and internal certificates.

The command `createBackup` creates a backup of your cluster with internal certs and backup your internal database.

The command `restoreBackup` restores your cluster from backup, your cluster should already be running.
