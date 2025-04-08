## Module fileshipper

### Variables and Configuration

The general module parameter like `enabled` and `source` can be applied here.

| Variable | Value      |
|----------|------------|
| enabled  | true/false |
| source   | package    |

#### Section configuration

The backend database for the module needs to be available and configured at the `icingaweb2_resources` variable.

```yaml
icingaweb2_modules:
  fileshipper:
    source: package
    enabled: true
```

#### Configure Imports

To configure imports to work as director import sources use the dictionary `imports`.

Example:

```yaml
icingaweb2_modules:
  fileshipper:
    source: package
    enabled: true
    imports:
      "A bunch of files":
        basedir: "/var/cache/various_files"
```

#### Configure Directories

Plain config file shipping can be enabled using the `directories` dictionary.

```yaml
icingaweb2_modules:
  fileshipper:
    source: package
    enabled: true
    directories:
      custom-rules:
        source: /usr/local/src/custom-rules.git
        target: zones.d/director-global/custom-rules
```

