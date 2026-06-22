# Home Assistant WalkingPad

A native [Home Assistant](https://www.home-assistant.io/) integration that connects to a
PitPat / Superun "WalkingPad"-style treadmill over Bluetooth Low Energy and exposes it as
native Home Assistant entities — **no MQTT and no dedicated bridge hardware**.

Because it talks to the treadmill through Home Assistant's own Bluetooth stack, the
connection is automatically routed through whatever adapter can reach it: a local
USB / onboard Bluetooth adapter, **or an ESP32 Bluetooth proxy** running ESPHome in
*active* mode. If you already run a Bluetooth proxy, there's nothing extra to flash.

![Home Assistant WalkingPad device](doc/ha_device.png)

## Supported hardware

* PitPat-T01 treadmill – Superun BA06-B1 [[AliExpress](https://s.click.aliexpress.com/e/_c3V1ssrv)]

Deerrun and Superun appear to use the same OEM hardware, so other models from those
brands may work as well.

## Requirements

* Home Assistant **2024.12** or newer with the [Bluetooth integration](https://www.home-assistant.io/integrations/bluetooth/) set up.
* A way for Home Assistant to *connect* to the treadmill:
  * a local Bluetooth adapter within range, **or**
  * an **ESP32 Bluetooth proxy** running [ESPHome's `bluetooth_proxy`](https://esphome.io/components/bluetooth_proxy.html) in **active** mode.

> [!IMPORTANT]
> The proxy needs **active connections** enabled so Home Assistant can *connect* to the
> treadmill, not just *discover* it. Current ESPHome enables this by default
> (`bluetooth_proxy: active: true`); older scanner-only proxies do not. If the treadmill
> is never found, edit the proxy in the ESPHome dashboard and make sure it has:
>
> ```yaml
> esp32_ble_tracker:
>   scan_parameters:
>     active: true
> bluetooth_proxy:
>   active: true
> ```
>
> then **Install** (OTA) to re-flash it.

## Installation

**Via HACS (custom repository):**

1. HACS → ⋮ → *Custom repositories* → add `https://github.com/sirfergy/HomeAssistantWalkingPad`, category **Integration**.
2. Install **WalkingPad Treadmill**, then restart Home Assistant.

**Manually:**

1. Copy the [`custom_components/walkingpad`](custom_components/walkingpad) folder into your Home Assistant `config/custom_components/` directory.
2. Restart Home Assistant.

## Setup

* Power the treadmill on (see [Cloud Free Usage](#cloud-free-usage--start-without-wifi-app-and-cloud-account) if it's still locked). If it is in range of an active adapter/proxy, Home Assistant auto-discovers it and a **WalkingPad Treadmill** card appears under *Settings → Devices & Services*.
* Otherwise add it manually: *Settings → Devices & Services → Add Integration → WalkingPad Treadmill*, then pick the treadmill from the list.

### Entities

| Entity | Type | Notes |
| --- | --- | --- |
| Speed | `number` (slider) | Sets target speed and starts the belt; set it to 0 to stop. The slider *holds* the value you set rather than following the treadmill's gradual ramp — watch the Speed **sensor** for the live belt speed. |
| Speed | `sensor` | Current belt speed. |
| State | `sensor` | `countdown` / `running` / `paused` / `stopped` / `disconnected`. |
| Distance, Duration, Calories | `sensor` | Workout totals. |
| Start / Pause-Resume / Stop | `button` | Belt controls. |
| Max speed, Firmware | `sensor` (diagnostic) | Reported by the treadmill. |

**Units.** The treadmill reports speed and distance in metric (km/h, km) over Bluetooth, regardless of what its own panel displays. Home Assistant shows them in **your unit system** (Settings → System → General) via the entities' device classes, and the Speed slider follows the same unit system. So an mph-panel treadmill and a US Home Assistant will agree: set the slider to 2.0 and both read 2.0 mph.

Reconnection is handled automatically: when the treadmill is switched off it goes *unavailable*, and the integration reconnects through the proxy as soon as it advertises again.

## Troubleshooting: the treadmill isn't discovered

The integration only discovers **connectable** devices. A Bluetooth proxy in **passive** mode forwards advertisements but won't allow connections, so the treadmill never appears as something you can add. If discovery comes up empty, this is the most common cause.

Edit the proxy in the ESPHome dashboard (*Settings → Add-ons → ESPHome Device Builder → your proxy → Edit*) and make sure both of these are present and `true`, then **Install → Wirelessly (OTA)**:

```yaml
esp32_ble_tracker:
  scan_parameters:
    active: true        # active scanning — richer adverts, helps discovery

bluetooth_proxy:
  active: true          # active CONNECTIONS — this is what lets Home Assistant reach the treadmill
```

`bluetooth_proxy: active: true` is the one that matters for control. On current ESPHome it defaults to `true`; older "scanner-only" proxy firmware is passive. If your config pulls in a ready-made `packages:` block, just append the two blocks above to override it.

Still not showing up? Check, in order:

* **The treadmill must be advertising.** If it's connected to the PitPat phone app (or any other device), it won't advertise — force-close that app / disconnect first.
* **Range.** Keep the proxy within a few meters of the treadmill; BLE is short-range.
* **Connection slots.** A proxy exposes `connection_slots` (default `3`). If that many devices are already connected through it, there's no slot left for the treadmill.
* **Quickest reset.** Re-flash the official connectable proxy from <https://esphome.io/projects/?type=bluetooth> — the standard "Bluetooth Proxy" build is active by default.

## Troubleshooting: discovered, but connections fail (status 133)

If the treadmill is discovered but the integration stays unavailable, and the proxy logs show repeated `Connection open error, status=133` followed by the treadmill no longer advertising (`last advertisement ...s ago` keeps growing), something else is holding the treadmill's **single** BLE connection — these controllers accept exactly one central and stop advertising while connected (or after a wedged connect attempt).

1. **Force-close the PitPat app** on every phone that has it (or disable that phone's Bluetooth to test). The app auto-connects as soon as the treadmill powers on and wins the race against Home Assistant.
2. **Power-cycle the treadmill** at the hardware switch (off, wait ~10 s, on).
3. Wait for it to reconnect — when the treadmill advertises again, Home Assistant automatically retries the integration (or press **Reload** on the integration to hurry it along).

## Cloud Free Usage – Start Without WiFi, App, and Cloud Account

You’ll get a remote with it; it has **+**, **−**, and **play/pause** buttons. However, when you turn it on, it initially reacts with a long, annoying sound to any button press. When you turn it on with the power button, it will also take a while before showing display information, first lighting up all display segments.

That’s where you strike.

Turn it on and quickly press **(+)**; you will be greeted with a short sound. Then press **−, −, −, +, +**, wait **20 seconds**, turn it off and on again. It should now display something else, and you can start using it.

### Sequence

* Turn on using the `power` switch on the device
* Press `-` on the remote **3×**
* Press `+` on the remote **1×**
* Press `+` on the remote for **3 seconds**

Each correct input will be confirmed by a short, happy sound. Each incorrect input will be confirmed by a long, annoying sound.

Source:  
<https://www.reddit.com/r/treadmills/comments/1jtuwix/heres_how_you_unlock_superun_treadmills_without/>

## Acknowledgements

This integration started life as a Home Assistant port of the reverse-engineered BLE
protocol in [**peteh/pacekeeper**](https://github.com/peteh/pacekeeper) (GPL-3.0). Huge
thanks to that project and to everyone who put effort into reverse-engineering the
treadmill's Bluetooth protocol.

### Web Bluetooth App (Python)

Python web interface to control the treadmill via Bluetooth but for another model.

GitHub project:  
<https://github.com/azmke/pitpat-treadmill-control>

### Web Bluetooth App (JavaScript)

A Web Bluetooth app written in JavaScript. Fully supports the B1 as well.

GitHub project:  
<https://github.com/KeiranY/PitPat-WebBT/>

### Zwift Integration by qdomyos

There is some work in a B1 sub-branch.

Source file:  
<https://github.com/cagnulein/qdomyos-zwift/blob/master/src/devices/deeruntreadmill/deerruntreadmill.cpp>

## License

[GPL-3.0](LICENSE) — inherited from the upstream `peteh/pacekeeper` project this is derived from.
