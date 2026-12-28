# OMG SignalWatch

**Watches up to 16 AES67/Livewire audio streams and alerts you when one goes silent.**
Free for Windows, one `.exe`, nothing to install.

## Download

**[⬇ OMG SignalWatch 1.0.0](https://github.com/optimized-media-group/SignalWatch/releases/download/v1.0.0/OMGSignalWatch.exe)** (Windows 10/11, 64-bit).
All versions are on the [Releases](https://github.com/optimized-media-group/SignalWatch/releases) page.

**[User manual (PDF)](docs/SignalWatch-Manual.pdf)**

The program is code-signed by **Optimized Media Group LLC** (EV certificate).

## What it does

- Live stereo level meters for each stream, with a silence threshold you set per channel.
- Separate silence and recovery delays, so short pauses don't raise an alarm.
- Alerts on screen and by email, Telegram, Discord, Pushover and Slack.
- Publishes levels over MQTT.
- Takes multicast addresses or plain Livewire channel numbers.

Put the `.exe` in a folder you can write to, such as `C:\SignalWatch`. It saves its settings there.
That settings file holds your passwords and tokens in plain text, so keep the folder private.

---

## Quick start

1. Launch `OMGSignalWatch.exe`.
2. Go to the **Global Settings** tab and set the **Livewire NIC IP** — the
   IP address of the network interface on *this* machine that your AoIP
   audio arrives on. Use the **Detect** dropdown next to the field to pick
   it from the machine's real interfaces rather than typing it. This is
   required; the app refuses to start monitoring without it (it'll tell you
   so in the console on the Live Status tab rather than fail silently).
3. Go to the **Channel Configuration** tab and set up the streams you want
   to watch (see below).
4. Set up whichever notification method(s) you want under **Global
   Settings** (optional — the app works fine with none configured, you'll
   just only get on-screen alerts).
5. Click **Save All Settings**, then go back to **Live Status** and click
   **▶ START MONITORING**.

Settings are saved to `monitor_config.json`, next to the `.exe`. Back that
file up if you want to preserve your configuration across reinstalls.

---

## Live Status tab

This is the main screen — one row per enabled channel, showing:

- **Stereo level meters** (L/R), color-zoned green → yellow → red as the
  signal approaches 0 dBFS. The vertical white tick on each meter marks
  that channel's configured silence **threshold** — if the signal drops
  and stays left of that line for longer than the channel's silence delay,
  it's flagged as silence.
- **Status**: `OK`, `SILENCE IN Ns` (counting down before an alarm fires),
  `SILENCE`, `RECOVER IN Ns` (counting down before it clears), or
  `OFFLINE` (no packets arriving at all for that stream).
  **`OFFLINE` does not send an alert.** If a source loses power or a cable is
  pulled, it shows on screen only.
- **Last Alarm** — timestamp of the most recent silence event for that
  channel.

**RESET SYSTEM ALARMS** clears the "Last Alarm" timestamps for every
channel without affecting monitoring itself.

The **Console** panel at the bottom logs everything the app does —
connections, alerts, errors, config saves. If something isn't working,
check here first. Of the alert services, only Discord reports a failed send
here; email, Telegram, Pushover and Slack fail without a message.

The **▶ START MONITORING / ■ STOP MONITORING** button and the **MQTT** /
**INFLUX** status dots live in the top bar and are visible from every tab.
A dot is green when connected, red when configured but failing to connect,
and gray when that integration isn't configured at all.

---

## Channel Configuration tab

One row per channel (up to 16), each with:

| Field | Meaning |
|---|---|
| **Active** | Whether this channel is monitored at all. Disabled channels are skipped entirely and hidden from Live Status. |
| **Stream Name** | Whatever you want to call it — shows up in alerts and logs. |
| **Multicast / LW CH** | Either a dotted multicast IP address (e.g. `239.192.0.1`), or a bare Livewire channel number (e.g. `1001`), which gets converted to its corresponding `239.192.x.y` address automatically. |
| **Port** | UDP port for that stream (commonly `5004` for AES67/RTP audio). |
| **Thresh (dB)** | Signal level, in dBFS, below which audio counts as "silent." Typical starting point: `-45`. |
| **Silence (s)** | How many seconds the signal has to stay below threshold before an alarm fires. |
| **Recovery (s)** | How many seconds the signal has to stay *above* threshold before the alarm clears. |

Click **Save Channel Configuration** to apply changes. Changes to
thresholds/delays take effect immediately, even while monitoring is
already running — no need to stop and restart.

---

## Global Settings tab

### Core Networking & System

- **System Location Name** — shown in the window title and in every alert
  you receive, so you can tell which site an alert came from if you run
  this at more than one location.
- **Livewire NIC IP** — required. The network interface this machine
  should listen for multicast audio on. You can type the address, or use
  the **Detect** dropdown beside the field to pick from the interfaces
  actually present on this machine, listed by name and address so you can
  recognise the right one. On platforms where SignalWatch can read the route
  table, gateway-less interfaces are additionally flagged **(AoIP?)** — a
  studio AoIP NIC is characteristically gateway-less, so on a dual-homed
  machine that mark usually points at the one you want. (On Windows that
  flag is not shown, as the route information isn't available there.) The
  refresh button (↻) re-scans, for when you have just plugged in or
  reconfigured an adapter.
- **Auto-Start SignalWatch on launch** — if checked, the app automatically
  begins monitoring a few seconds after it opens, instead of waiting for
  you to click Start. Useful once you trust the config and want it
  unattended.
- **Run OMG SignalWatch when Windows starts** — a separate setting from
  the one above: it opens the app when **you log in** to Windows (per-user,
  no admin rights needed). SignalWatch is a desktop app, not a Windows
  service, so nothing is monitored until someone logs in. For a PC that
  must resume by itself after a reboot, tick both boxes and set Windows to
  log in automatically.

### Telemetry: MQTT / InfluxDB

Optional. If you run monitoring/telemetry infrastructure already:

- **MQTT**: fill in host, port, and credentials (if your broker requires
  them) and a base topic. Each channel's level publishes to
  `<base topic><channel name>/level`.
  If the broker connection drops, stop and start monitoring to reconnect.
- **InfluxDB**: fill in URL, token, org, and bucket. Note: this is used
  only to verify connectivity (the **INFLUX** status dot) — it doesn't
  currently write data points to InfluxDB.

Leave either section blank to disable it; its status dot will show gray.

### Email notifications (SMTP)

Fill in your mail provider's SMTP server, port, username, password, and
the address you want alerts sent to.

**If you're using Gmail specifically:** Google blocks your regular account
password for this. You need to generate a 16-character **App Password**
instead, which requires 2-Step Verification to be turned on for the
account first:
- Turn on 2-Step Verification, then generate an app password at
  [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
- Official instructions: [Sign in with app passwords – Gmail Help](https://support.google.com/mail/answer/185833)

Use that 16-character password (not your normal Gmail password) as the
SMTP Password field, with your full Gmail address as the SMTP Username.

### Push webhooks & instant alerts

Any combination of these can be enabled at once — an alert goes out to
every service you've turned on.

**Telegram**
1. In the Telegram app, message **[@BotFather](https://core.telegram.org/bots/tutorial)**
   and send `/newbot`, then follow its prompts to name your bot. It'll
   give you a **Bot Token** — that's your `Bot Token` field.
2. To get your **Chat ID**: send any message to your new bot (or add it to
   a group), then visit
   `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser and
   look for the `"chat":{"id": ...}` value in the response. Official
   reference: [Telegram Bot API – getUpdates](https://core.telegram.org/bots/api#getupdates).

**Discord**
1. In your Discord server, go to **Server Settings → Integrations →
   Webhooks → New Webhook**, pick the channel it should post to, and copy
   the **Webhook URL**.
2. Official guide: [Intro to Webhooks – Discord Support](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)
3. **Discord IDs to Tag** (optional) — a comma-separated list of Discord
   user IDs to `@mention` in every alert, so specific people get pinged.
   Right-click a user in Discord (with Developer Mode enabled in Discord's
   settings) and choose "Copy User ID" to get one.

**Pushover**
1. Create a free account and register an application at
   [pushover.net](https://pushover.net/) — this gives you an **API
   Token**.
2. Your **User Key** is shown on your Pushover dashboard once logged in.
3. Official reference: [How to get a Pushover API or Application Token](https://support.pushover.net/i175-how-to-get-a-pushover-api-or-pushover-application-token)

**Slack**
1. Go to [api.slack.com/apps](https://api.slack.com/apps), create a new
   app ("From scratch"), pick your workspace.
2. Under **Features → Incoming Webhooks**, turn on "Activate Incoming
   Webhooks," then click "Add New Webhook to Workspace" and choose the
   channel to post to. Copy the generated **Webhook URL**.
3. Official guide: [Sending messages using incoming webhooks – Slack API docs](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/)

Once anything is configured, use **🔔 Test Notifications** to send a test
alert through every enabled service at once, without waiting for an actual
silence event — the fastest way to confirm each integration actually
works. Check that a message arrives on each one, because only Discord
reports a failed send in the Console.

---

## About tab

Shows the app version and company info/links.

---

## Troubleshooting

- **Monitoring won't start / nothing happens when I click Start** — check
  the Console log on the Live Status tab. The most common cause is a
  missing or invalid Livewire NIC IP on the Global Settings tab.
- **A channel shows OFFLINE** — no UDP packets are arriving on that
  channel's configured multicast address/port at all. Double-check the
  multicast address, port, and that the NIC IP is actually the interface
  receiving that traffic. Windows Firewall may also need to allow the app
  through on first run — allow it when prompted.
- **A notification isn't arriving** — use **Test Notifications** on the
  Global Settings tab, then check that service's token, webhook URL or
  password. Only Discord errors appear in the Console log; the other
  services fail without a message.
- **The app won't even open (no window, no error)** — this is a graphics
  driver issue, most common when running on a VM without GPU
  acceleration. Put the software OpenGL files from
  [Mesa for Windows](https://github.com/pal1000/mesa-dist-win/releases)
  next to `OMGSignalWatch.exe` (its `perappdeploy.cmd` does this for you;
  choose x64 and "Desktop OpenGL drivers").

---

## Verify your download

In PowerShell, run `Get-FileHash .\OMGSignalWatch.exe` and compare it with:

```
25df3caaecc8a805560ed70ffedd4a1351e9ca099c1ed039b3fb575076a62d73  OMGSignalWatch.exe
```

## License and disclaimer

SignalWatch is free to use. It is distributed under the [End User License Agreement](LICENSE.txt).

**The software is provided "AS IS", without warranty of any kind.** To the maximum extent permitted
by law, Optimized Media Group LLC is not liable for any damages arising from its use, and by
using it you agree to indemnify Optimized Media Group LLC against claims arising from your use.
It is not intended for life-safety, emergency-alerting or other critical systems. Please read the
[full terms](LICENSE.txt) before using it.

---

© Optimized Media Group · [optimizedmedia.net](https://optimizedmedia.net)
