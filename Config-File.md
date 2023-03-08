This page contains the configuration file reference for Velocitab. The config file is located in `/plugins/velocitab/config.yml`

## Example config
<details>
<summary>config.yml</summary>

```yaml
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃       Velocitab Config       ┃
┃    Developed by William278   ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
┗╸ Placeholders: %players_online%, %max_players_online%, %local_players_online%, %current_date%, %current_time%, %username%, %server%, %ping%, %prefix%, %suffix%, %role%

headers:
  default: '&rainbow&Running Velocitab v(version) by William278'
footers:
  default: '[There are currently %players_online%/%max_players_online% players online](gray)'
formats:
  default: '&7[%server%] &f%prefix%%username%'
server_groups:
  default:
    - lobby1
    - lobby2
    - lobby3
fallback_enabled: true
fallback_group: 'default'
enable_papi_hook: true
update_rate: 0
```

</details>

## Formatting
Text is formatted using [MineDown](https://github.com/Phoenix616/MineDown), which supports the full range of RGB colors, gradients and text effects. Check the [MineDown Syntax Reference](https://github.com/Phoenix616/MineDown#syntax) for more details.

### Placeholders
You can use various placeholders that will be replaced with values (for example, `%username%`) in your config, with additional support for PlaceholderAPI also available through [a bridge library plugin](https://modrinth.com/plugin/papiproxybridge). See [[Placeholders]] for more information.