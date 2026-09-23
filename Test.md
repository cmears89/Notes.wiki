# PrintQueue

A small self-hosted web app for your 3D printing to-do list. Paste a link to a model (Printables, MakerWorld, Thingiverse, Cults3D, or a direct STL/3MF link) and PrintQueue:

- adds it to a shared, reorderable queue (up next, on the printer, finished)
- reads the model page for filament type, colour and grams, print settings, and the bill of materials (screws, heat-set inserts, nuts, bearings, magnets, rods, electronics and so on)
- downloads the model files when it can and measures them, so you get a weight estimate even when the page doesn't list one
- adds everything up on the dashboard under **What you'll need**: grams (and approximate metres) per material and colour, and a combined parts list with quantities, with a button to copy it as a shopping list

It has sign-in with multiple users (admins can add people), and everything lives in one SQLite database plus a folder of model files.

## Install on TrueNAS SCALE

These steps are for TrueNAS SCALE 24.10 (Electric Eel) or newer, where Apps run on Docker. You'll need a shell on the TrueNAS box (System > Shell, or SSH).

**1. Copy the source onto a dataset.** For example, unzip this folder to `/mnt/tank/apps/printqueue/src` (replace `tank` with your pool name throughout). An SMB share or `scp` works fine for this.

**2. Build the image.**

```sh
sudo docker build -t printqueue:latest /mnt/tank/apps/printqueue/src
```

**3. Make a folder for the data** and give it to the TrueNAS `apps` user (UID 568):

```sh
sudo mkdir -p /mnt/tank/apps/printqueue/data
sudo chown 568:568 /mnt/tank/apps/printqueue/data
```

**4. Install the app.** In the TrueNAS web UI go to **Apps > Discover Apps**, open the three-dot menu, choose **Install via YAML**, name it `printqueue`, and paste the contents of `compose.yaml`. Change the volume path to match your pool, and set `TZ` if you like. Save.

**5. Open it** at `http://<truenas-ip>:30080`. The first visit asks you to create the admin account. After that you can add other people from the **People** page.

### Updating

Copy the new source over the old, rebuild the image with the same `docker build` command, then in Apps click the app, choose **Edit** and **Save** (or stop and start it) so it picks up the new image. Your data folder is untouched.

### Older TrueNAS SCALE (24.04 and earlier)

Those versions run apps on Kubernetes and can't use a locally built image directly. Build the image on another machine, push it to a registry you control (Docker Hub, GHCR or a local registry), then install it with **Custom App**: container port 8080, a host path volume mounted at `/data`, and the environment variables below.

### Backups

Everything is in the data folder: `printqueue.db` (the queue, users, lists), `files/` (downloaded and uploaded models, thumbnails) and `secret_key`. Snapshot or replicate that dataset like any other.

## Settings

All optional, set as environment variables in the compose file.

| Variable | Default | What it does |
| --- | --- | --- |
| `TZ` | UTC | Time zone for logs. |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | unset | Create the first admin automatically instead of using the setup page. Only used while there are no users. |
| `THINGIVERSE_TOKEN` | unset | Thingiverse only answers its API with a token. Create a free app at thingiverse.com/developers and paste its app token here. |
| `SESSION_COOKIE_SECURE` | false | Set to `true` when you reach PrintQueue over HTTPS (for example behind Nginx Proxy Manager or Traefik). |
| `TRUST_PROXY` | false | Set to `true` behind a reverse proxy so client IPs and https links are correct. |
| `SECRET_KEY` | generated | Signs sign-in cookies. Generated once and stored in `/data/secret_key` if unset. |
| `DEFAULT_INFILL` | 15 | Infill % used for estimates when the page doesn't say. |
| `DEFAULT_MATERIAL` | PLA | Material assumed when nothing is detected. |
| `SHELL_MM` | 1.2 | Wall thickness used by the weight estimate. |
| `MAX_DOWNLOAD_MB` | 100 | Largest model file to download. |
| `MAX_MODEL_FILES` | 12 | Most model files to download per item. |
| `MAX_UPLOAD_MB` | 300 | Largest upload. |
| `ANALYSIS_WORKERS` | 2 | How many links are analysed at once. |
| `ALLOW_PRIVATE_URLS` | false | Allow links to addresses on your own network (for example a NAS file share over http). Off by default so the server can't be pointed at internal services. |
| `LOG_LEVEL` | INFO | Logging detail. |

## How the lists are worked out

For each item, the filament list uses the best information available, in this order:

1. **Sliced 3MF files** from Bambu Studio or OrcaSlicer, which contain exact grams per filament.
2. **The model page**: filament type, colour and weight written in the description or listed in the page data.
3. **A measurement of the model files.** PrintQueue computes each part's volume and surface area and estimates weight as a solid shell of `SHELL_MM` plus the rest at the item's infill, using the density of the material. Treat it as a ballpark; supports, brims and purge waste aren't included.

Parts come from the description: a "Bill of materials", "Hardware" or "What you need" section if there is one, otherwise recognisable parts anywhere in the text (M3×8 screws, heat-set inserts, 608ZZ bearings, 6×3 mm magnets, LM8UU, ESP32, servos, WS2812 LEDs and many more), with quantities when they're given.

Everything is editable. On an item you can change materials, colours and grams, add or remove parts, tick parts you already have (they drop off the shopping list), set the number of copies (quantities multiply) and change infill (estimates update). Once you edit the filament list, reading the page again leaves it alone until you choose **Reset to detected**. Automatically found parts you delete stay deleted.

## Limitations

- Model sites change their pages and APIs, and some block automated visitors. Printables and direct file links work best. MakerWorld and Cults3D are often behind bot protection, so PrintQueue may only get the title or nothing; upload the files (or a sliced 3MF) on the item page and add parts by hand.
- Printables downloads use their public API and may stop working if they change it. The page details still come through when the download doesn't.
- Thingiverse needs `THINGIVERSE_TOKEN`.
- Paid or login-only models can't be downloaded automatically.
- Only STL and 3MF are measured (ZIPs are unpacked). STEP, OBJ and others are ignored.

## Running without TrueNAS

```sh
docker build -t printqueue .
docker run -d -p 8080:8080 -v "$PWD/data:/data" printqueue

