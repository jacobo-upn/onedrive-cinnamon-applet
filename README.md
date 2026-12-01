# OneDrive Status for Cinnamon

An optional Cinnamon panel applet for the [OneDrive Client for Linux](https://github.com/abraunegg/onedrive). This project is maintained separately from the synchronisation client.

The applet reads the monitor's `monitor-status.json` file. It presents monitor state, cycle results, account identity when available, cached remaining cloud quota and capacity for the local filesystem. It does not open the client's database or make Microsoft Graph requests. The local capacity display describes the filesystem containing `sync_dir`; it is not a recursive measurement of the synchronised files.

The applet depends on the `account` and `storage` status fields from the proposed [core telemetry extension](https://github.com/jacobo-upn/onedrive/tree/feature/monitor-status-json). Until that extension is merged and released, use a client build that publishes those fields.

The quota display shows only `remaining_bytes`. The client reduces this cached value after successful local uploads, while `quotaUsed` and `quotaTotal` are not updated in step. The displayed value is not refreshed just for the applet and may become stale after changes made by another client.

## Install

Copy the three files from `applet/` into Cinnamon's local applet directory:

```sh
target="${XDG_DATA_HOME:-$HOME/.local/share}/cinnamon/applets/onedrive-status@abraunegg"
mkdir -p "$target"
cp applet/applet.js applet/metadata.json applet/settings-schema.json "$target/"
```

Then open **System Settings → Applets**, select **OneDrive Status**, and add it to a panel. Start OneDrive with `--monitor` using the normal method for your installation. If the monitor uses a non-default configuration directory, set **Monitor status file** in the applet settings to the status file path printed by `onedrive --display-running-config`.

## Service controls

When the `onedrive.service` user unit is installed, the applet can start or stop that unit. For a manually started monitor it offers a stop action only after checking the process command line and sends `SIGTERM` to the verified monitor PID. It does not force-kill processes or stop an unrelated OneDrive service.

## Status semantics

An idle monitor and a successful cycle describe process operation. They do not prove local and remote data convergence; use `onedrive --display-sync-status` for that assessment.

## License

GPL-3.0. See [LICENSE](LICENSE).
