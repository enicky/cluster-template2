# ⛵ Cluster Template

Welcome to my template designed for deploying a single Kubernetes cluster. Whether you're setting up a cluster at home on bare-metal or virtual machines (VMs), this project aims to simplify the process and make Kubernetes more accessible. This template is inspired by onedr0p [cluster-template](https://github.com/onedr0p/cluster-template) repository, providing a practical starting point for anyone interested in managing their own Kubernetes environment.

At its core, this project leverages [makejinja](https://github.com/mirkolenz/makejinja), a powerful tool for rendering templates. By reading configuration files—such as [cluster.yaml](./cluster.sample.yaml) and [nodes.yaml](./nodes.sample.yaml)—Makejinja generates the necessary configurations to deploy a Kubernetes cluster with the following features:

- Easy configuration through YAML files.
- Compatibility with home setups, whether on physical hardware or VMs.
- A modular and extensible approach to cluster deployment and management.

With this approach, you'll gain a solid foundation to build and manage your Kubernetes cluster efficiently.

## ✨ Features

A Kubernetes cluster deployed with [Talos Linux](https://github.com/siderolabs/talos) and an opinionated implementation of [Argo](https://github.com/argoproj/argo-cd) using [GitHub](https://github.com/) as the Git provider, [sops](https://github.com/getsops/sops) to manage secrets and [cloudflared](https://github.com/cloudflare/cloudflared) to access applications external to your local network.

- **Required:** Some knowledge of [Containers](https://opencontainers.org/), [YAML](https://noyaml.com/), [Git](https://git-scm.com/), and a **Cloudflare account** with a **domain**.
- **Included components:** [argo](https://github.com/argoproj/argo-cd), [cilium](https://github.com/cilium/cilium), [cert-manager](https://github.com/cert-manager/cert-manager), [spegel](https://github.com/spegel-org/spegel), [reloader](https://github.com/stakater/Reloader), [envoy-gateway](https://github.com/envoyproxy/gateway), [external-dns](https://github.com/kubernetes-sigs/external-dns) and [cloudflared](https://github.com/cloudflare/cloudflared).

**Other features include:**

- Dev env managed w/ [mise](https://mise.jdx.dev/)
- Workflow automation w/ [GitHub Actions](https://github.com/features/actions)
- Dependency automation w/ [Renovate](https://www.mend.io/renovate)

Does this sound cool to you? If so, continue to read on! 👇

## 🚀 Let's Go!

There are **6 stages** outlined below for completing this project, make sure you follow the stages in order.

### Stage 1: Hardware Configuration

For a **stable** and **high availability** production Kubernetes cluster, hardware selection is critical, and **Bare Metal is strongly recommended** over virtualized platforms like Proxmox.

Using **enterprise NVMe or SATA SSDs on Bare Metal** (even used drives) provides the most reliable performance and rock-solid stability. Consumer drives, on the other hand, carry risks such as latency spikes, corruption, and fsync delays, particularly in multi-node setups. **Proxmox with enterprise drives can work** for testing or carefully tuned production clusters, but it introduces additional layers of potential I/O contention, moreso if you use consumer drives instead. **HDDs and shared storage** (Ceph, NFS, iSCSI, SAN) are generally unsuitable for control plane workloads due to instability and quorum failures. Any **replicated storage** (e.g., Rook-Ceph, Longhorn) should always use **dedicated disks separate from control plane and etcd nodes** to ensure reliability. Worker nodes are more flexible, but risky configurations should still be avoided for stateful workloads to maintain cluster stability.

These guidelines provide a strong baseline, but there are always exceptions and nuances. The best way to ensure your hardware configuration works is to **test it thoroughly and benchmark performance** under realistic workloads.

### Stage 2: Machine Preparation

> [!IMPORTANT]
> If you have **3 or more nodes** it is recommended to make 3 of them controller nodes for a highly available control plane. This project configures **all nodes** to be able to run workloads. **Worker nodes** are therefore **optional**.
>
> **Minimum system requirements**
> | Role    | Cores    | Memory        | System Disk               |
> |---------|----------|---------------|---------------------------|
> | Control/Worker | 4 | 16GB | 256GB SSD/NVMe |

1. Head over to the [Talos Linux Image Factory](https://factory.talos.dev) and follow the instructions. Be sure to only choose the **bare-minimum system extensions** as some might require additional configuration and prevent Talos from booting without it. Depending on your CPU start with the Intel/AMD system extensions (`i915`, `intel-ucode` & `mei` **or** `amdgpu` & `amd-ucode`), you can always add system extensions after Talos is installed and working.

2. This will eventually lead you to download a Talos Linux ISO (or for SBCs a RAW) image. Make sure to note the **schematic ID** you will need this later on.

3. Flash the Talos ISO or RAW image to a USB drive and boot from it on your nodes.

4. Verify with `nmap` that your nodes are available on the network. (Replace `192.168.1.0/24` with the network your nodes are on.)

    ```sh
    nmap -Pn -n -p 50000 192.168.1.0/24 -vv | grep 'Discovered'
    ```

### Stage 3: Local Workstation

> [!TIP]
> It is recommended to set the visibility of your repository to `Public` so you can easily request help if you get stuck.

1. Create a new repository by clicking the green `Use this template` button at the top of this page, then clone the new repo you just created and `cd` into it. Alternatively you can use the [GitHub CLI](https://cli.github.com/) ...

    ```sh
    export REPONAME="home-ops"
    gh repo create $REPONAME --template ajaykumar4/cluster-template --public --clone
    cd $REPONAME
    ```

2. **Install** the [Mise CLI](https://mise.jdx.dev/getting-started.html#installing-mise-cli) on your local workstation.

3. **Activate** Mise in your shell by following the [activation guide](https://mise.jdx.dev/getting-started.html#activate-mise).

4. Use `mise` to install the **required** CLI tools:

    ```sh
    mise trust
    mise install
    mise run deps
    ```

   📍 _**Having trouble installing the tools?** Try unsetting the `GITHUB_TOKEN` env var and then run these commands again_

   📍 _**Having trouble compiling Python?** Try running `mise settings python.compile=0` and then run these commands again_

5. Logout of the GitHub Container Registry as this may cause authorization problems in future steps when using the public registry:

    ```sh
    docker logout ghcr.io
    helm registry logout ghcr.io
    ```

### Stage 4: Cloudflare configuration

> [!WARNING]
> If any of the commands fail with `command not found` or `unknown command` it means `mise` is either not installed, activated or it could be configured incorrectly.

1. Create a Cloudflare API token for use with cloudflared and external-dns by reviewing the official [documentation](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) and following the instructions below.

   - Click the blue `Use template` button for the `Edit zone DNS` template.
   - Name your token `kubernetes`
   - Under `Permissions`, click `+ Add More` and add permissions `Zone - DNS - Edit` and `Account - Cloudflare Tunnel - Read`
   - Limit the permissions to a specific account and/or zone resources and then click `Continue to Summary` and then `Create Token`.
   - **Save this token somewhere safe**, you will need it later on.

2. Create the Cloudflare Tunnel:

    ```sh
    cloudflared tunnel login
    cloudflared tunnel create --credentials-file cloudflare-tunnel.json kubernetes
    ```

### Stage 5: Cluster configuration

1. Generate the config files from the sample files:

    ```sh
    task init
    ```

2. Fill out `cluster.yaml` and `nodes.yaml` configuration files using the comments in those file as a guide.

3. Template out the kubernetes and talos configuration files, if any issues come up be sure to read the error and adjust your config files accordingly.

    ```sh
    task configure
    ```

4. Push your changes to git:

   📍 _**Verify** all the `./kubernetes/**/*.sops.*` files are **encrypted** with SOPS_

    ```sh
    git add -A
    git commit -m "chore: initial commit :rocket:"
    git push
    ```

### Jetson Agent Voice (PTT)

The Agent Voice WebSocket server binds port `9001` only when its Striide
configuration is present. Add these values to the local, git-ignored
`bootstrap-apps.yaml` under `jetson_agent` before rendering:

```yaml
jetson_agent:
  striide_voice_url: "wss://<Striide voice endpoint>"
  striide_voice_workflow_uuid: "<workflow UUID>"
  striide_voice_auth_token: "<auth token>"
  ptt_audio_bridge_token: "<high-entropy bridge token>"
```

The Jetson Secret template copies these values into the SOPS-encrypted
`jetson-agent` Secret. Do not commit the plaintext bootstrap configuration.
The host running `testffmpeg.py` must use the same value in
`PTT_AUDIO_BRIDGE_TOKEN`. After the Secret is updated, restart the Jetson agent
so its environment is refreshed.

### Background Task Monitoring

The Jetson task monitor also needs the Striide tenant and workspace IDs. Add
`STRIIDE_TENANT_UUID` and `STRIIDE_WORKSPACE_UUID` to the `rk1-secrets`
variable group used to generate `bootstrap-apps.yaml`, and set the matching
`striide_tenant_uuid` and `striide_workspace_uuid` fields under `jetson_agent`
in the local, git-ignored `bootstrap-apps.yaml`.

`task configure -y` renders both IDs through the encrypted `jetson-agent`
Secret into the pod environment. The monitor stays disabled if either ID or the
Striide Chat URL/API key is missing. It requires an API key; a bearer token by
itself does not enable task monitoring. Use a Jetson runtime key with access to
the configured voice and worker workflows, not a temporary administrator key.

For a test deployment, use the test tenant/workspace IDs and set
`striide_voice_workflow_uuid` to the test voice workflow. Do not put test IDs
or test workflow UUIDs in the production variable group.

### Jetson Offline Recording Summaries

Set `offline_summary_workflow_uuid` under `jetson_agent` in the local,
git-ignored `bootstrap-apps.yaml`. Summary generation also needs the Striide
Chat URL and either `striide_chat_api_key` or `striide_chat_bearer_token`,
unless the URL and API key are already configured in the Jetson's persisted
Milo settings. Use a dedicated Striide summarization workflow.

`task configure -y` renders these settings into the SOPS-encrypted
`jetson-agent` Secret and wires them to the pod. It also exposes
`striide_chat_workflow_uuid` for generic scheduled `execute_llm` tasks and the
`offline_transcription_*` settings for tuning transcription. Transcription
defaults are faster-whisper, small, CPU, int8, and two CPU threads; MP3 archive
priority defaults to nice level 10. Commit the rendered Kubernetes files; Argo
CD will then sync the updated Deployment and Secret.

### Tool Planner

Tool Planner is deployed from its versioned Helm chart in the
`enicky/toolplanner` repository. The cluster template provides the Argo CD
application, its GHCR-pull secret, and a dedicated Longhorn-backed PostgreSQL
StatefulSet. The app is exposed at `https://toolplanner.<cloudflare_domain>`.
Keep the chart's `fullnameOverride` set to `tool-planner` so its web Service
matches the `tool-planner` HTTPRoute backend.

Before rendering the cluster configuration, add this block to the local,
git-ignored `bootstrap-apps.yaml` (or provide the matching variables through
the cluster's bootstrap pipeline: `TOOL_PLANNER_CHART_VERSION`,
`TOOL_PLANNER_API_DIGEST`, `TOOL_PLANNER_WEB_DIGEST`,
`TOOL_PLANNER_POSTGRES_PASSWORD`, `TOOL_PLANNER_GHCR_USERNAME`, and
`TOOL_PLANNER_GHCR_READ_TOKEN`. Keep the database password and GHCR token
marked as secret variables.

```yaml
tool_planner:
  chart_version: "v0.1.0"
  api_digest: "sha256:<API digest from the image-build run>"
  web_digest: "sha256:<web digest from the image-build run>"
  postgres:
    password: "<URL-safe password; generate with openssl rand -hex 32>"
  ghcr:
    username: "<GitHub username>"
    read_token: "<GHCR read:packages token>"
```

Set `chart_version` to the published `vMAJOR.MINOR.PATCH` tag and use the exact
API and web digests from its Actions run summary. The password must be
URL-safe because it is used in the API database URL. `task configure` renders
the templates and encrypts the database and GHCR secrets with SOPS; verify the
generated Argo applications and secret files are encrypted before committing.
The database uses a 20Gi Longhorn volume. Database backup and restore are not
configured by this app and must be established before production use.

### Authentik staff identity provider

Authentik is the self-hosted OIDC provider for Nør staff (D-09). It runs in
the `home` namespace with a dedicated Longhorn-backed PostgreSQL database. Its
`auth.<cloudflare_domain>` HTTPRoute is served through `envoy-external` and the
Cloudflare Tunnel so the OIDC browser flow can reach it. Authentik itself still
requires authentication; Cloudflare Access policy coverage and OIDC endpoint
compatibility must be reviewed separately.

The chart is pinned to `2026.11.1` and follows the
[official Kubernetes install guidance](https://docs.goauthentik.io/install-config/install/kubernetes/);
its bundled PostgreSQL chart is disabled. The chart's outpost service account
and RBAC are disabled, and server/worker pods do not mount Kubernetes API
tokens.

Before rendering, add the following block under the existing top-level
`bootstrap_apps:` mapping in the local, git-ignored `bootstrap-apps.yaml`, or
provide the corresponding protected variables
`AUTHENTIK_SECRET_KEY` and `AUTHENTIK_POSTGRES_PASSWORD` to the bootstrap
pipeline. Generate independent values locally, for example with
`openssl rand -hex 32`, and mark both as secret variables:

```yaml
authentik:
  chart_version: "2026.11.1"
  secret_key: "<random Authentik signing/encryption key>"
  postgres:
    password: "<independent URL-safe PostgreSQL password>"
```

`task configure -y` renders the shared Authentik/PostgreSQL Secret through
SOPS. Verify the generated Secret is encrypted before
committing rendered manifests. Finish Authentik's initial owner setup and
enable MFA. This template does not register the Nør OIDC client. Do not use
it for production staff accounts until B-17 backs up and restores this database.

### Nør mock staging

The Nør staging UI is available at
`https://nor-staging.<cloudflare_domain>` through `envoy-external` and the
Cloudflare Tunnel. It is a staging site, not the public storefront; the public
shop reads the PostgreSQL catalogue, while products remain unavailable until
published with active EUR variants. The user verified the Authentik OIDC sign-in
and return to `/workshop` on 2026-12-30. Cloudflare Access coverage has not been
independently verified; do not connect real customer data or enable sales.

The app deployment source is under
`templates/config/kubernetes/apps/home/nor-staging/`, with its Argo CD
application at `templates/config/kubernetes/argo/apps/home/nor-staging.yaml.j2`.
The Deployment template supplies the OIDC issuer/client ID, SOPS-managed
`AUTH_SECRET` and the server-only API assertion secret. Release `v0.4.0`
(source commit `43fda6e`) publishes the web image at
`sha256:cdeb4d5439c2a75764f0f669006d35ce35d857fc3a313a96f779939bb6a026cb`
and the API image at
`sha256:8924654a26c1aad0d716a36f2441bde33374609ad8455dbd9979f5e56ed1295f`.
The public client uses PKCE and does not require an Authentik client secret.

Before rendering, add the following block to the local, git-ignored
`bootstrap-apps.yaml`, or supply the corresponding variables to the protected
cluster bootstrap pipeline: `NOR_STAGING_WEB_DIGEST`, `NOR_STAGING_AUTH_SECRET`,
`NOR_API_AUTH_SECRET`, `NOR_API_INTERNAL_URL`, `NOR_STAGING_GHCR_USERNAME`,
and `NOR_STAGING_GHCR_READ_TOKEN`. Generate
`AUTH_SECRET` independently with `openssl rand -hex 32`; it encrypts the
Auth.js session cookie. Keep `NOR_API_AUTH_SECRET` at least 32 bytes and shared
only between the web and API servers. Set `NOR_API_INTERNAL_URL` to the
cluster-internal API base URL; the web Deployment also uses it for
`NOR_CATALOG_API_BASE_URL`, so server-side public catalogue reads go to the
internal API. Set the username to `enicky`, use the published ARM64 web digest,
and use a separate GitHub classic PAT with **read-only `read:packages`** access
for the private package. Mark the token as secret; never reuse the GHCR
publishing token or commit the plaintext bootstrap file.

```yaml
nor_staging:
  web_digest: "sha256:<published nor-platform-web image digest>"
  auth_secret: "<independent Auth.js session secret>"
  ghcr:
    username: "enicky"
    read_token: "<read-only GHCR package token>"
```

`task configure -y` renders the image-pull, Auth.js session, and API assertion
Secrets through SOPS. Verify all Secrets are encrypted and inspect the hostname,
external Gateway parent, image digest and ARM64 selector before committing
generated output.

### Nør API and migrations

The API is an internal-only ClusterIP Service at
`nor-api.home.svc.cluster.local:3001`; it has no public HTTPRoute. The
`nor-api-postgres` Argo app provisions a dedicated PostgreSQL 17 StatefulSet
with a Longhorn volume. The API Argo app then runs a one-shot Sync-hook Job
from the API image, waits for PostgreSQL to accept connections, and applies
checksummed migrations before the API Deployment. The readiness wait handles
initial synchronization timing between the separate Argo applications.
The API runs as the restricted `nor_api` role; migrations use `nor_migration`.

The v0.5.0 ARM64 images were published from source commit
`d21dbbc21bab8b99e14a4e5faa784877330c8cb8` by release pipeline run `1533`.
The web digest is
`sha256:c8a718ad559e65356e8981604757e379f653debad6c3540df10486a651e06d94`;
the API digest is
`sha256:5742c07b02b074d765e5eb21414130cf2392074bcd07f8438e0c5d84bcc5dc25`.
The local, git-ignored `bootstrap-apps.yaml` pins these digests and supplies
the existing `nor_api.postgres` passwords. Use independent strong passwords;
the migration and runtime passwords should be lowercase hex so the generated
PostgreSQL URLs need no escaping. The `nor_staging.api_internal_url` value
points to the internal Service URL above. After changing local bootstrap values, run
`task configure -y`, verify all generated SOPS Secrets are encrypted, review
the generated Kubernetes output, and commit the template and generated files.
Argo sync order is PostgreSQL, API/migration Job, then Nør staging. Do not run
migrations from the hosted Azure agent or expose PostgreSQL outside the cluster.

Product images use the private `nor-product-media` container in the same
storage account as the Restic repository. The local bootstrap config has
`nor_api.media.account_name`, `container`, `storage_sas_token` and
`backup_sas_token` fields. Keep the API SAS scoped to read/create/write/delete
(`rcwd`) and the exporter SAS scoped to read/list (`rl`); neither SAS is
available to browsers. If a CI pipeline generates the bootstrap config, supply
the protected `NOR_MEDIA_STORAGE_ACCOUNT_NAME`, `NOR_MEDIA_STORAGE_CONTAINER`,
`NOR_MEDIA_STORAGE_SAS_TOKEN` and `NOR_MEDIA_BACKUP_SAS_TOKEN` variables.
The exporter script ships in the v0.5.0 API image. The API Deployment,
migration Job and backup exporter all use its pinned digest.
The current media SAS credentials expire at 2028-01-01 09:11 UTC; rotate both
before expiry.

Release v0.6.0 was published by Azure DevOps release run 1536 from source
commit `5a99cd08a1dd671b90b0ad3aa5af7c41e2dcfe8c`. The API image digest is
`sha256:395343e486f2028c24ae566e9813465c3c175a164eaf0e9ffc7181460afa8a2e`.
The private `nor-api-worker` Deployment runs `node dist/worker.js` from that
same pinned API image; it has no Service or HTTPRoute and uses only the
PostgreSQL runtime credentials. Argo sync wave 1 starts it after the API
migration hook (wave -2) and API Deployment (wave 0). It processes
catalogue-originated staff notifications only; Striide, email and customer
request processing remain disabled pending their separate gates.

### Nør API PostgreSQL backups

The `nor-api` Argo app installs a daily 02:30 UTC CronJob. It dumps the `nor`
database through a dedicated read-only `nor_backup` role, then uses Restic
0.20.0 to write an encrypted repository to the private Azure Blob `restic`
container under `nor-api/`. The updated CronJob template also exports
`nor-product-media` into each daily snapshot; retention remains 7 daily,
4 weekly and 12 monthly snapshots. The Home Assistant notification identifies
the failing database dump, media export, repository initialization or Restic
backup step through the existing local-only webhook.

The Argo-managed repository-init Job remains completed after its first
success. It initializes only when Restic reports the repository is absent;
credential or network errors fail visibly instead of creating a new repository.
If the repository is later lost, the CronJob fails and alerts rather than
silently starting a new recovery history.

Before running `task configure -y`, fill the local, git-ignored
`nor_api.backup.database_password`, `restic_password` and `azure_sas_token`
values. Use an independent hex-encoded database password, a high-entropy
Restic password, and a container-scoped SAS with read/add/create/write/delete/
list permissions (`racwdl`); never put a storage-account key in the workload
secret. Keep a separate copy of the Restic password in a password manager.
The webhook URL is already local-only and is rendered into the encrypted SOPS
Secret. Do not commit the plaintext bootstrap file.

The job alerts on failed executions, not on a cluster outage or a schedule
that never ran. Before connecting real customer data, verify a full restore
from this repository, then repeat restore drills quarterly.

The media exporter stages up to 10 GiB in the Job's temporary volume. The media
and Restic containers are separate, but both are in the same Standard LRS account:
this protects against accidental media deletion, not loss or compromise of the
account. Blob versioning and soft delete are disabled. Before accepting real
customer photos, verify a successful scheduled export and restore the media
into an isolated container; do not overwrite live blobs during the drill.

The local bootstrap file has `nor_api.backup` fields for a read-only
database-role password, Restic repository password, container SAS and webhook
URL. Two independent 256-bit passwords were generated locally; the
container-scoped HTTPS SAS has read/add/create/write/delete/list permissions
(`racwdl`) and expires 2027-12-31. No storage-account key is in the workload
secret. `task configure -y` has rendered and validated the resources, and the
generated backup Secret is SOPS-encrypted. Before deployment, save a separate
copy of the Restic password in your password manager. Never commit the
plaintext bootstrap file.

#### Full Tool Planner release workflow

The application and cluster configuration are separate repositories. Merge
application changes first; then use the local release helper to publish images
and prepare a cluster deployment PR.

1. **Develop and merge the application.** Start from an up-to-date Tool Planner
   `main` and create a feature branch:

   ```sh
   cd /Users/nicholase/projects/ToolPlanner
   git switch main
   git pull --ff-only origin main
   git switch -c feature/my-change
   ```

   Implement the change and run the relevant checks. For example:

   ```sh
   cd web
   npm test
   npm run build
   cd ../backend
   uv sync --frozen --extra dev
   uv run --frozen ruff check src tests migrations
   uv run --frozen pytest -q
   ```

   Review and commit only the intended changes, then push the branch and open a
   PR. Wait for required checks and merge the PR before releasing:

   ```sh
   git status --short
   git add path/to/changed-file
   git commit -m "feat: improve inventory search"
   git push -u origin feature/my-change
   gh pr create --base main --head feature/my-change
   ```

2. **Make cluster-template changes separately, if needed.** Start another
   feature branch from the cluster-template `main`. Edit source files under
   `templates/`, not generated files under `kubernetes/`. Then run
   `task configure -y` to regenerate the Kubernetes files, review the output,
   commit the source template and the required generated output, and merge that
   PR before releasing.

3. **Publish and prepare the deployment PR.** Make sure both repositories have
   clean, up-to-date `main` checkouts and that the local, git-ignored
   `bootstrap-apps.yaml` is configured. Authenticate `gh` for both GitHub
   repositories and ensure `jq`, `yq`, and `task` are available. The Tool
   Planner `main` must include the CI workflow's release-metadata artifact
   change. Then run:

   ```sh
   cd /Users/nicholase/projects/home/cluster2/cluster-template
   ./scripts/release-tool-planner.sh patch
   ```

   Choose `minor` or `major` instead of `patch` when appropriate. The helper
   calls the existing Tool Planner tag script (which asks for confirmation),
   waits for the GitHub Actions build, downloads the API/web digest artifact,
   updates the local bootstrap values, runs `task configure -y`, and opens a
   cluster deployment PR. It stages only the generated Tool Planner Argo
   Application and values; review any other files changed by configuration
   separately. The helper does not merge or deploy the PR.

   If a tag was already published but its cluster PR still needs preparing,
   resume without publishing another tag:

   ```sh
   ./scripts/release-tool-planner.sh deploy vMAJOR.MINOR.PATCH
   ```

4. **Deploy.** Review and merge the cluster deployment PR. Argo CD then syncs
   the new chart and digest-pinned images. Do not push release commits directly
   to `main`; the helper pushes a version tag to Tool Planner and a separate
   deployment branch for the cluster PR.

Set `TOOLPLANNER_REPO` if the Tool Planner checkout is not at the helper's
default `../../../ToolPlanner` path.

> [!TIP]
> Using a **private repository**? Make sure to paste the public key from `github-deploy.key.pub` into the deploy keys section of your GitHub repository settings. This will make sure Argo has read/write access to your repository.

### Stage 6: Bootstrap Talos, Kubernetes, and Argo

> [!WARNING]
> It might take a while for the cluster to be setup (10+ minutes is normal). During which time you will see a variety of error messages like: "couldn't get current server API group list," "error: no matching resources found", etc. 'Ready' will remain "False" as no CNI is deployed yet. **This is normal.** If this step gets interrupted, e.g. by pressing <kbd>Ctrl</kbd> + <kbd>C</kbd>, you likely will need to [reset the cluster](#-reset) before trying again

1. Install Talos:

    ```sh
    task bootstrap:talos
    ```

2. Push your changes to git:

    ```sh
    git add -A
    git commit -m "chore: add talhelper encrypted secret :lock:"
    git push
    ```

3. Install cilium, coredns, spegel, argo and sync the cluster to the repository state:

    ```sh
    task bootstrap:apps
    ```

4. Watch the rollout of your cluster happen:

    ```sh
    kubectl get pods --all-namespaces --watch
    ```

## 📣 Post installation

### ✅ Verifications

1. Check the status of Cilium:

    ```sh
    cilium status
    ```

2. Check the status of Argo and if the Argo resources are up-to-date and in a ready state:

   📍 _Run `task reconcile` to force Argo to sync your Git repository state_

    ```sh
    argocd login argo.${cloudflare_domain} --username admin --password ${argo_password} --insecure
    argocd cluster list
    argocd repo list --output wide
    argocd app list -A --output wide
    ```

3. Check TCP connectivity to both the internal and external gateways:

   📍 _The variables are only placeholders, replace them with your actual values_

    ```sh
    nmap -Pn -n -p 443 ${cluster_gateway_addr} ${cloudflare_gateway_addr} -vv
    ```

4. Check you can resolve DNS for `echo`, this should resolve to `${cloudflare_gateway_addr}`:

   📍 _The variables are only placeholders, replace them with your actual values_

    ```sh
    dig @${cluster_dns_gateway_addr} echo.${cloudflare_domain}
    ```

5. Check the status of your wildcard `Certificate`:

    ```sh
    kubectl -n network describe certificates
    ```
### 🌐 Public DNS

> [!TIP]
> Use the `envoy-external` gateway on `HTTPRoutes` to make applications public to the internet. These are also accessible on your private network once you set up split DNS.

The `external-dns` application created in the `network` namespace will handle creating public DNS records. By default, `echo` and the `argo` are the only subdomains reachable from the public internet. In order to make additional applications public you must **set the correct gateway** like in the HelmRelease for `echo`.

### 🏠 Home DNS

> [!TIP]
> Use the `envoy-internal` gateway on `HTTPRoutes` to make applications private to your network. If you're having trouble with internal DNS resolution check out [this](https://github.com/onedr0p/cluster-template/discussions/719) GitHub discussion.

`k8s_gateway` will provide DNS resolution to external Kubernetes resources (i.e. points of entry to the cluster) from any device that uses your home DNS server. For this to work, your home DNS server must be configured to forward DNS queries for `${cloudflare_domain}` to `${cluster_dns_gateway_addr}` instead of the upstream DNS server(s) it normally uses. This is a form of **split DNS** (aka split-horizon DNS / conditional forwarding).

_... Nothing working? That is expected, this is DNS after all!_

### 🪝 GitHub Webhook

By default Argo will periodically check your git repository for changes. In-order to have Argo reconcile on `git push` you must configure GitHub to send `push` events to Argo.

1. Piece together the full URL with the webhook path appended:

    ```text
    https://argo.${cloudflare_domain}/api/webhook
    ```

3. Navigate to the settings of your repository on GitHub, under "Settings/Webhooks" press the "Add webhook" button. Fill in the webhook URL and your token from `github-push-token.txt`, Content type: `application/json`, Events: Choose Just the push event, and save.

## 💥 Reset

> [!CAUTION]
> **Resetting** the cluster **multiple times in a short period of time** could lead to being **rate limited by DockerHub or Let's Encrypt**.

There might be a situation where you want to destroy your Kubernetes cluster. The following command will reset your nodes back to maintenance mode.

```sh
task talos:reset
```

## 🛠️ Talos and Kubernetes Maintenance

### ⚙️ Updating Talos node configuration

> [!TIP]
> Ensure you have updated `talconfig.yaml` and any patches with your updated configuration. In some cases you **not only need to apply the configuration but also upgrade talos** to apply new configuration.

```sh
# (Re)generate the Talos config
task talos:generate-config
# Apply the config to the node
task talos:apply-node IP=? MODE=?
# e.g. task talos:apply-node IP=10.10.10.10 MODE=auto
```

### ⬆️ Updating Talos and Kubernetes versions

> [!TIP]
> Ensure the `talosVersion` and `kubernetesVersion` in `talenv.yaml` are up-to-date with the version you wish to upgrade to.

```sh
# Upgrade node to a newer Talos version
task talos:upgrade-node IP=?
# e.g. task talos:upgrade-node IP=10.10.10.10
```

```sh
# Upgrade cluster to a newer Kubernetes version
task talos:upgrade-k8s
# e.g. task talos:upgrade-k8s
```

### ➕ Adding a node to your cluster

At some point you might want to expand your cluster to run more workloads and/or improve the reliability of your cluster. Keep in mind it is recommended to have an **odd number** of control plane nodes for quorum reasons.

You don't need to re-bootstrap the cluster to add new nodes. Follow these steps:

1. **Prepare the new node**: Review the [Stage 2: Machine Preparation](#stage-2-machine-preparation) section and boot your new node into maintenance mode.

2. **Get the node information**: While the node is in maintenance mode, retrieve the disk and MAC address information needed for configuration:

   ```sh
   talosctl get disks -n <ip> --insecure
   talosctl get links -n <ip> --insecure
   ```

3. **Update the configuration**: Read the documentation for [talhelper](https://budimanjojo.github.io/talhelper/latest/) and extend the `talconfig.yaml` file manually with the new node information (including the disk and MAC address from step 2).

4. **Generate and apply the configuration**:

   ```sh
   # Render your talosconfig based on the talconfig.yaml file
   task talos:generate-config

   # Apply the configuration to the node
   task talos:apply-node IP=?
   # e.g. task talos:apply-node IP=10.10.10.10
   ```

The node should join the cluster automatically and workloads will be scheduled once they report as ready.

## 🤖 Renovate

[Renovate](https://www.mend.io/renovate) is a tool that automates dependency management. It is designed to scan your repository around the clock and open PRs for out-of-date dependencies it finds. Common dependencies it can discover are Helm charts, container images, GitHub Actions and more! In most cases merging a PR will cause Argo to apply the update to your cluster.

To enable Renovate, click the 'Configure' button over at their [Github app page](https://github.com/apps/renovate) and select your repository. Renovate creates a "Dependency Dashboard" as an issue in your repository, giving an overview of the status of all updates. The dashboard has interactive checkboxes that let you do things like advance scheduling or reattempt update PRs you closed without merging.

The base Renovate configuration in your repository can be viewed at [.renovaterc.json5](.renovaterc.json5). By default it is scheduled to be active with PRs every weekend, but you can [change the schedule to anything you want](https://docs.renovatebot.com/presets-schedule), or remove it if you want Renovate to open PRs immediately.

## 🐛 Debugging

Below is a general guide on trying to debug an issue with an resource or application. For example, if a workload/resource is not showing up or a pod has started but in a `CrashLoopBackOff` or `Pending` state. These steps do not include a way to fix the problem as the problem could be one of many different things.

1. Check if the Argo resources are up-to-date and in a ready state:

   📍 _Run `task reconcile` to force Argo to sync your Git repository state_

    ```sh
    argocd repo list --output wide
    argocd app list -A --output wide
    ```

2. Do you see the pod of the workload you are debugging:

    ```sh
    kubectl -n <namespace> get pods -o wide
    ```

3. Check the logs of the pod if it's there:

    ```sh
    kubectl -n <namespace> logs <pod-name> -f
    ```

4. If a resource exists, try to describe it to see what problems it might have:

    ```sh
    kubectl -n <namespace> describe <resource> <name>
    ```

5. Check the namespace events:

    ```sh
    kubectl -n <namespace> get events --sort-by='.metadata.creationTimestamp'
    ```

Resolving problems that you have could take some tweaking of your YAML manifests in order to get things working, other times it could be a external factor like permissions on a NFS server. If you are unable to figure out your problem see the support sections below.

## 🧹 Tidy up

Once your cluster is fully configured and you no longer need to run `task configure`, it's a good idea to clean up the repository by removing the [templates](./templates) directory and any files related to the templating process. This will help eliminate unnecessary clutter from the upstream template repository and resolve any "duplicate registry" warnings from Renovate.

1. Tidy up your repository:

    ```sh
    task template:tidy
    ```

2. Push your changes to git:

    ```sh
    git add -A
    git commit -m "chore: tidy up :broom:"
    git push
    ```

## ❔ What's next

There's a lot to absorb here, especially if you're new to these tools. Take some time to familiarize yourself with the tooling and understand how all the components interconnect. Dive into the documentation of the various tools included — they are a valuable resource. This shouldn't be a production environment yet, so embrace the freedom to experiment. Move fast, break things intentionally, and challenge yourself to fix them.

Below are some optional considerations you may want to explore.

### DNS

The template uses [k8s_gateway](https://github.com/k8s-gateway/k8s_gateway) to provide DNS for your applications, consider exploring [external-dns](https://github.com/kubernetes-sigs/external-dns) as an alternative.

External-DNS offers broad support for various DNS providers, including but not limited to:

- [Pi-hole](https://github.com/kubernetes-sigs/external-dns/blob/master/docs/tutorials/pihole.md)
- [UniFi](https://github.com/kashalls/external-dns-unifi-webhook)
- [Adguard Home](https://github.com/muhlba91/external-dns-provider-adguard)
- [Bind](https://github.com/kubernetes-sigs/external-dns/blob/master/docs/tutorials/rfc2136.md)

This flexibility allows you to integrate seamlessly with a range of DNS solutions to suit your environment and offload DNS from your cluster to your router, or external device.

### Secrets

SOPS is an excellent tool for managing secrets in a GitOps workflow. However, it can become cumbersome when rotating secrets or maintaining a single source of truth for secret items.

For a more streamlined approach to those issues, consider [External Secrets](https://external-secrets.io/latest/). This tool allows you to move away from SOPs and leverage an external provider for managing your secrets. External Secrets supports a wide range of providers, from cloud-based solutions to self-hosted options.

### Storage

If your workloads require persistent storage with features like replication or connectivity to NFS, SMB, or iSCSI servers, there are several projects worth exploring:

- [rook-ceph](https://github.com/rook/rook) / [longhorn](https://github.com/longhorn/longhorn) / [openebs](https://github.com/openebs/openebs)
- [democratic-csi](https://github.com/democratic-csi/democratic-csi)
- [csi-driver-nfs](https://github.com/kubernetes-csi/csi-driver-nfs) / [csi-driver-smb](https://github.com/kubernetes-csi/csi-driver-smb)
- [synology-csi](https://github.com/SynologyOpenSource/synology-csi)
- [truenas-csi](https://github.com/truenas/truenas-csi) / [tns-csi](https://github.com/fenio/tns-csi)

These tools offer a variety of solutions to meet your persistent storage needs, whether you’re using cloud-native or self-hosted infrastructures.

### Community Repositories

Community member [@whazor](https://github.com/whazor) created [Kubesearch](https://kubesearch.dev) to allow searching Argo Helm Releases across Github and Gitlab repositories with the `kubesearch` topic.

## 🙋 Support

### Community

- Make a post in this repository's GitHub [Discussions](https://github.com/ajaykumar4/cluster-template/discussions).
- Start a thread in the `#support` or `#cluster-template` channels in the [Home Operations](https://discord.gg/home-operations) Discord server.

## 🙌 Related Projects

If this repo is too hot to handle or too cold to hold check out these following projects.

- [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template) - _A template for deploying a Talos Kubernetes cluster including Flux for GitOps_
- [khuedoan/homelab](https://github.com/khuedoan/homelab) - _Fully automated homelab from empty disk to running services with a single command._
- [mitchross/k3s-argocd-starter](https://github.com/mitchross/k3s-argocd-starter) - starter kit for k3s, argocd
- [ricsanfre/pi-cluster](https://github.com/ricsanfre/pi-cluster) - _Pi Kubernetes Cluster. Homelab kubernetes cluster automated with Ansible and FluxCD_
- [techno-tim/k3s-ansible](https://github.com/techno-tim/k3s-ansible) - _The easiest way to bootstrap a self-hosted High Availability Kubernetes cluster. A fully automated HA k3s etcd install with kube-vip, MetalLB, and more. Build. Destroy. Repeat._

## ⭐ Stargazers

<div align="center">

<a href="https://star-history.com/#ajaykumar4/cluster-template&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ajaykumar4/cluster-template&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ajaykumar4/cluster-template&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ajaykumar4/cluster-template&type=Date" />
  </picture>
</a>

</div>

## 🤝 Thanks

Big shout out to [onedr0p](https://github.com/onedr0p)
