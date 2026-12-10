# Cognibot Speech System Deployment <br> // `chat_app_deployment`

Bash scripts for setting up a Linux VM into a fully running instance of the Cognibot chat application. Upload `deploy.sh` and a configured `.env` to the VM and run. The script handles everything from Docker installation and SSL certificate retrieval to cloning the app repo and downloading model files from a GCS bucket. The entry point (`deploy.sh`) installs Git, clones this deployment repository onto the VM, then hands off to `utils/controller.sh`, which orchestrates the remaining setup steps in order.

<br>


<!-- ================================================================================ -->
<!-- How to Deploy                                                                    -->
<!-- ================================================================================ -->
# How to deploy

1. Create a local copy of `.env` based on `.env.example` and fill in the fields:

    > | Variable                | Description |
    > |-------------------------|-------------|
    > | `REPO_BRANCH`           | Branch of `v2_benchmarking` to deploy |
    > | `DEPLOYMENT_TARGET`     | Use `main` when deploying a stable version meant for "production"; use `sandbox` for development versions |
    > | `TARGET_PREFIX`         | *URL prefix for the instance (e.g. `sandbox2` -> `sandbox2.cognibot.org`)                                  |
    > | `SKIP_MODEL_REDOWNLOAD` | Set to `true` on re-runs to skip re-downloading model files that are already staged locally (speeds up re-deployments significantly) |
    > | `GOOGLE_KEY_FILE`       | File name of the Google service-account key to use; see "The Google Key" below |
    >
    > \*If the target is set to `main`, this is ignored (and it just goes to `cognibot.org`)

2. SSH into the target VM instance
3. Upload `deploy.sh` and your `.env` to the VM (removing any old copies first)
4. Run `bash deploy.sh` and you are done (takes a **long** time, can be 35+ minutes)

The script will:
- Install Git and Docker (if not already present)
- Clone the app repo and pull the latest changes (leaving out `docs/` and old file versions; see "The App Repository on the VM" below)
- Download model files and credentials from the GCS bucket and copy them into the repo
- Generate project-level `.env` files
- Obtain SSL certificates via Certbot
- Build and start all Docker containers in headless mode

> **NOTE:** If your VMs instance is not already mapped to one of our sandbox URLs, you may need to contact me to do so.

<br>


<!-- ================================================================================ -->
<!-- Architecture Diagram                                                             -->
<!-- ================================================================================ -->
# Project Architecture

```diff
chat_app_deployment/
!├── deploy.sh                    # Entry point; install Git, clone this repo, then call controller.sh
!├── .env                         # Local config (not tracked); see .env.example
 ├── .env.example                 # Template for .env
 ├── utils/
 │   ├── controller.sh            # Orchestrates all setup steps below in order
 │   ├── logging.sh               # ANSI color helpers used across all scripts
 │   ├── env_config.sh            # Derives domain, paths, and env vars from .env
 │   │
 │   ├── docker_utils/            # 1) Stop existing containers & install Docker if missing
 │   │   ├── reset_docker.sh      #    Tears down running containers, prunes dangling resources
 │   │   └── install_docker.sh    #    Installs Docker Engine + Compose plugin (v2)
 │   ├── download_files.sh        # 2) Clone/pull app repo (no docs/); download models & keys from GCS bucket
 │   ├── project_env.sh           # 3) Write per-service .env files (root, frontend, backend)
+│   ├── get_certs.sh             # 4) Request initial SSL certificates via Certbot/nginx
 │   ├── launch_containers.sh     # 5) Launch Docker in headless mode
 │   │
-│   └── reset_databases.sh       # Manual, guarded reset; NEVER run during deployment
 │
 └── ...
```








<!-- ================================================================================ -->
<!-- Miscellaneous Notes                                                              -->
<!-- ================================================================================ -->


<br>

---







<!-- -------------------------------------------------------------------------------- -->
<!-- Console Commands                                                                 -->
<!-- -------------------------------------------------------------------------------- -->
<details closed><summary>Helpful Console Commands</summary>

<br>

**Check running containers**
```bash
sudo docker ps -a
```

**Check container logs** (swap `backend` for any of the container names):
```bash
# The last 200 lines
sudo docker logs --tail 200 backend

# The last 15 minutes
sudo docker logs --since 15m backend

# The last 15 minutes, capped at 200 lines
sudo docker logs --since 15m --tail 200 backend
```

To get even more precise, you can use specific timestamp ranges:
```bash
# Specific timestamp ranges
sudo docker logs -t --since 2026-12-10T14:10:00 --until 2026-12-10T14:20:00 backend
```

**Verify containers are responding from inside the VM:**
```bash
sudo docker exec nginx curl -s http://frontend:5173
sudo docker exec nginx curl -s http://backend:8000/api/health/
```

**Re-running the deploy script** (remove old files from the VM first):
```bash
rm deploy.sh .env
```
Then re-upload and run `bash deploy.sh` again. Port conflicts from the previous run are handled automatically. The script tears down existing containers before rebuilding.

**Manual container teardown** (if you need to stop containers outside of a full re-deploy):
```bash
cd v2_benchmarking/
sudo docker compose down
```

The `rag_vectorstore` Django migration automatically enables the PostgreSQL
`vector` extension when a new vector database is migrated.

<hr><br>
</details>


<!-- -------------------------------------------------------------------------------- -->
<!-- The Google Key (how the backend signs in to Google, and how to switch keys)      -->
<!-- -------------------------------------------------------------------------------- -->
<details closed><summary>Google Key</summary>

The backend signs in to Google Cloud with a service-account key file for: ASR/STT, TTS, and access to the recordings' Cloud Storage Bucket. Unlike other `.env` variables, this key comes in its own JSON file that is stored in the deployment's dedicated Cloud Storage Bucket, and it gets pulled during deployment.

> **NOTE:** No longer uses a static file name because some projects need different permissions than others (changed 2026-12).

1. `GOOGLE_KEY_FILE` in the uploaded `.env` gives the name of the JSON key file in the bucket's `deployment-files/` folder.
2. `download_files.sh` downloads that file, and copies it into `v2_benchmarking/backend/credentials/` (git-ignored).
3. `project_env.sh` writes `GOOGLE_APPLICATION_CREDENTIALS = /app/credentials/<file>` into `backend/.env`. The `backend/` folder is mounted in the container at `/app`, and Google's libraries read that variable by themselves.

### How to switch keys?
Upload the new key file to `deployment-files/` in the bucket, set `GOOGLE_KEY_FILE` to its file name, and deploy again.

### What permissions does each key's service account need?
Each key comes from one of the service accounts for our Google Cloud project. The permissions that a service account needs depend on what Google Cloud services the version of the project/repository uses.

By default, all versions of the project need at least a basic key (without any specific roles set for it), which gives most permissions required (speech-to-text v1 and text-to-speech don't need roles). We also need Cloud Storage Bucket access for saving the audio recordings.

Google has two speech-to-text APIs, and only v2 needs a role: the `Cloud Speech Client` role (`roles/speech.client`) on the project. Greek always uses v1. English and German use whichever API the app's `STT_LONG_API` setting picks (`backend/chat_app/websocket/harnesses/languages.py`). When it picks v2, `GOOGLE_KEY_FILE` must name a key whose service account has that role, or English and German chats won't recognize any speech.

The app repository's `docs/system-details/technical-overview.md` (in the branch you deploy, on GitHub; the VM's copy leaves out `docs/`) lists which API each language uses, and where Google processes its speech.


<hr><br>
</details>


<!-- -------------------------------------------------------------------------------- -->
<!-- The App Repository on the VM (a blobless clone without docs/)                    -->
<!-- -------------------------------------------------------------------------------- -->
<details closed><summary>The App Repository on the VM</summary>

`download_files.sh` keeps the VM's copy of `v2_benchmarking` small:

- It is a blobless clone: git downloads the commit history, but no old versions of files. Each deploy downloads only the files it checks out.
- It leaves out the `docs/` folder (a sparse checkout), so the screenshots in the docs never reach the VM. Nothing the app runs reads `docs/`, and the Docker builds only see `backend/`, `frontend/`, and `nginx/`.

A VM whose copy is still a full clone (every version of every file, over 100 MB) gets a fresh blobless `.git` once, on its next deploy. Files git doesn't track stay where they are: the `.env` files, the Google key, the models, the seed data, and `backend/media/`.

### How to check it on the VM
```bash
cd ~/v2_benchmarking
git config --get remote.origin.promisor   # true
git sparse-checkout list                  # /* and !/docs/
du -sh .git                               # a few MB
```

### How to see `docs/` on the VM anyway
```bash
git -C ~/v2_benchmarking sparse-checkout disable
```
The next deploy leaves it out again.

<hr><br>
</details>


<!-- -------------------------------------------------------------------------------- -->
<!-- Walkthrough for Resetting DB (only to start over; schema changes now migrate)    -->
<!-- -------------------------------------------------------------------------------- -->
<details closed><summary>Resetting the DB</summary>

The app commits its Django migrations, so deploying a schema change migrates the existing database and keeps its data; no reset is needed. Reset only to start over with empty databases, or once on a VM whose database was created before the migrations were committed (November 2026). Such a database has its own private migration history; see `backend/README.md` § Database Migrations in the app repository. The reset helper is deliberately separate from `deploy.sh`, requires both a command-line flag and typed confirmation, and deletes only the two database volumes and any `chat_app` migration files git does not track.

Run it from the deployment repository:
```bash
bash utils/reset_databases.sh --confirm-reset
```

On a deployed VM, the helper reads the uploaded `.env` beside `deploy.sh`
(`~/.env`). For a local deployment-repository checkout, it falls back to the
repository's own `.env` file.

After redeploying, the `rag_vectorstore` migration enables the PostgreSQL
`vector` extension automatically before creating any vector columns.

<hr><br>
</details>


<!-- -------------------------------------------------------------------------------- -->
<!-- TODO List                                                                        -->
<!-- -------------------------------------------------------------------------------- -->
<details closed><summary>To Do</summary>

* Maybe combine the two env steps?
* Didn't realize you could do functions with this stuff... need to add more like I did with the demo data in `download_files.sh`

<hr><br>
</details>
