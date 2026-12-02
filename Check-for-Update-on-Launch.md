# Check for Update on Launch

Woggle ignores this setting. It comes from Halloy, where it checks Halloy's repository for new versions. Woggle has its own update window instead (in the menu), which checks the [Woggle releases](https://github.com/WoggleSL/woggle/releases).

This can be useful if you would rather rely on a package manager.

## `check_for_update_on_launch`

> [!WARNING]
> `check_for_update_on_launch` is a root key, so it must be placed before any section.

> [!NOTE]
> If configured, the [default proxy](Proxy) will be used to check for update.

```toml
# Type: boolean
# Values: true, false
# Default: true

check_for_update_on_launch = true
```
