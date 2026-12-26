# DPF/OPF Monitor for BMW iDrive 7 and 8

![DPF/OPF Monitor](apps/idrive7_dpf_app/icon.png)

Track soot, exhaust temperatures, differential pressure and regeneration on your BMW’s central display. **DPF/OPF Monitor** supports diesel particulate filters (DPF) and offers a read-only preview for petrol particulate filters (OPF) on selected BMW engine controllers.

- **Live monitoring** combines five-minute graphs, grouped diagnostic replies, regeneration history, background tracking and optional [KOMBI notifications](https://github.com/robertnisipeanu/idrive-apps/tree/main/native/cluster-render).
- **Realistic 3D cutaways** modeled after original BMW components show the filter cores, glow plugs, EGR cooler, ignition and Double VANOS in motion. Demo mode lets you explore them without a vehicle.
- **Forced regeneration request (diesel only)** is an experimental, opt-in feature. After two confirmations, the app requests a driving regeneration. The DDE decides when conditions allow it. Stationary regeneration is unavailable. [Read the warning before use](#experimental-driving-regeneration-request).

Monitoring was developed on a BMW X5 G05 25d with iDrive 7. The regeneration request has only been tested with simulated responses.

**Compatibility** — Thanks to [Giuseppe Salatino's ID8 work](https://github.com/giuseppesalatino-boop/mgu-apps-id8), the same package is expected to work on ID7 and ID8. I have no access to an ID8 vehicle to test compatibility. The wide layout was checked in the emulator. Store installation and operation on ID8 hardware remain unverified.

**New in v0.2.12** On supported iDrive 7 clusters, KOMBI alerts now work without an active map. Choose **Default** or **Always visible** in [Notification type](#kombi-notification-type-on-idrive-7).

**Installation fix in v0.2.11** — Fixes MGU Store updates on head units that cannot read `statusGearboxDrive`. If v0.2.10 failed to install, update directly from v0.2.9. [Release notes](RELEASE_NOTES.md)

## Screenshots

### Diesel · DPF, glow plugs and EGR

![DPF/OPF Monitor showing a regeneration](screenshots/overview.gif)

![Four glow plugs heating to red and cooling down](screenshots/glow-plugs.gif)

![EGR](screenshots/egr.gif)

### Petrol preview (simulated)

![OPF Overview during a simulated active regeneration](screenshots/opf.gif)

![3D VIEW showing ignition and combustion](screenshots/ignition.gif)

![3D VIEW showing Double VANOS and gas flow](screenshots/vanos.gif)

### Live Data

On diesel, choose **DPF**, **EGR** or **Glow plugs** above the readings. Disable **Live data: show raw replies** to see the charts. In raw mode, press the group button at the top left to cycle through the tables. EGR shows exhaust gas temperature after the high-pressure cooler (484D) and **engine coolant** from CDS. The separate EGR coolant signal (49A3) produced implausible readings on a cold engine. Only the raw table requests it and shows the bytes without a temperature. After the first vehicle reading, Auto stays in live mode during signal loss.

![Live Data](screenshots/live_data.png)

### Regeneration History
![History](screenshots/history.png)

### DPF regeneration request · Experimental (simulated)

Requests regeneration while driving on supported diesel engines. The engine controller decides when to start. [Read the warning before use](#experimental-driving-regeneration-request).

![Experimental regeneration page with simulated data](screenshots/regeneration-demo.png)

### Notifications on Kombi
![KOMBI notification on the map and in Assisted Driving View](screenshots/kombi.jpg)

## Installation

- You need a rooted iDrive unit with [MGU Store](https://github.com/robertnisipeanu/mgu-store) installed.
- Add `sas46/idrive7_dpf_app` as a repository in MGU Store, then install **DPF/OPF Monitor**.
- Open **Settings → Language** to choose English (default), Italiano or 简体中文. Change distance and temperature units under **Settings → Units**.

## Monitoring

- **Overview** shows soot mass, filter temperature, differential pressure and regeneration status. Tap **Issues?** to [report missing readings](#reporting-missing-readings).
- **Live Data** shows five-minute charts. Enable **Various settings → Live data: show raw replies** to inspect UDS and OBD responses.
- **History** records monitored diesel cycles. Final soot mass appears only when a fresh reading is available.
- **Background monitoring** keeps regeneration alerts and Home widgets updated while the app is off screen. Disable it to pause polling when you leave the app.
- **Demo data** lets you explore the app with simulated readings. Choose **Always** for Demo or **Never** for vehicle data. Missing live values appear as `--`.

### Diesel · DPF

- **3D VIEW** shows the DPF, glow plugs and EGR cooler. Available readings depend on the engine controller.
- **Glow plug layout** supports Auto, B37, B47 and B57. Individual cylinder readings depend on the controller.
- **EGR** uses pre-DPF temperature as a hot-side reference. The coolant value comes from the engine coolant sensor.

### Petrol · OPF preview

- Select **Settings → Various settings → Engine profile → Petrol** if automatic detection misses your engine.
- **3D VIEW** includes OPF, VANOS and Ignition. Choose **Ignition layout** to match your engine. **Ignition Animation** defaults to OFF because it can affect performance.
- **Live Data** groups OPF, combustion, VANOS, air/turbo and ignition readings. Tap the group heading to switch tables.
- Enable **Two OPFs installed** only after confirming that your car has two physical filters. Total OPF mass includes ash. Load percentage appears only when the controller reports it.
- Petrol diagnostics are read-only. Regeneration alerts require a verified controller signal. [Check supported DMEs and readings](PETROL_DME_MAPPING.md).

### iDrive 7 Home widgets

- Add **DPF/OPF Monitor** when editing a Home page. Tap the widget to open the app.
- **Compact** shows soot or load, temperature, regeneration status and distance since regeneration. **Large** adds the filter cutaway and differential pressure.
- Under **Various settings**, select the DPF or OPF reading and adjust the large widget size. **Large widget: BMW text** defaults to ON.
- Home widgets are available on iDrive 7 only.

## Regeneration notifications

Choose which stages to receive — **requested**, **in progress** and **completed**. Test notifications while parked. Tests cycle through the three stages every two seconds.

### KOMBI notification type on iDrive 7

Open **Settings → Instrument cluster notification settings**.

- **Cluster Render** must be installed for instrument cluster alerts. Install it through MGU Store if prompted, then select **Check again**. Once it shows **Ready**, enable notifications and run **Show test notification**.
- **Notification type → Default** shows a small alert on the map. With Assisted Driving View or no active map, supported clusters automatically show a timed large card.
- **Notification type → Always visible** keeps the large card on screen while regeneration is requested or running. The completion alert still times out.
- **Position (Always visible option)** lets you test, move and resize the large card. Use the arrows or controller and **Zoom − / +**.

**BC button functions are unavailable while the large card is visible.**

### Sound and iDrive screen

- **Instrument cluster notification settings → Audio Notification Settings** controls the BMW gong. Sound defaults to ON and works independently of Cluster Render.
- **Settings → iDrive screen notifications** controls experimental iDrive 7 alerts. Automatic screen alerts default to OFF.
- **Notification Center** is the default mode. It requests a BMW banner and a list entry. **Native Popup** shows a dialog for 3, 5 or 10 seconds.
- **Alerts may appear while reversing.** The GitHub package omits the gearbox signal for compatibility.

## Reporting missing readings

1. Leave the affected page open for a few polling cycles.
2. While parked, open **Overview → Issues?** or **Settings → Diagnostic readings** and select the QR icon.
3. Scan and copy all numbered parts into a GitHub issue or private message. Include your vehicle, iDrive version and the affected page. For KOMBI issues, include the **Cluster Render status** and any waiting reason.

The report covers readings attempted so far. It includes controller details, failed identifiers and selected raw replies. It excludes the VIN and full log. Nothing is sent automatically.

<details>
<summary>QR copying tips and diagnostic details</summary>

- If your scanner opens a search, try **Copy via email draft**. Copy the message body and discard the draft without sending. Mail apps may sync drafts.
- Opening the report takes a snapshot. Older raw replies can differ from current readings. Unsupported fields may still show `--` after a successful report.
- On DME8FF_R `0F26B4`, enable raw replies and use **Live Data → OPF → Read once** to check `54B6` and `54B7`. Automatic polling skips these IDs.
- For notification issues, describe what you saw or heard. A successful service reply alone cannot confirm a visible banner or audible gong.

</details>

## Experimental driving regeneration request

**Diesel only. Incorrect use may damage the DPF or engine. Do not interact with the display while driving.** This feature has only been tested with simulated responses.

- Monitoring is read-only by default. **Settings → Various settings → Enable regeneration page** adds the Regeneration tab.
- On a vehicle, **REQUEST REGEN → ARE YOU SURE?** authorizes one diagnostic write. Confirmation expires after 10 seconds or when you leave the page. Demo only simulates the request.
- The write sets the stored fuel consumption since regeneration to **200 L** and may affect fuel data. The DDE decides whether and when to regenerate. Stationary regeneration is unavailable.
- Acceptance confirms the write only. A timeout leaves the outcome unknown. The app never retries automatically and blocks further attempts for ten minutes.

<details>
<summary>Controller checks and technical references</summary>

- The app checks [DDE identification](apps/idrive7_dpf_app/regeneration-status.js), regeneration status and lock before sending. Missing data, an unknown controller, an active lock or an existing request or cycle prevent the write.
- Temperature indicators are references only. They cannot establish readiness. Matching a DDE identifier does not guarantee hardware compatibility.
- See [Hubert Rybak’s Diesel documentation](https://github.com/Hubert-Rybak/bmw-apps/blob/main/apps/hr_diesel/README.md#request-regeneration) for the request method.

</details>

## Contributing

<details>
<summary>Translations</summary>

- Copy the [template](translations/template.json) into the [language folder](translations/languages) using a filename such as `de.json`.
- Set `name` to the native language name. Translate values and preserve English keys, units and identifiers. See the [phrase guide](translations/PHRASE_GUIDE.md).
- Open a pull request against `main`. Include screenshots for clipped text or missing characters.

</details>

<details>
<summary>Local development on Windows</summary>

Install Python 3 and Node.js. Place the OAP SDK from your own MGU in `oap-sdk/` at the project root. Never commit the SDK.

```cmd
python kit\tools\build.py idrive7_dpf_app
node kit\tools\preview.js dist\idrive7_dpf_app preview BTN_LIVE BTN_HISTORY
node tests\readonly-diag.test.js
```

</details>

## Credits and licensing

- Simplified Chinese translation and fonts by [JackieZ123430](https://github.com/sas46/idrive7_dpf_app/pull/2).
- BMW gong references — [MGU Speedcam](https://github.com/tensai011/mgu-speedcam/blob/main/apps/sheyar_speedcam/main.js) and [Cluster Redline](https://github.com/jaimeen77-cmyk/apps/blob/main/apps/cluster_redline/gong.js).
- [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Changelog](CHANGELOG.md)
