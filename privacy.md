---
title: "Speedometer (SpeedometerX : AdFree) - Privacy Policy"
---

# Privacy Policy for Speedometer

**Last updated: December 30, 2026**

**Speedometer** (listed on Google Play as **SpeedometerX : AdFree**, published by **PrdpLabs**; "the App") is a GPS speedometer and trip tracker for Android and Wear OS. This
policy explains what data the App uses, where it goes, and how you control it.

**In short:** PrdpLabs does not run user-data servers, never requires an account, and never
receives your trips or precise GPS location. Your trips stay on your device, unless you choose
to export them or turn on Google Drive sync & backup, which syncs your app's trip history across
your devices using a hidden app folder in your own Google Drive. If you turn on optional
**Automatic Road Speed Limits (Beta)**, the App downloads static, pre-built road speed-limit
tiles over HTTPS using only the coarse map area around you.

## Location data

The App uses your device's precise location (GPS) only while you are tracking a trip, which
you can start from the App, its widget, the Quick Settings tile or the watch. While tracking,
a notification is always shown. The App does not use location in the background otherwise.

If you opt in to **Automatic Road Speed Limits (Beta)**, all road matching happens on your
device using your live GPS position and locally cached road tiles; only the coarse map grid
tile identifier is sent over the network when downloading missing tiles.

## Data stored on your device

Trips you record, along with their names, notes and routes, are stored on your device. The
App has no analytics, no advertising and no tracking of any kind.

## Google Drive sync & backup (optional)

Google Drive sync & backup is off until you turn it on in **Settings → Data management** and
choose a Google account to sync and merge your trip history across your Android devices.

- **What is sent:** your finished trips, including their precise routes, times, names and
  notes. App settings are not included.
- **Where it goes:** a hidden app folder (the "appDataFolder") in **your own** Google Drive.
  The App can see only this folder: it cannot see or change any other file in your Drive.
  Other apps, and the developer, cannot see this folder.
- **How:** the data is sent directly from your device to Google over an encrypted (HTTPS)
  connection. It never passes through any server run by the developer.
- **Access:** the App requests only the `drive.appdata` permission, which is limited to its
  own folder. Access is granted and managed by Google on your device.
- **Account and device identifiers:** when you choose a Google account, the App stores that
  account's email address on your device only (excluded from system backups and never sent to
  the developer) to show which account is linked and request Drive access. Each backup also
  includes a random per-install ID in its Drive metadata so your phones can merge trips safely.
  Unlinking removes the email address from the App.
- **Your control:** **Unlink Google Account** stops backups and removes the App's access to
  your Drive. You can also choose to delete the backup from Google Drive when you unlink,
  or when you delete all trip data. You can remove the App's access at any time from your
  Google Account settings as well.

Data stored in Google Drive is also covered by
[Google's Privacy Policy](https://policies.google.com/privacy).

Speedometer's use of information received from Google APIs will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Backup files you export

You can save a backup file of your trips, or export a trip, to a place you choose. These
files contain precise routes and are not encrypted, so keep them somewhere only you can reach.

## Android system backup

If Android backup is turned on for your device, Android may back up the App's settings to
your Google account. Your trip history, downloaded road speed-limit tiles, and device-local
flags are excluded from this backup.

## Maps

When you open a trip's map, the map images are downloaded from OpenStreetMap's servers. Like
any website, those servers receive your IP address and the map area being loaded. Your
recorded route itself is not sent; it is drawn on your device. See the
[OpenStreetMap Foundation Privacy Policy](https://osmfoundation.org/wiki/Privacy_Policy).

## Automatic Road Speed Limits (optional Beta)

Automatic Road Speed Limits is off until you turn it on in **Speed Limit Settings** or
**Settings → Alerts & Speed Limit**.

- **What is sent:** static HTTPS `GET` requests to `https://road-data.prdplab.com` (public,
  read-only road-limit files hosted on Cloudflare) to download the release manifest, regional
  checksum indexes, and coarse zoom-12 (`z12`) road-limit tiles (roughly 5–10 km squares
  depending on latitude; about 7.5 × 7.5 km at mid-latitudes). Like any HTTPS request,
  Cloudflare receives the requested file path (coarse grid ID), your IP address, and a generic
  `User-Agent` header containing the app package name and version.
- **What is not sent:** your precise GPS coordinates, speed, trip history, routes, user
  accounts, cookies, or device/install identifiers. Road matching runs entirely on your device.
- **Ephemeral handling:** PrdpLabs does not collect or store request logs (Cloudflare HTTP
  request log export is disabled). Cloudflare processes requests to serve cached files and
  apply basic rate-limiting against abuse; see
  [Cloudflare's Privacy Policy](https://www.cloudflare.com/privacypolicy/).
- **Local cache and controls:** Downloaded road-limit tiles are cached on your device (up to
  100 MB, excluded from Android system backups) so previously driven areas work offline. You
  can restrict downloads to Wi-Fi only in Speed Limit Settings, turn Automatic Road Speed
  Limits off at any time, or remove cached tiles in **Settings → Data management → Clear road
  limit cache**.
- **Open data attribution:** Road speed-limit tiles are derived from OpenStreetMap data
  (© OpenStreetMap contributors) and made publicly available as a Derivative Database under
  the [Open Database License (ODbL 1.0)](https://opendatacommons.org/licenses/odbl/) at
  [https://road-data.prdplab.com/v1/manifest.json](https://road-data.prdplab.com/v1/manifest.json).

## Wear OS watch

If you use the watch app, the phone sends live speed and trip statistics to your watch, the
watch can start and stop tracking, and trips recorded on the watch are copied to your phone.
This happens through Google Play services between your own devices only.

## Purchases and reviews

Optional support purchases are handled by Google Play. The App never sees your payment
details. The App may also ask you to rate it through Google Play's in-app review.

## Permissions

| Permission | Purpose |
|------------|---------|
| Location (precise and approximate) | Show your speed, record trips, and match road speed limits on-device if enabled |
| Foreground service (location) | Keep recording a trip while the App is in the background |
| Notifications | Show your speed and trip progress while recording |
| Internet | Map images, optional Google Drive backup, and optional road speed-limit tiles if you turn them on |
| Vibration | Haptic alerts when you go over your speed limit |

## Keeping and deleting your data

Trips stay on your device until you delete them, or until auto-delete removes them if you
turned it on. **Settings → Data management → Delete all trip data** erases them, and can also
delete your Google Drive backup. Downloaded road speed-limit tiles can be removed at any time
using **Settings → Data management → Clear road limit cache**. Uninstalling the App removes
all data stored on your device. A Google Drive backup stays in your Drive until you delete it
from the App, or until you remove the App's data in your Google Drive settings.

## How to delete your data {#delete-your-data}

**Speedometer** (**SpeedometerX : AdFree** on Google Play, published by **PrdpLabs**) keeps your trips on your device and, if you turned it on, in a hidden folder
in your own Google Drive. The developer never receives or stores your trips or personal data.

**Delete your trips and your Google Drive backup**
1. Open Speedometer and go to **Settings → Data management**.
2. Tap **Delete all trip data**.
3. To remove the Google Drive backup as well, choose to delete it from Google Drive when asked.

**Delete only the Google Drive backup**
1. Go to **Settings → Data management**.
2. Tap **Unlink Google Account**, then choose **Unlink & delete backup from Google Drive**.

**Delete downloaded road speed-limit tiles**
1. Go to **Settings → Data management**.
2. Tap **Clear road limit cache**.

You can also remove Speedometer's access in your Google Account settings, or delete its
hidden data in Google Drive under **Settings → Manage apps → Speedometer → Delete hidden app data**.

**What is deleted:** all trips and their recorded routes, names and notes (or cached road
speed-limit tiles when clearing the road limit cache).
**What is kept:** backup files you exported yourself, which you manage. Uninstalling the app
removes everything stored on the device. Deletion takes effect immediately; nothing is kept
by the developer.

## Children's privacy

The App is not directed at children under 13 and does not knowingly collect personal
information from them.

## Changes to this policy

If this policy changes, the new version will be posted here with a new "Last updated" date.

## Contact

Questions about this policy: [prdplabs@gmail.com](mailto:prdplabs@gmail.com)
