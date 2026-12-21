# Fork Notes

This fork (`amitbet/xiaozhi-esp32`) adds a server-initiated **intercom / PA** mode and two MQTT/UDP
fixes so the firmware works with a self-hosted hub and a standard Mosquitto broker. The server side is
`xiaozhi-hub` in the [homeauto](https://github.com/amitbet) repository (`compose/xiaozhi-hub`).

- Upstream: `78/xiaozhi-esp32`, forked at `64b57d0`.
- Fork commits: `747f58d` (intercom + MQTT fixes), `eb276d4` (this file), then the room-name tool (item 5), audio controls (item 6) and silent calls plus `notify` without the popup (item 7) the silent wake word (item 8), the K1 call key (item 9) and the notify LED colour (item 10).
- Protocol reference: [`docs/intercom.md`](docs/intercom.md).

Line numbers below are as of `747f58d`; search for the quoted symbols after an upstream merge, since lines drift.

## Merging upstream

```sh
git remote add upstream https://github.com/78/xiaozhi-esp32.git   # once
git fetch upstream
git merge upstream/main
```

Conflicts are most likely in `main/application.cc` (upstream changes it often), the long `depends on`
list of `USE_DEVICE_AEC` in `main/Kconfig.projbuild`, and the LED `switch` statements. Resolve them by
keeping upstream's code **and** re-adding the fork's lines described below. Then run the checks at the end.

## 1. Intercom device state (feature, `CONFIG_ENABLE_INTERCOM`)

The server sends `{"type":"intercom","state":"start","mode":"duplex"|"receive","caller":"..."}` or
`{"type":"intercom","state":"stop"}`. The device enters a dedicated state that plays incoming audio and,
in duplex mode, streams the microphone continuously. A repeated `start` changes mode mid-call
(push-to-talk). The button hangs up; a busy device answers `busy`.

| What | Where |
|---|---|
| New state `kDeviceStateIntercom` (after `kDeviceStateNotifying`) | `main/device_state.h:13` |
| State name `"intercom"` (must stay at the same index as the enum) | `main/device_state_machine.cc`, `STATE_STRINGS` |
| Transitions `Idle→Intercom`, `Connecting→Intercom`, `Intercom→Idle` | `main/device_state_machine.cc:79`, `:88`, `:103` (`IsValidTransition`) |
| Message dispatch `"intercom"` (guarded by `#if CONFIG_ENABLE_INTERCOM`) | `main/application.cc:623`, in the `OnIncomingJson` lambda of `InitializeProtocol()` |
| Play incoming audio while in Intercom (not only Speaking) | `main/application.cc:559`, `OnIncomingAudio` lambda |
| State entry: status text, caller, performance power, wake word off, `EnableVoiceProcessing(mic)`, popup sound only when the start message has `"chime": true` (`intercom_chime_`) | `main/application.cc:1074`, `case kDeviceStateIntercom` in `HandleStateChangedEvent()` |
| Handlers `HandleIntercomMessage`, `StartIntercom`, `ContinueStartIntercom`, `SetIntercomMic`, `StopIntercom` | `main/application.cc:1193`–`1300`; declarations `main/application.h:177` |
| Members `intercom_mic_enabled_`, `intercom_caller_`, `intercom_chime_` | `main/application.h:154` |
| Button (`ToggleChatState`) hangs up during a call | `main/application.cc:796`, top of `HandleToggleChatEvent()` |
| `WakeWordInvoke` (board buttons) hangs up during a call | `main/application.cc:1431` |
| Network loss ends the call | `main/application.cc:322`, `HandleNetworkDisconnectedEvent()` |
| Device→server `intercom` `stop`/`busy` | `Protocol::SendIntercomState`, `main/protocols/protocol.cc:108`, `main/protocols/protocol.h:69` |
| Kconfig option `ENABLE_INTERCOM` (default `n`) | `main/Kconfig.projbuild:1020`, after `RECEIVE_CUSTOM_MESSAGE` |
| Status string `INTERCOM` (en-US; he-IL translation; other locales fall back to en-US) | `main/assets/locales/en-US/language.json:30`, `he-IL/language.json:27` |
| LEDs treat Intercom like Speaking | `main/led/gpio_led.cc`, `single_led.cc`, `circular_strip.cc` (`case kDeviceStateIntercom`) |
| Wi-Fi config mode resets the protocol from Intercom too | `main/boards/common/wifi_board.cc:203`, `EnterWifiConfigMode()` |

Merge notes:

- If upstream adds device states, keep `kDeviceStateIntercom` and its `STATE_STRINGS` entry at matching
  positions. `GetStateName()` indexes the array by enum value.
- If upstream adds a new `switch (state)` over `DeviceState` (LEDs, boards), add `kDeviceStateIntercom`
  next to `kDeviceStateSpeaking`/`kDeviceStateNotifying`.
- If upstream changes how `Notifying` is handled (the closest analogue), mirror the change for Intercom.
- `SetIntercomMic(true)` relies on `AudioService::EnableVoiceProcessing(true)` resetting the decoder. If
  upstream changes that, re-check the popup sound in the state-entry code and the push-to-talk switch.
- Not cherry-pickable in pieces: the state, the state machine entries, the handlers, and the Kconfig
  option depend on each other. With `CONFIG_ENABLE_INTERCOM=n` the device never enters the state.

## 2. Board variant with AEC for the Waveshare ESP32-S3-AUDIO-Board

| What | Where |
|---|---|
| Build variant `esp32-s3-audio-board-intercom` (existing variant unchanged) adding `CONFIG_ENABLE_INTERCOM=y`, `CONFIG_USE_DEVICE_AEC=y` | `main/boards/waveshare/esp32-s3-audio-board/config.json:21` |
| Wake word **Jarvis** instead of 你好小智 (`CONFIG_SR_WN_WN9_NIHAOXIAOZHI_TTS=n`, `CONFIG_SR_WN_WN9_JARVIS_TTS=y`). The model is packed into the assets image (`generated_assets.bin` at `0x800000`), so flash it along with the app | same `config.json` variant |
| Allow `USE_DEVICE_AEC` on this board (it has a hardware reference input, `AUDIO_INPUT_REFERENCE true`) | `main/Kconfig.projbuild:972`, end of the `USE_DEVICE_AEC` `depends on` list |

Merge notes: upstream keeps extending that `depends on` list. On conflict, take upstream's list and
append `|| BOARD_TYPE_WAVESHARE_ESP32_S3_AUDIO_BOARD`. The variant name is the OTA-reported board name;
the hub offers firmware by that name (`<data>/firmware/esp32-s3-audio-board-intercom.bin`).

With device AEC on, `GetDefaultListeningMode()` returns realtime, so voice-assistant conversations also
become full duplex. That is intended.

## 3. MQTT: subscribe to `subscribe_topic` (fix, needed for Mosquitto)

Upstream never subscribes to a topic; it relies on xiaozhi's own broker pushing messages to the
client. Mosquitto (and standard brokers) only deliver to subscribers, so server messages never arrived.

| What | Where |
|---|---|
| Read optional `subscribe_topic` from the `mqtt` settings (written from the OTA response) | `main/protocols/mqtt_protocol.cc:88`, `StartMqttClient()` |
| Subscribe on every connect | `main/protocols/mqtt_protocol.cc:112`, `mqtt_->OnConnected` lambda |
| Member `subscribe_topic_` | `main/protocols/mqtt_protocol.h:44` |

This is standalone and cherry-pickable. It is a no-op when the key is absent, so it is safe with the official
server. It could be proposed upstream.

## 4. MQTT/UDP: header-only announce packet when the channel opens (fix)

The server learns a device's UDP address from its first datagram. In a receive-only intercom call (PA),
the mic is off, so without this packet the server could never send audio.

| What | Where |
|---|---|
| After the UDP connect, send the 16-byte header with `payload_len` 0 and the next sequence number | `main/protocols/mqtt_protocol.cc:384`–`392`, end of `OpenAudioChannel()` |

Merge notes: `CreateUdp()` returns a `unique_ptr`; the code converts it to `shared_ptr` before storing it in
`udp_`. If upstream changes channel ownership, keep the send after `udp_` is set, outside
`channel_mutex_`. Servers must ignore zero-length packets as audio; `xiaozhi-hub` does. This is standalone
and cherry-pickable.

## 5. Room name shown on the idle screen (feature, `CONFIG_ENABLE_INTERCOM`)

The hub names each speaker after its room and pushes the name with an MCP tool call over MQTT
(`tools/call` of `self.intercom.set_name` with `{"name": "Kitchen"}`). The device stores it in NVS and
shows it instead of "Standby" when idle. An empty name restores "Standby".

| What | Where |
|---|---|
| User-only MCP tool `self.intercom.set_name` (max 40 chars) | `main/mcp_server.cc`, end of `AddUserOnlyTools()`, guarded by `#if CONFIG_ENABLE_INTERCOM` |
| `Application::SetDeviceName` (schedules, persists NVS `intercom`/`name`, refreshes idle status) and `GetDeviceName` | `main/application.cc`, before `Application::Schedule`; declarations `main/application.h` (public section, after `PlaySound`) |
| Name loaded at boot | top of `Application::Initialize()` |
| `StandbyStatus()` replaces `Lang::Strings::STANDBY` in `DismissAlert()` and the `kDeviceStateIdle` case of `HandleStateChangedEvent()` | `main/application.cc` |

Merge notes: if upstream adds new places that set the idle status to `Lang::Strings::STANDBY`, use
`StandbyStatus()` there too. Some emoji displays (`electron_emoji_display.cc`, `otto_emoji_display.cc`,
`esp-hi/emoji_display.cc`, `emote_display.cc`) match the status text against `STANDBY`. The name only
replaces it on intercom builds, where the name is set, so those boards are unaffected unless they enable
intercom. NVS key `intercom`/`name` is persistent API.

## 6. Speaker volume and mic sensitivity from the hub (feature, `CONFIG_ENABLE_INTERCOM`)

The hub reads and sets both per speaker over MQTT MCP calls. Volume already had a tool upstream
(`self.audio_speaker.set_volume`, persisted by `AudioCodec` in NVS `audio`/`output_volume`). The fork adds:

| What | Where |
|---|---|
| User-only tools `self.intercom.set_mic_gain` (`gain` 0-37 dB, persisted in NVS `intercom`/`mic_gain` as tenths of a dB) and `self.intercom.get_audio` (returns `{"volume", "mic_gain", "mic_gain_max"}`) | `main/mcp_server.cc`, `AddUserOnlyTools()`, in the same `#if CONFIG_ENABLE_INTERCOM` block as `set_name` |
| Saved mic gain restored at boot | `Application::Initialize()`, right after `audio_service_.Initialize(codec)` |
| `BoxAudioCodec::SetInputGain` override so a change applies while the mic is open (upstream applies the gain only in `EnableInput`) | `main/audio/codecs/box_audio_codec.cc`/`.h` |

Merge notes: if upstream starts calling `SetInputGain` from board code or persists input gain itself,
reconcile with the NVS `intercom`/`mic_gain` value (the fork's value is applied after codec init). The
`BoxAudioCodec` override takes `data_if_mutex_` like `EnableInput`. Keep that if upstream changes the locking.

## 7. `notify` without the popup (`"chime": false`)

Not behind `CONFIG_ENABLE_INTERCOM`: it extends the upstream `notify` message. The hub rings speakers
with `notify` and a ring sound, and the popup before a ring would be a second alert.

| What | Where |
|---|---|
| Parse optional `chime` (default true) and pass it on | `main/application.cc`, `"notify"` branch of the `OnIncomingJson` lambda |
| `StartNotification(url, subtitles, chime = true)` skips `PlaySound(OGG_POPUP)` when false | `main/application.cc`, `Application::StartNotification`; declaration `main/application.h` |

Merge notes: if upstream changes `StartNotification`'s signature or moves the popup, keep the flag.
Documented in `docs/notify.md`.

## 8. Wake word: lights only, no sound (`CONFIG_ENABLE_INTERCOM`)

With no assistant behind the hub, a false "Jarvis" should not make noise. The hub no longer sends an
alert (the firmware plays `OGG_VIBRATION` with every alert) and closes the channel after 3 s.

| What | Where |
|---|---|
| `kWakeWordSound` (false in intercom builds) replaces the popup on wake: `PlaySound(OGG_POPUP)` in the Listening branch of `HandleWakeWordDetectedEvent()`, and `play_popup_on_listening_ = true` there and in `ContinueWakeWordInvoke()` | `main/application.cc`, top of file and those functions |
| LED ring shows a spinning blue light (`Scroll`) in Listening instead of solid red | `main/led/circular_strip.cc`, `OnStateChanged()`, `#if CONFIG_ENABLE_INTERCOM` case |

Merge notes: if upstream adds more popup calls on the wake path, gate them with `kWakeWordSound` too.

## 9. Call key K1 and room-to-room ringing (`CONFIG_ENABLE_INTERCOM`)

The hub rings one speaker from another ("Jarvis, call the kitchen"). The firmware only tracks whether a
room call is waiting for the call key; the ring sounds are ordinary `notify` messages from the hub.

| What | Where |
|---|---|
| K1 polled on the TCA9555 (EXIO9; the expander's interrupt is not wired) by a small task, 20 ms period, 40 ms debounce; idle level read at boot | `main/boards/waveshare/esp32-s3-audio-board/esp32-s3-audio_board.cc`, `CallKeyTask`/`InitializeCallKey` |
| `Application::IntercomKey()`: hang up in a call, `answer` a pending ring, `stop` a pending dial, else `ToggleChatState()` | `main/application.cc`, before `StandbyStatus()`; declaration `main/application.h` (public) |
| `intercom` `ring`/`dial` messages set `intercom_ring_` and its status text; `stop` and `start` clear it | `HandleIntercomMessage`, `StartIntercom`, `SetIntercomRing` in `main/application.cc` |
| Pending ring expires 15 s after the last refresh | `MAIN_EVENT_CLOCK_TICK` branch of the main loop |
| `StandbyStatus()` returns the ring text; the Notifying state keeps it while a ring plays | `main/application.cc` |
| LED ring blinks green while a ring is pending (Idle or Notifying) | `main/led/circular_strip.cc`, top of `OnStateChanged()` |

Merge notes: if upstream adds TCA9555 input handling or buttons on the expander for this board, fold K1 into it.
The `intercom_ring_` enum lives in `Application`'s private section, before its first use.

## 10. Notify LED colour (`"led"`, `"led_s"`; `CONFIG_ENABLE_INTERCOM`)

Node-RED sends the same short ding for different events; a colour tells them apart (the front door is green).

| What | Where |
|---|---|
| Parse `led`/`led_s` in the `"notify"` branch and call `SetNotifyLight` before `StartNotification` | `main/application.cc`, `OnIncomingJson` lambda |
| `SetNotifyLight` (colour names), `GetNotifyLight`; seconds counted down on the clock tick | `main/application.cc`, before `IntercomKey()`; `main/application.h` |
| Ring breathes in the colour while Idle/Notifying and the light is active; plain notifies are soft white instead of green | `main/led/circular_strip.cc`, top of `OnStateChanged()` |

## 11. Assistant follow-up light (`"listening"`; `CONFIG_ENABLE_INTERCOM`)

After a spoken assistant reply the hub keeps listening through an intercom call (it cannot start the
Listening state without the wake word). `{"type":"intercom","state":"start","mode":"duplex","listening":true}`
makes the ring spin blue, as after the wake word, instead of the call colour.

| What | Where |
|---|---|
| Parse `listening` in the `start` branch; set `intercom_listening_` before `StartIntercom` | `main/application.cc`, `HandleIntercomMessage()` |
| A repeated `start` refreshes the LEDs; `StopIntercom` clears the flag | `main/application.cc`, `StartIntercom()`, `StopIntercom()` |
| Member `intercom_listening_`, `IsIntercomListening()` (only while the mic is on) | `main/application.h` |
| Blue spin while Intercom and listening | `main/led/circular_strip.cc`, top of `OnStateChanged()` |

## 12. LED ring: 7 LEDs in RGB order (Waveshare ESP32-S3-AUDIO-Board)

Upstream drives this board's ring as 6 LEDs; the board has 7 (Waveshare wiki: "7x surround RGB LEDs",
GPIO 38). The 7th never got data and showed whatever it latched at boot (stuck red, later blue).
The LEDs also take RGB byte order, not WS2812's GRB: with upstream's GRB, red and green swap (a green
notify showed red, a red one green; blue was right). Checked on hardware 2026-10-04.

| What | Where |
|---|---|
| `color_format` constructor argument (default GRB) | `main/led/circular_strip.h`, `circular_strip.cc` constructor |
| `CircularStrip led(BUILTIN_LED_GPIO, 7, LED_STRIP_COLOR_COMPONENT_FMT_RGB)` (upstream: 6, GRB) | `main/boards/waveshare/esp32-s3-audio-board/esp32-s3-audio_board.cc`, `GetLed()` |

Merge note: if upstream fixes the count or order itself, take theirs.

With the order fixed, Speaking and Intercom (upstream `{low, default, low}`) turned green, the same as the front-door
notify. Intercom builds give them `{default, low, low}`, the pink they showed before the fix
(`main/led/circular_strip.cc`, `OnStateChanged()` switch).

## 13. Documentation

- `docs/intercom.md`: the intercom protocol, transport requirements, and items 3–4.
- `FORK_NOTES.md`: this file.

## 14. Wi-Fi: pick the strongest AP and roam (vendored `78/esp-wifi-connect`)

The house has two APs with the same `be-iot` SSID on different channels, one per floor (concrete between them).
Upstream scans only the last-used channel at boot and never changes AP once connected, so a speaker could sit on
the far AP with a link that stays associated but drops most packets (the hub saw it go online/offline every few
minutes while the AP never logged a disconnect).

`78/esp-wifi-connect` is vendored at `vendor/esp-wifi-connect` (copied unchanged from 3.3.x in its own commit)
and wired in with `override_path` in `main/idf_component.yml`. `managed_components/` stays gitignored.

| What | Where |
|---|---|
| Always scan every channel; the saved-channel fast path is off | `vendor/esp-wifi-connect/wifi_station.cc`, `StartScan()` |
| Pin the BSSID chosen from our signal-sorted scan (upstream let a fast scan join the first same-SSID AP on the channel) | `StartConnect()` |
| Roam timer: every 30 s while connected; two readings weaker than -70 dBm start a background scan; switch to a same-SSID AP at least 8 dB stronger (`ROAM_*` defines); a scan that finds nothing better backs off (1, 2, 4 … up to 15 min) because scanning off-channel glitches call audio | `CheckRoam()`, `HandleRoamScanResult()`, the `roam_pending_` branch in `WIFI_EVENT_STA_DISCONNECTED` |
| `WifiStation::Rescan()` / `WifiManager::Rescan()`: disconnect and scan all channels | `wifi_station.cc`, `wifi_manager.cc` |
| Hub-silence watchdog (`CONFIG_ENABLE_INTERCOM`): the hub probes every 15 s, so 90 s with nothing from it while Wi-Fi looks connected calls `Rescan()`; backs off 90 s → 3 → 6 → 12 → 15 min while the hub stays silent, resets when it is heard again; skipped while upgrading/activating/configuring | `Application::CheckHubSilence()` (`main/application.cc`, called every 5 clock ticks), `Protocol::last_incoming_time()` |

Merge notes: when upstream bumps `78/esp-wifi-connect`, diff the new release against the vendored copy's first
commit, take upstream's changes and re-apply the `Fork (roaming)` blocks (search for that string). 802.11k/v
(`CONFIG_ESP_WIFI_11KV_SUPPORT`) is left off: the pinned BSSID and our own roaming cover it.

## Checks after a merge

1. Build the variant (the ESP-IDF `release-v6.1` image currently fails on the `78__uart-uhci` component;
   `v6.0.2` works):

   ```sh
   docker run --rm -v "$PWD":/project -w /project espressif/idf:v6.0.2 bash -c \
     'git config --global --add safe.directory /project && . $IDF_PATH/export.sh >/dev/null && \
      python3 scripts/build.py waveshare/esp32-s3-audio-board --name esp32-s3-audio-board-intercom'
   ```

2. Run the host tests: `python3 -m unittest discover -s scripts/tests`.
3. Run the hub's end-to-end test with a simulated device (homeauto `compose/xiaozhi-hub/tests/e2e.py`).
   It exercises the MQTT hello, UDP announce, push-to-talk mode switch, and hangup.
4. On hardware: flash it (or update it over the air: put the `.bin` in the hub's `data/firmware/`
   and call the `self.upgrade_firmware` MCP tool with its `http://<hub>:8003/firmware/<file>.bin` URL), confirm it reaches `idle` over MQTT, then call it from the hub UI or the Home
   Intercom DynApp. Check hold-to-talk (speaker plays and its mic is off), release (the device mic is heard),
   the button hangup, announce to all, and an open call without echo.
