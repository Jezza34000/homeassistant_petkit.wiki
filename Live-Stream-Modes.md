## Live Stream Modes

By default, Petkit live video stays in the lightweight direct mode.

- The camera can be viewed from Home Assistant's native camera interface.
- The `Always-on Rebroadcast` option is disabled by default.
- In this mode, the stream is not exposed as a generic HA stream source for other consumers such as custom WebRTC cards, dashboard cards that expect `stream_source()`, or external tools you want to feed from Home Assistant.

### How to enable it?

> ⚠️⚠️⚠️ DON'T ENABLE THIS FEATURE FOR NOW\
> AN ISSUE HAS BEEN REPORTED HERE => https://github.com/Jezza34000/homeassistant_petkit/issues/185

> ⚠️ This is an advanced feature that is highly resource-intensive (CPU and Network).
> If you are not 100% sure why you need this, or if you don't fully understand the technical implications.\
> Leave it disabled !


It must be modified manually via the integration files:
1. Open File Editor (or VS Code Server) in Home Assistant.
2. Navigate to: `custom_components/petkit/`
3. Open the file: `const.py`
4. Locate the following line:
```python
DEFAULT_ALWAYS_ON_STREAM = False
```
5. Change the value to `True`
6. Save the file
7. Restart Home Assistant.


When `Always-on Rebroadcast` is enabled:

- The original Petkit camera entity exposes a generic stream source through HA-managed go2rtc.
- The same camera entity also exposes rebroadcast attributes such as `stream_source_url`, `whep_internal_url`, and `whep_mirror_url`.
- The rebroadcast stream can be reused by other consumers, such as custom WebRTC cards, dashboard views, go2rtc, or other integrations that need a reusable camera stream.
- Browser viewers and external consumers can share the same upstream Petkit session instead of competing for separate sessions.

### Rebroadcast endpoints

The rebroadcast endpoints are provided by the integration and can be found in the camera entity attributes.

- `whep_mirror_url` is the public WHEP rebroadcast endpoint for external consumers.
- `whep_internal_url` is the loopback-only internal WHEP endpoint used by HA-managed go2rtc.
- `stream_source_url` is the local RTSP URL exposed through HA-managed go2rtc.

You can inspect these values from the camera entity in Home Assistant, for example in Developer Tools or from the entity details view.

Important notes:

- `whep_mirror_url` is the URL to use if you want an external go2rtc instance or another external consumer to pull the rebroadcast stream.
- `whep_internal_url` is not meant for external access. It is localhost-only and is used internally by Home Assistant.
- `stream_source_url` is mainly for Home Assistant's generic camera stream path. If your HA-managed go2rtc is loopback-only, that RTSP URL is not directly reachable from another machine.
- The old `/api/petkit/whep/...` endpoint is not used here. External consumers should use `/api/petkit/whep_mirror/{device_id}` with a Home Assistant long-lived access token in the query string.

Example external go2rtc source using query-token auth:

```yaml
streams:
  petkit_camera:
    - webrtc:http://HOME_ASSISTANT:HA_PORT/api/petkit/whep_mirror/DEVICE_ID?token=LONG_LIVED_ACCESS_TOKEN
```

> How to create a Long-Lived Access Token in Home Assistant ?

* Open Home Assistant.
* Click your user profile (bottom-left corner).
* Scroll down to the Long-Lived Access Tokens section.
* Click Create Token.
* Give it a name (for example Petkit Stream).
* Copy the generated token


Side effects of enabling `Always-on Rebroadcast`:

- Home Assistant keeps one upstream Petkit/Agora stream session prewarmed for the device.
- This uses more device, network, and cloud resources than the default direct-view mode.
- Stream startup is usually faster for additional viewers because the rebroadcast session is already alive.
