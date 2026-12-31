# Riva NIM Setup

> **Agent:** Announce each step before presenting it: **Step N/7 — Step Title** (e.g., "**Step 1/7 — Install NVIDIA Drivers**").
>
> **Source of truth.** This skill describes the install workflow and command shapes, which are stable. For per-release minimums — driver version, supported OS list, WSL2 supported models, glibc minimum — **fetch or open the canonical doc page and answer from that.** See [Looking up current information](#looking-up-current-information) below.

## Purpose

Prepare a Linux x86_64 system to run NVIDIA Riva Speech NIM containers. Covers NVIDIA driver installation, Docker setup, NVIDIA Container Toolkit, NGC authentication, and the Riva Python client. Follow the 7 steps in order — this setup only needs to be done once per machine.

## Looking up current information

| Question type | Fetch this page |
|---|---|
| **Minimum driver version, supported GPUs, glibc minimum, supported OSes, WSL2 driver / OS minimums and supported model subset** | https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html |
| **Per-model VRAM requirements** | https://docs.nvidia.com/nim/speech/latest/reference/support-matrix/asr.html (TTS / NMT analogs) |
| **Container Toolkit install (latest steps)** | https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html |
| **Docker engine install (per distro)** | https://docs.docker.com/engine/install/ |
| **CUDA install guide for Linux (driver-only on host)** | https://docs.nvidia.com/cuda/cuda-installation-guide-linux |
| **Generate NGC API key** | https://org.ngc.nvidia.com/setup/api-keys |

**Do not infer driver-version or OS minimums from this skill's text.** The prerequisites page is the contract.

## Hardware Requirements

Key invariants (stable):

- CPU: x86_64 only
- NVIDIA AI Enterprise license required for self-hosting
- Install **driver only** — CUDA toolkit is bundled inside the NIM container

For minimum driver / OS / glibc / GPU compute capability — **fetch the prerequisites page**. These rotate per release.

## Instructions

Follow the 7 steps below in order. Steps 1–3 require root/sudo. Steps 4–7 run as a normal user. Complete all steps before attempting to pull or run any Riva NIM container.

### Cache directory ownership

When a Riva NIM command exports model artifacts to a mounted host directory, create the directory and run `sudo chown 1000:1000 <directory>` because the NIM container runs as nvs:1000 inside and needs write access to the mount. Avoid world-writable modes; they let any local user replace exported model artifacts. Avoid `-u $(id -u):$(id -g)` on the `docker run`; `/opt/nim/workspace` inside the container is not writable to arbitrary UIDs.

## Step 1 — Install NVIDIA Drivers

Install drivers via package manager. Skip the CUDA toolkit — it is bundled inside the NIM container.

```bash
# Verify installed driver version
nvidia-smi
```

Check the minimum required driver version on the prerequisites page (cited above) before installing. See the [CUDA installation guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux) for package manager install steps.

## Step 2 — Install Docker

Install Docker Engine for your distro: https://docs.docker.com/engine/install/

Docker group membership grants root-level privileges on the host. On a trusted development machine, an administrator can optionally allow your user to run Docker without `sudo`:

```bash
sudo usermod -aG docker "$USER"
# Log out and back in for this to take effect
```

## Step 3 — Install NVIDIA Container Toolkit

The Container Toolkit lets Docker containers access the host GPU.

These administrator commands install system packages, configure the Docker runtime, and restart Docker. The restart can interrupt running containers; coordinate it on shared hosts.

```bash
# Install (see full guide: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Verify GPU access inside a container:

```bash
docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
```

The output must show your driver version and GPU(s). If it does, the environment is ready.

## Step 4 — NGC API Key

1. Open https://org.ngc.nvidia.com/setup/api-keys
2. Create a key with at least **NGC Catalog** under **Services Included**
3. Read it privately in your Bash terminal for this session (disable shell tracing first):

```bash
set +x
read -r -s -p 'NGC API key: ' NGC_API_KEY
printf '\n'
export NGC_API_KEY
```

For cloud inference, use the same private prompt with `NVIDIA_API_KEY` as the variable name. Never paste keys into chat or write them into shell startup files. For persistent credentials, use a credential manager or secrets manager; environment variables remain accessible to processes with sufficient permissions.

## Step 5 — Docker Login to nvcr.io

```bash
echo "$NGC_API_KEY" | docker login nvcr.io --username '$oauthtoken' --password-stdin
```

- Username is the **literal string** `$oauthtoken` (not your NGC username)
- Password is the value of `NGC_API_KEY`

Use a Docker credential helper for persistent registry login storage; without one, Docker may save credentials in its configuration in an encoded, recoverable form.

After this, `docker pull nvcr.io/nim/nvidia/<image>:<tag>` will succeed.

## Step 6 — Install Riva Python Client

Required to run the sample inference scripts from `python-clients/`.

```bash
pip install nvidia-riva-client
```

Verify:

```bash
python3 -c "import riva.client; print('Riva client OK')"
```

## Step 7 — Clone Client Repos (Optional)

Sample scripts live in the public repos. Clone whichever you need:

```bash
# Python clients and sample scripts
git clone https://github.com/nvidia-riva/python-clients

# C++ clients (requires Bazel)
git clone https://github.com/nvidia-riva/cpp-clients

# WebSocket bridge (AudioCodes / telephony)
git clone https://github.com/nvidia-riva/websocket-bridge
```

## Security and Reproducible Deployments

- **Local networking:** The deployment examples publish HTTP and gRPC only on the host's IPv4 loopback address (`127.0.0.1`). Clients on the host use `localhost:9000` or `localhost:50051`; if `localhost` resolves only to IPv6 on your system, use `127.0.0.1`. Containers on shared Docker networks may still reach the service directly. For remote clients, use an SSH tunnel or an authenticated TLS proxy with firewall rules that allow only intended clients. Any change to the host bind address needs an explicit access policy; published ports can bypass some host firewall configurations.
- **Credentials:** Check only whether required keys are set; never dump the environment, print keys, or enable `set -x`, curl tracing, or verbose request logging around authentication. Function-lookup examples pass the authorization header through curl's stdin (`--header @-`) so the expanded key stays out of curl's argument list. The shell's `printf` must be a builtin; Bash provides one. These requests send credentials only to NVIDIA's HTTPS API. The response-file examples parse JSON with fixed Python code; they do not execute downloaded code.
- **Client authentication:** The Python quick paths in the ASR, TTS, and NMT references read `NVIDIA_API_KEY` in process. Prefer these over CLI samples with `--metadata authorization "Bearer $NVIDIA_API_KEY"`, which expose the expanded key in process arguments. A leading space in a command or a protected key file does not prevent that exposure if the key is later expanded into an argument. Docker `-e NGC_API_KEY` keeps the value out of the Docker CLI arguments, but the container environment remains visible to Docker administrators through inspection. Use a secrets manager and a delivery method supported by the deployed service in production.
- **Privileges and file ownership:** Driver/package installation and Docker runtime configuration require administrative access. Limit `sudo chown 1000:1000` to a dedicated model cache or export directory so the container user can write there; inspect the path first, avoid shared or system directories, and do not make it world-writable. No recursive ownership change is needed.
- **Dependencies and downloaded code:** Unversioned `pip install`, `git clone`, `ubuntu`, and NIM `:latest` examples are development command shapes, not reproducible production specifications. Before production use, verify compatibility against the current NVIDIA docs, lock Python dependencies (including transitive dependencies and hashes), check out reviewed Git commits, and replace image tags with verified immutable digests. Use a virtual environment for Python clients. Review cloned scripts before running them; do not pipe downloaded source into a shell or interpreter. No package version, commit, or digest in this skill should be invented to satisfy a pinning check.

## Examples

**Verify GPU access inside a container (after Step 3):**

```bash
docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
```

**Verify Riva Python client (after Step 6):**

```bash
python3 -c "import riva.client; print('Riva client OK')"
```

**Log in to nvcr.io (Step 5):**

```bash
echo "$NGC_API_KEY" | docker login nvcr.io --username '$oauthtoken' --password-stdin
```

## Troubleshooting

- **Username must be `$oauthtoken` literally** — not your NGC username or email.
- **Driver-only install** — do NOT install the CUDA toolkit separately; the NIM container brings its own.
- **Group change requires logout** — `usermod -aG docker` only takes effect after re-login.
- **`glibc` check** — run `ld -v` and compare against the minimum on the prerequisites page (older Ubuntu releases may not meet the requirement).
- **WSL2 on Windows** — use Podman instead of Docker; the supported driver / Ubuntu version / model subset rotate per release. Fetch the prerequisites page for current minimums.

## Limitations

- x86_64 architecture only — WSL2 on Windows requires Podman instead of Docker and supports only a subset of NIMs (verify on prerequisites page)
- NVIDIA AI Enterprise license required for self-hosting Riva NIMs
- Do not install the CUDA toolkit separately — it is bundled inside the NIM container
- Group membership changes (`docker` group) require logout/login to take effect
