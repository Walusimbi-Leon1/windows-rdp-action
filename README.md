# Windows RDP via GitHub Actions + Cloudflare Tunnel

Starts a Windows remote desktop session on a GitHub-hosted runner and exposes
it to the internet **without inbound firewalls** using a Cloudflare Tunnel.

## How it works
1. Triggers on demand (`workflow_dispatch`) or on a schedule.
2. Boots a `windows-latest` runner.
3. Enables Windows RDP, sets a random password, and opens 3389 on localhost.
4. Installs `cloudflared` and launches a tunnel that reverse-proxies RDP
   (HTTP/2) over the public internet to the runner.
5. Prints the **connection URL + credentials** to the GitHub Actions run log,
   and uploads them as a JSON artifact for programmatic use.
6. Runs for **up to 2 hours**, then gracefully tears down the tunnel and shuts
   down. No lingering resources.

## Why Cloudflare Tunnel?
GitHub-hosted runners sit behind NAT + firewall; **inbound port 3389 is
blocked** and there is no stable public IP for direct RDP. Cloudflare Tunnel
solves this: the runner *dial out* to the Cloudflare edge (egress is allowed)
and you connect back through that edge. Works behind any firewall/CGNAT.

## Usage
1. On the Actions tab, run the **RDP Windows** workflow manually.
2. Wait ~30s for the tunnel to come up (the job is idle but alive).
3. In the run log, find the line starting `RDP_READY:` — copy the URL and
   credentials.
4. Open **Remote Desktop Connection** (Windows) / **`xfreerdp`** (Linux) /
   **Microsoft Remote Desktop** (macOS) and connect.
   - **Windows client**: just paste the Cloudflare tunnel URL.
   - **xfreerdp**: `xfreerdp /v:<tunnel-url> /u:<user> /p:<password> /cert:ignore`

> The Windows password is **masked in logs** and printed only to this run
> (visible to you). It is also in the `rdp-credentials.json` artifact.

## Files
- `.github/workflows/rdp.yml` — the workflow.
- `setup/` — helper scripts (optional, used to install cloudflared).
