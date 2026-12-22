# Stork self-hosting beta

This repository hosts the official Stork self-hosting beta downloads. Start with the [v0.1.0-beta.3 prerelease](https://github.com/stork-agent/stork/releases/tag/v0.1.0-beta.3). This beta is for evaluation, not a production assurance claim.

Run your own agent and choose where your messages travel. You can use the free Web App at https://app.storkagent.com or host your own. No Hatch subscription is required.

## What to download

Choose assets from **the same [GitHub release](https://github.com/stork-agent/stork/releases/tag/v0.1.0-beta.3)**. Use the named assets, not GitHub’s automatic repository source archives.

| If you want to… | Download |
| --- | --- |
| Connect Pi or OpenClaw to an existing compatible Relay and App | `stork-gateway-linux-x86_64.tar.gz` |
| Also operate your own Relay | Add `stork-relay.tar.gz` |
| Host everything yourself | Add `stork-web.tar.gz` |
| Serve just the Web App or run just a Relay | Download only the corresponding archive |

Every component includes its source, installation guide, licence notices and HTTPS examples. Stork cryptography modules are prebuilt. There is no combined download. The optional `install.sh` downloads only your selection. `SHA256SUMS` covers the three archives and the installer.

## Guided setup on a new server

Use a fresh Debian 13 systemd server with Bash, Python 3.11+, curl, coreutils and **Bun 1.5.0** at `/usr/local/bin/bun`. Gateway needs x86-64 glibc Linux. Do not substitute toolchain versions from the build guide for the service runtime. Provide HTTPS and DNS for each service you host and sync host clocks. The installer does not install OS packages, configure DNS, replace nginx settings or obtain certificates.

- **Gateway:** provide an HTTPS address for Gateway and the exact App and Relay origins. The App must be allowed by the Relay. The default hosted Relay is for testing. Use either Pi 1.10.0 at `/usr/local/bin/pi` with Node 22.19+ or an OpenClaw 2026.8.1+ service on loopback. You supply the model and provider. Pi starts in restricted chat mode; workspace access is a separate operator opt-in.
- **Relay:** provide a dedicated PostgreSQL 14+ database and login. Do not expose PostgreSQL to the browser or Gateway.
- **Web:** the served directory is `/srv/stork-web/site`. Only the App and Relay origins go into the site. No Gateway address is embedded.

Download and inspect the installer before running it. Obtain the matching `SHA256SUMS` through a trusted channel, such as the official release instructions, and save that trusted copy as `SHA256SUMS.trusted`. Checksums alone do not authenticate the publisher. If verification fails or you cannot establish trust in the manifest, do not run the installer.

```sh
base=https://github.com/stork-agent/stork/releases/download/v0.1.0-beta.3
curl -fLSs "$base/install.sh" -o install.sh || exit 1
awk '$2 == "install.sh" && NF == 2 { print $1 "  " $2 }' SHA256SUMS.trusted | sha256sum --strict -c - || exit 1
less install.sh
```

To preview, run `bash install.sh --prepare ./stork-preview` with Bun 1.5.0 on PATH. This needs a new directory. No accounts or system services are created. The preview generates **private configuration**; keep it private. Do not deploy or start the preview in place.

For installation, use a root-owned copy in a trusted directory after reviewing it. Select Gateway only, Gateway and Relay, all three, or type the desired components, separated by spaces. Enter HTTPS DNS origins without paths or ports. You can use the same origin for all three. Check the selection before typing `INSTALL`.

```sh
sudo bash install.sh
```

The installer checks archive hashes against pins embedded in this release's script, verifies each internal manifest, and refuses an existing installation. It creates selected service accounts, installs under `/opt/stork`, writes units and keeps the services stopped until you finish setup. For an offline install, put the chosen archives in a trusted directory and run `sudo bash install.sh --from /path/to/downloads`. No download server is needed in this mode.

### Before the first start

1. Use `/opt/stork/packages/<component>/ops/` for the supplied nginx templates. Enable **only the routes you host**, replacing example names and certificate paths. Use a single `server` block per origin and never proxy the Gateway management root. Test nginx and reload it. Guided paths differ from the manual guide: do not copy program files again or run initialization by hand.
2. If installing Relay, create its dedicated database and set `DATABASE_URL` in `/opt/stork/config/relay.env`. Keep the generated `CONTROL_INSTANCE_KEY` with your private backups. The supplied configuration assumes a trusted nginx reverse proxy with loopback backends.
3. For Pi, configure the model as `stork-pi` in `/var/lib/stork-pi/.pi/agent` and verify a reply as that user. For OpenClaw, check `/readyz` on `127.0.0.1:18789` and set `OPENCLAW_GATEWAY_TOKEN` in `/opt/stork/config/gateway.env`. Do not share personal agent homes or enter credentials into the installer. Preserve service ownership and `0600` on the environment files.
4. Run `sudo bash /opt/stork/start.sh`. It checks a selected Web site before starting services, migrates a selected Relay, checks readiness, initializes a selected Gateway and enables the selected units. If the Web check fails before any initialization on a fresh host, correct the HTTPS site root and rerun the script. If Gateway initialization completed but its service failed, **do not run init again or delete its state**. Check `sudo systemctl status stork-gateway` and private logs, correct the service configuration, confirm the Relay and agent are ready, then run `sudo systemctl enable --now stork-gateway` and verify a real reply. If initialization itself was interrupted and `/var/lib/stork-gateway/config.json` exists, stop and inspect the state before proceeding. Use systemd for later restarts. For a private CA, establish trust in curl and the browser and set `NODE_EXTRA_CA_CERTS` before Bun starts, including in the Gateway systemd environment.
5. For Gateway, open `http://127.0.0.1:3001/` privately on that host or use an authenticated SSH tunnel. In Stork, choose the same Relay, save your 12 words privately, review the Gateway, confirm and send a message. Never give the words to the installer or operator. Test recovery in a separate browser before relying on the installation.

Back up `/opt/stork/config`, the systemd units and overrides, service homes, any worker workspace, runtime state and Relay database together after draining and stopping writers. Keep the matching release and the same origins. Never rewind active installations after new messages, device changes or agent work.

## Manual installation

Download only your selected archives and `SHA256SUMS`. From an empty staging directory, verify each archive before extracting. For example:

```sh
file=stork-gateway-linux-x86_64.tar.gz
awk -v file="$file" '$2 == file && NF == 2 { print $1 "  " file }' SHA256SUMS | sha256sum --strict -c - || exit 1
tar --no-same-owner -xzf "$file"
cd stork-gateway-linux-x86_64
sha256sum --strict -c SHA256SUMS || exit 1
```

Read `INSTALL.md` in that component. Use the manual path for existing installations, custom ports and advanced service layouts. The installer is not an updater.

## Licensing

Web-specific code, Gateway and Relay use source-available terms permitting personal and commercial self-hosting but restricting directly competing managed services. Shared Android code, Stork protocol and Stork-owned cryptography use Apache 2.0. Third-party terms are unchanged. See `licenses/README.md` in each component for details.
