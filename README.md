# Pop!_OS COSMIC Desktop on Akash 4090

Stream a full Pop!_OS GNOME desktop over WebRTC from an Akash RTX 4090 instance. No VNC client needed -- just a browser.

## Architecture

```
Browser (any)  ~~~~WebRTC (SRTP)~~~~>  Akash Provider
                                          |
                                    Selkies WebRTC 
                                    (GStreamer + NVENC)
                                          |
                                    Xorg (virtual display)
                                          |
                                    Pop!_OS GNOME Desktop
                                          |
                                    NVIDIA RTX 4090
```

- **Desktop**: Pop!_OS classic COSMIC (GNOME 42 + Pop Shell tiling)
- **Streaming**: Selkies GLX Desktop via GStreamer WebRTC with NVENC h264
- **Infrastructure**: Akash Network, single container, 1x RTX 4090

---

## Files in this repo

| File | Purpose |
|------|---------|
| `Dockerfile.popos-selkies` | Container image: Pop desktop + Selkies |
| `deploy.yaml` | Akash SDL: GPU, storage, ports, pricing |
| `.github/workflows/build-and-push.yml` | CI: Build image on native x64 and push to GHCR |

---

## Full Lifecycle

### Phase 0: Prerequisites

1. **Keplr wallet** with an Osmo/Atom address (import or create)
2. **AKT tokens** -- IBC-transfer from an exchange to your Keplr address on Akash
3. **Akash CLI** (`akash`) or [Cloudmos](https://cloudmos.io) deployer

### Phase 1: Build and push the Docker image

This image MUST be built on a native **x86_64 Linux** machine.
The Selkies base image and pop-desktop only provide linux/amd64 binaries.
QEMU emulation on Apple Silicon will run out of memory.

**Recommended: GitHub Actions (native x64 runners)**

1. Push this repo to GitHub
2. Go to your repo > Actions > "Build and Push Pop!_OS Selkies Image"
3. Click "Run workflow" -- it builds on ubuntu-latest and pushes to GHCR
4. After the run, your image is at `ghcr.io/<your-org>/<repo>/popos-selkies:latest`

Manual trigger only needs to happen once (or on Dockerfile changes).

**Alternative: Build on an x86 Linux machine**

```bash
docker build -f Dockerfile.popos-selkies -t yourhandle/popos-selkies:latest .
docker push yourhandle/popos-selkies:latest
```

After building, update `image:` in `deploy.yaml` to match your registry path.

### Phase 2: Set up Akash CLI

```bash
# Create/restore wallet
akash keys add mywallet --recover

# Export wallet for deploys
export AKASH_KEY_NAME=mywallet
export AKASH_ACCOUNT_ADDRESS=$(akash keys show mywallet -a)

# Pick a provider with 4090s
akash query market bid list --owner $AKASH_ACCOUNT_ADDRESS --state open
```

### Phase 3: Deploy

```bash
# Step 1 - Create the deployment
akash tx deployment create deploy.yaml --from mywallet --node https://akash-rpc.polkachu.com:443 --chain-id akashnet-2 --fees 5000uakt --gas auto

# This returns a dseq (deployment sequence number). Save it.
export DSEQ=1234567

# Step 2 - Wait for bids
akash query market bid list --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ

# Step 3 - Accept a lease
akash tx market lease create --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ --gseq 1 --oseq 1 --from mywallet --fees 5000uakt

# Step 4 - Send manifest to the provider
akash provider send-manifest deploy.yaml --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ --gseq 1 --oseq 1 --node https://akash-rpc.polkachu.com:443 --from mywallet

# Step 5 - Check status and get the URI
akash provider lease-status --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ --gseq 1 --oseq 1 --from mywallet

# The URI will be something like: http://provider-host:30876 or https://subdomain.provider.com
```

### Phase 4: Connect

Open the URI in any browser. The Selkies WebRTC client loads immediately.

- **Login**: username `ubuntu`, password `changeme` (or whatever you set in `PASSWD`)
- **Tip**: Fullscreen with F11. Right-click for Pop Shell window management.

### Phase 5: Persistent storage

The SDL requests 200Gi persistent storage at `/`. Everything in the container filesystem persists across restarts -- projects, configs, dotfiles, installed packages.

Your home directory is at `/home/ubuntu`.

### Phase 6: Management

```bash
# View deployment status
akash query deployment get --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ

# Check provider logs (need the provider URI)
curl http://$PROVIDER_HOST/logs/$AKASH_ACCOUNT_ADDRESS/$DSEQ/1/1

# Close deployment (stops billing)
akash tx deployment close --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ --from mywallet --fees 5000uakt

# Re-open (resume) - not possible, must create new deployment
# but persistent storage will still be there if same provider and DSEQ
```

### Phase 7: Tear down

```bash
akash tx deployment close --owner $AKASH_ACCOUNT_ADDRESS --dseq $DSEQ --fees 5000uakt --from mywallet
```

Storage is freed after the provider's retention period (typically 14 days). Retrieve data before then if you need it.

---

## Environment tuning

### Display resolution

Edit `DISPLAY_SIZEW` / `DISPLAY_SIZEH` in `deploy.yaml` to match your monitor.

### WebRTC performance

| Variable | Default | RTX 4090 Tuning |
|----------|---------|-----------------|
| `SELKIES_ENCODER` | `nvh264enc` | Best for 4090 NVENC |
| `SELKIES_VIDEO_BITRATE` | `20000` | Kbps (20 Mbps -- GigE safe) |
| `SELKIES_FRAMERATE` | `60` | Smooth desktop feel |

---

## Important notes

- **Pop!_OS Rust COSMIC (24.04+)**: Wayland-only, incompatible with the X11-based Selkies container. This setup uses the classic GNOME-based Pop desktop.
- **Cost**: ~$0.50-1.50/hr depending on provider. A full day is $12-36.
- **NVIDIA driver**: The provider host MUST have NVIDIA driver 450.80.02+ and NVIDIA Container Toolkit. Akash GPU providers satisfy this.
- **Multiple users**: Selkies supports multi-user with `SELKIES_BASIC_AUTH_PASSWORD`. Single user mode uses `PASSWD` set via env.
- **Not a VPN**: WebRTC is encrypted (SRTP/DTLS), but treat the desktop as a public service.

---

## What is Pop!_OS COSMIC here?

Pop!_OS has two COSMIC generations:

1. **COSMIC (classic)** -- GNOME 42 heavily customized with Pop Shell tiling, COSMIC themes, Pop launcher. This is what ships with Pop!_OS 22.04 LTS. **X11 compatible.** This is what runs in the container.

2. **COSMIC (Rust)** -- Ground-up rewrite in Rust, Wayland-only. Ships with Pop!_OS 24.04+. Will NOT work in this X11 container.

If and when the Rust COSMIC DE gains Xorg fallback support, the only change needed is replacing the session launcher in the Dockerfile.
