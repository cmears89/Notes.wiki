# PrintQueue

A small self-hosted web app for your 3D printing to-do list. Paste a link to a model (Printables, MakerWorld, Thingiverse, Cults3D, or a direct STL/3MF link) and PrintQueue:

- adds it as a card on a shared board with columns you choose (it starts with Requests, Up next, Printing and Done), which you drag between or move from the card's menu
- reads the model page for filament type, colour and grams, print settings, and the bill of materials (screws, heat-set inserts, nuts, bearings, magnets, rods, electronics and so on)
- downloads the model files when it can and measures them, so you get a weight estimate even when the page doesn't list one
- adds everything up on the dashboard under **What you'll need**: grams (and approximate metres) per material and colour, and a combined parts list with quantities, with a button to copy it as a shopping list

It has sign-in with multiple users (admins can add people), and everything lives in one SQLite database plus a folder of model files.

## Sharing it with someone

Everyone signed in sees the same boards. Make each person an account on the **People** page. When they paste a link it lands in **Requests** (with an optional note and colour), and whoever runs the printer presses **Accept** to move it on. The chips above the board filter by who added a print, by tag, or by search.

- **Columns** are yours to change under **Board settings**: add, rename, recolour and reorder them. Each column has three switches: new links land here, count its prints in "What you'll need", and prints here are done.
- **Tags** (gift, office, needs sanding, whatever you like) are shared across boards and can be set on any print's page.
- **More boards**, for example one for the office, can be added under Board settings. They appear as tabs.
- **Notifications**: each person can set up phone notifications on their **Account** page, for when someone else adds a print, when their request is accepted, and when their print is done. ntfy (free app, no account needed), Discord, Slack, Gotify and generic JSON webhooks (Home Assistant, n8n) are supported.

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
| `TRUST_PROXY` | false | Set to `true` behind a Cloudflare Tunnel or other reverse proxy, so PrintQueue sees each visitor's real IP and whether they used HTTPS. |
| `PUBLIC_URL` | unset | The address people use from outside, e.g. `https://print.example.com`. Used for links in notifications. |
| `SESSION_COOKIE_SECURE` | auto | `auto` marks the sign-in cookie Secure when the request came over HTTPS, so the tunnel address and `http://<lan-ip>` both work. `true` forces it (LAN http sign-in then stops working). |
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

## Publishing with a Cloudflare Tunnel

1. On your existing tunnel, add a public hostname (for example `print.example.com`) pointing at `http://<truenas-lan-ip>:30080`. Use the LAN IP, not `localhost`, because cloudflared runs in its own container.
2. In Cloudflare Zero Trust, add a self-hosted Access application for that hostname with a policy that allows only your household's email addresses (one-time PIN login is fine). Set a long session, like a month. This keeps strangers from ever reaching the app.
3. In the compose file, set `TRUST_PROXY: "true"` and `PUBLIC_URL: "https://print.example.com"`, then save the app so it restarts.
4. Create your accounts before the hostname goes live: the first visitor to a fresh install gets to create the admin.

Cloudflare's free plan rejects uploads over 100 MB. Upload very large model files from home over the LAN address instead.

## How the lists are worked out

"What you'll need" adds up every print in the columns switched on for it (by default Up next and Printing), and follows any filters you've set. For each print, the filament list uses the best information available, in this order:

1. **Sliced 3MF files** from Bambu Studio or OrcaSlicer, which contain exact grams per filament.
2. **The model page**: filament type, colour and weight written in the description or listed in the page data.
3. **A measurement of the model files.** PrintQueue computes each part's volume and surface area and estimates weight as a solid shell of `SHELL_MM` plus the rest at the item's infill, using the density of the material. Treat it as a ballpark; supports, brims and purge waste aren't included.

Parts come from the description: a "Bill of materials", "Hardware" or "What you need" section if there is one, otherwise recognisable parts anywhere in the text (M3×8 screws, heat-set inserts, 608ZZ bearings, 6×3 mm magnets, LM8UU, ESP32, servos, WS2812 LEDs and many more), with quantities when they're given.

A colour asked for when adding a print replaces the detected colour of its main filament.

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
```

Or for development: `pip install -r requirements.txt`, then `DATA_DIR=./data python app.py`.
