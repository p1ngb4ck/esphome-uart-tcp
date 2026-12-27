# Configuration reference

The first steps are in [README.md](README.md).

## `uart_tcp`

A UART of the device on a TCP connection. A list; `role` selects the kind.

| Option | Roles | Default | Description |
|---|---|---|---|
| `role` | - | required | `server` (listens on `port`), `client` (connects to `host:port`), `forwards` (UARTs from a settings file). |
| `uart_id` | server, client | required | The UART (also a virtual UART such as the log). |
| `port` | server, client | required | TCP port. |
| `host` | client | required | The server to connect to. |
| `allowed_ips` | server | all | Up to 255 IPv4 networks (`192.168.1.0/24`) allowed to connect. |
| `reconnect_interval` | server, client | `5s` | Client: retry interval. |
| `timeout` | server, client | `0s` | Close a connection after this long without data; `0s` = never. |
| `protocol` | server, client | `raw` | `raw` or `rfc2217` (Telnet COM-PORT-OPTION: the peer sets baud rate and line settings for the session; DTR / RTS go to a `usb_uart` channel's modem lines; opening or closing a session changes neither line, and a change of one leaves the other as it is). |
| `encryption` | server, client | - | The noise stream: `key` (32 bytes, base64). Without `key` the key is set at runtime (`uart_tcp.set_encryption_key`). Both ends need the same key; it must differ from the API and OTA keys. |
| `runners` | forwards | `4` | Forwards running at once, 2-12. |
| `settings_file` | forwards | `/sdcard/serial_ports.txt` | The settings file on a storage (needs `storage:`). Only one `forwards` entry. |

```yaml
uart_tcp:
  - id: meter_link
    role: server
    uart_id: meter_uart
    port: 6638
    allowed_ips: [192.168.1.0/24]
    encryption:
      key: !secret uart_link_key
  - id: remote_port
    role: client
    uart_id: bridge_uart
    host: 192.168.1.30
    port: 6638
    protocol: rfc2217
  - id: serial_forwards
    role: forwards
    runners: 4
    settings_file: /sdcard/serial_ports.txt
```

Settings are changeable at runtime and saved (role, port, host, protocol, ...); the forwards' file is read through
the storage worker, and changes to it are written back the same way.

## `tcp_uart`

A UART whose other end is a TCP connection - for components that talk to a device that sits on the network.

| Option | Default | Description |
|---|---|---|
| `role` | `client` | `client` (`host` required) or `server`. |
| `port` | required | TCP port. |
| `baud_rate`, `data_bits`, `parity`, `stop_bits` | `9600`, `8`, `NONE`, `1` | Reported line settings. |
| `timeout` | `0s` | Close a quiet connection after this long. |
| `encryption` | - | The noise stream, as above. |
| `allowed_ips` | all | Server: allowed IPv4 networks. |
| `max_connections` | `1` | Server: connections at once, 1-8. |
| `turn_timeout` | - | Server with 2+ connections: a connection's turn ends after this long without its reply. |

```yaml
tcp_uart:
  - id: modbus_link
    role: client
    host: 192.168.1.40
    port: 502

modbus:
  uart_id: modbus_link
```

## `virtual_uart`

A UART without a wire: components use it as any UART, automations are its other end. A list.

| Option | Default | Description |
|---|---|---|
| `baud_rate` | required | Reported baud rate. |
| `data_bits`, `parity`, `stop_bits` | `8`, `NONE`, `1` | Reported line settings. |
| `rx_buffer_size` | `256` | Bytes kept for the reader, 1-65535. |
| `on_tx` | - | What a component writes to the UART, as `data`. |
| `debug` | - | As for `uart`. |

```yaml
virtual_uart:
  - id: test_uart
    baud_rate: 9600
    on_tx:
      - logger.log: a component wrote to the UART

button:
  - platform: template
    name: Send test bytes
    on_press:
      - virtual_uart.inject_rx:
          id: test_uart
          data: "hello"
```

## `logger`

| Option | Default | Description |
|---|---|---|
| `uart` | - | The log as a virtual UART (for `uart_tcp` and every UART consumer): `id`, `boot_buffer_size` (`128kB`, PSRAM, `0` = no boot log), `live_buffer_size` (`16kB`), `boot_hold` (`10s`, at most 60 s: how long the boot log waits for a reader), `level`. |
| `log_ring_size` | `0` | Keep the recent log lines in a PSRAM ring for viewers (`0` or 4 KB - 1 MB). |
| `nvs_namespace` | - | ESP32: the log's port is read from this NVS namespace at boot: `uart` (i8: `0`-`2`, `16` = USB-Serial-JTAG), `baud` (u32), `tx`, `rx` (i8). A missing key keeps the configured value. Needs `preferences` of [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers). |

```yaml
logger:
  level: DEBUG
  log_ring_size: 16kB
  uart:
    id: log_uart
    boot_buffer_size: 128kB
    boot_hold: 10s
```

## `uart`

| Option | Default | Description |
|---|---|---|
| `debug.debug_add_uart_settings` | `false` | The line settings (`baud:data bits:parity:stop bits`) in every debug line. |

Line settings of every UART can be changed at runtime and are saved (ESP32, ESP8266); RFC 2217 and UIs use that.

### `uart`: pins from the NVS

ESP32 only: a UART whose pins are not known at build time (one firmware for boards with different wiring). Needs
`preferences` of [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) and the ESPHome core of
[esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager): it works in `p1ngb4ck/esphome` `dev`,
not through `external_components` on a stock ESPHome.

| Option | Default | Description |
|---|---|---|
| `nvs_namespace` | - | NVS namespace with the keys `tx`, `rx`, `de` (i8, GPIO numbers) and `baud` (u32), read at boot. `tx_pin` / `rx_pin` may then be left out. |

```yaml
uart:
  - id: port_a
    baud_rate: 115200
    nvs_namespace: port_a

preferences:
```

| Action | Options |
|---|---|
| `uart.bus_save` | `port` (the UART's ID), `tx`, `rx` (GPIO numbers, `-1` = none), `de` (`-1`), `baud_rate` (`115200`), `on_saved`, `on_error` (`error`). |
| `uart.bus_remove` | `port`, `on_removed`, `on_error`. |
| `uart.bus_read` | `port`, `on_read` (`tx`, `rx`, `de`, `baud_rate`, `board`, `configured`), `on_error`. |

## Actions

| Action | Description |
|---|---|
| `uart_tcp.set_encryption_key` / `tcp_uart.set_encryption_key` | `id`, `key` (templatable): the key of an entry configured without one. |
| `virtual_uart.inject_rx` | `id`, `data` (templatable): bytes the UART's reader receives. |
