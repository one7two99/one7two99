<p align="center">
  <img src="assets/header.svg" alt="one7two99@berlin — Linux, niri, fish, 34 keys in Colemak-DH. IT consultant for enterprise infrastructure by day, self-hosting what others rent by night. Privacy isn't paranoia. It's infrastructure." width="100%">
</p>

<p align="center">
  <b>IT consultant in Berlin.</b> Enterprise infrastructure by day, in rooms where Linux is the exception.<br>
  After hours I build the tools I would rather own than rent: local-first, self-hosted, driven from a terminal.
</p>

<p align="center">
  <a href="https://wristpull.de">wristpull.de</a> ·
  <a href="https://mediathek-scout.de">mediathek-scout.de</a> ·
  <a href="https://one7two99.github.io/cadence/">Cadence</a> ·
  <a href="https://one7two99.github.io/velocitype/">Velocitype</a>
</p>

<br>

## Now building

Two products with their own websites. The repositories are still private while both mature; the sites show where they are heading.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://wristpull.de"><img src="assets/wristpull.png" alt="wristpull: Train hard. Share nothing."></a>
      <h3><a href="https://wristpull.de">wristpull</a></h3>
      <p><b>Train hard. Share nothing.</b><br>🌐 <a href="https://wristpull.de"><b>https://wristpull.de</b></a></p>
      <p>The fitness platform that never leaves your home. Garmin over USB, Amazfit Helio Strap over Bluetooth, Gadgetbridge over ADB, all into one local SQLite file. Readiness from your own 28-day baselines, sleep, training, and an AI coach on the model you choose (Ollama, Claude or OpenRouter), with a dry run that shows exactly what would be sent.</p>
      <p><code>Python</code> <code>SQLite</code> <code>FIT</code> <code>Docker</code> <code>TUI + web</code></p>
      <p><sub>In development · beta testers wanted · <a href="https://wristpull.de/de/">auch auf Deutsch</a></sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://mediathek-scout.de"><img src="assets/mediathek-scout.png" alt="Mediathek Scout: Bau dein eigenes Kino."></a>
      <h3><a href="https://mediathek-scout.de">Mediathek Scout</a></h3>
      <p><b>Bau dein eigenes Kino.</b><br>🌐 <a href="https://mediathek-scout.de"><b>https://mediathek-scout.de</b></a></p>
      <p>Every morning it reads the complete film list of the German public broadcasters, matches it against TMDB, lets Claude score the candidates against a taste profile, checks what expires soon, and downloads what you approve into a private library. Whole series seasons included. Runs on a Linux box with systemd timers and a daily cost cap.</p>
      <p><code>Python</code> <code>Textual</code> <code>React</code> <code>SQLite</code> <code>Caddy + Authelia</code></p>
      <p><sub>Running daily at home · code and guide coming soon · site in German</sub></p>
    </td>
  </tr>
</table>

## 34 keys are enough

I type Colemak-DH on a Ferris Sweep and have opinions about every one of its 34 keys. Three projects came out of that, and they feed each other: the layout, the tool that measures it, and the trainer that makes it stick.

<a href="https://github.com/one7two99/partitur"><img src="assets/partitur.png" alt="Partitur showing all layers of the Cadence layout at once" width="100%"></a>

<table>
  <tr>
    <td valign="top"><b><a href="https://github.com/one7two99/cadence">Cadence</a></b></td>
    <td>The daily driver. 34 keys, 13 layers, Tap Dance home row mods, frequency-ranked symbols, a Code & CLI layer, a tiling WM layer, and a firmware layer you cannot hit by accident. Vial/QMK. <a href="https://one7two99.github.io/cadence/">Design spec</a></td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/one7two99/partitur">Partitur</a></b></td>
    <td>Reads the Vial file plus real typing data from keybr.com, shows every layer at once, and proposes layout changes that can be verified instead of argued about. The analysis is deterministic; no AI needed.</td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/one7two99/velocitype">Velocitype</a></b></td>
    <td>Self-hosted typing trainer for split boards. Per-key and bigram analysis in code, then a local LLM turns the weak spots into drills. Nothing leaves localhost. <a href="https://one7two99.github.io/velocitype/">Website</a></td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/one7two99/cadenza">Cadenza</a></b></td>
    <td>The 36-key Corne predecessor where the design philosophy started. Kept for people on Corne hardware. <a href="https://one7two99.github.io/cadenza/">Design spec</a></td>
  </tr>
</table>

## OpenWrt, upstream and at home

The home network is segmented, default-deny and documented like a customer project. When the router lacks something, the fix goes upstream.

- **Multiple IP sets per firewall rule.** fw4 could reference one set per rule; now a rule can match one set as source and another as destination. Merged into OpenWrt in November 2026 ([firewall4#109](https://github.com/openwrt/firewall4/pull/109), [#110](https://github.com/openwrt/firewall4/pull/110)). The LuCI side is in review ([luci#9158](https://github.com/openwrt/luci/pull/9158), [#9172](https://github.com/openwrt/luci/pull/9172)).
- **[ifwatchdog](https://github.com/one7two99/ifwatchdog)** restarts interfaces that report "up" while passing nothing, judged by WireGuard handshake age or an interface-bound ping. Monitor-only by default, with debounce, a circuit breaker and a denylist. Ships a LuCI app. Born from a VPN tunnel behind CGNAT that went quiet for half an hour.
- **[openwrt-audit-kit](https://github.com/one7two99/openwrt-audit-kit)** renders fw4 and AdGuard Home rules as readable pages and turns firewall and DNS logs into audit tables. Read-only against the router, Python standard library and POSIX shell only. [Project page](https://one7two99.github.io/openwrt-audit-kit/)

## On the workbench

Private for now, public once they are worth someone else's time:

- **netwatch**: read-only security and network dashboard for an OpenWrt One. Devices, Wi-Fi, VPN, live firewall, AdGuard DNS, and it never touches the config.
- **kompakt-tui**: terminal UI for the Mudita Kompakt, the E-Ink phone that keeps me off the feed.
- **default-deny-homenetwork**: the how-to for a home network built like a company network, on open source and OpenWrt. Separate VLANs for private devices, work devices, kids' phones, IoT sensors, DMZ services and TV; default deny with a tight firewall rule set, DNS filtering, and an isolated management network reachable only via WireGuard. Going public soon.

## Pro bono, on purpose

Clubs, associations and NGOs run on volunteers, donated hardware and whatever the last person set up before leaving. Nobody there signed up to be the network admin.

For them I consult free of charge: a network that is segmented and documented, backups that actually restore, a way out of subscriptions nobody remembers signing, and a setup the next volunteer can take over. Same standards as for paying clients. The invoice just says zero.

<sub>Für Vereine und gemeinnützige Organisationen berate ich kostenlos, gern auch auf Deutsch.</sub>

## How I work

- **Local first.** If it can run on my own hardware, it does. Cloud is a choice per feature, never a requirement.
- **Read-only by default.** Tools observe before they act, and ask before they write.
- **The terminal is the primary interface.** A web UI is welcome as the second one.
- **Documentation is part of the product.** If the setup cannot be rebuilt from the repo, it is not finished.
- **Built with a coding agent, reviewed like a stranger's pull request.**

<br>

<p align="center">
  <sub>
    Linux · Wayland · niri · fish · OpenWrt · WireGuard · Proxmox · Home Assistant · Docker · Python · local LLMs<br>
    GrapheneOS · Qubes OS (first upstream docs PR in 2017) · Colemak-DH · specialty coffee · running<br><br>
    All original work MIT licensed · Berlin, Germany
  </sub>
</p>
