### Atlas IoT Core Home Assistant add-on

This add-on packages the existing `AtlasIOTCore` binary and web UI as a Home Assistant add-on, exposing the HTTP interface and allowing it to talk to MQTT and hardware on the host.

#### Folder layout

- Put this `atlas_iot_core` folder under your Home Assistant `/addons` directory (or the root of your GitHub add-on repository).
- Copy the following files from your existing AtlasIoT deployment into the add-on folder (same level as `Dockerfile`):
  - `AtlasIOTCore`
  - `AtlasIOTCore.pdb`
  - `AtlasIoTMQTTCore.pdb`
  - `AtlasIoTSQLLite.pdb`
  - `GPIOLibrary.pdb`
  - `SensorStandard.pdb`
  - `Alarms.pdb`
  - `appsettings.json`
  - `appsettings.Development.json` (optional)
  - `wwwroot/` directory

#### Build and install (local copy)

1. On the machine running Home Assistant (Supervisor/OS):
   - Create `/addons/atlas_iot_core` and copy the `atlas_iot_core` contents into it.
2. In Home Assistant:
   - Go to **Settings → Add-ons → Add-on Store → ⋮ → Repositories** and add a local repository pointing to this folder if needed, or use the **Reload** button for local add-ons.
   - The **Atlas IoT Core** add-on should appear; click it and press **Install**.
3. Configure options (MQTT host/port, credentials, etc.) to match your MQTT broker and AtlasIoT expectations, then **Start** the add-on.

The add-on exposes the Atlas IoT web UI on port `8080` of your Home Assistant host (or via an iFrame panel pointing at `http://homeassistant.local:8080` if desired).

