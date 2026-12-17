# Photon Fusion 2 sample project

![Add Edgegap dedicated game servers to Photon Fusion 2's Asteroids sample in Unity.](docs/images/card.jpg)

This guide will help you create a headless server on Edgegap for a Unity project using [Photon Fusion 2]( https://doc.photonengine.com/en-us/fusion/current/getting-started/fusion-intro) as its networking solution. You will need an account with both Edgegap and Photon for this.

We will use the sample project [Asteroid Simple (Host)](https://doc.photonengine.com/fusion/current/game-samples/fusion-asteroids) from Photon Fusion as an example.

## Tutorial

To test this sample, you need Unity 6 (6000.0 or later) with the Linux Dedicated Server Build Support module and Docker:

- Clone the repo via the `git clone [URL]` command;
- In the Unity editor, set these values with your own:
    - In `PhotonAppSettings.asset`: `App Id Fusion`;
- Make sure both scenes under `Assets/Asteroids-Host-Simple/Scenes` are included in the build settings.
- Build & containerize your server with the Edgegap plugin (**Tools / Edgegap Hosting**). The project already includes the plugin; if Unity reports `No Linux sysroot found`, open Package Manager and make sure `com.unity.toolchain.win-x86_64-linux-x86_64` is installed.
- Push the image and create the app version (port `gameport`, internal `7777`, `UDP`) with the plugin, or with the API (next section).
- Start a deployment with the API (below) or from the Edgegap dashboard.
- Before launching the client:
    - Enter the [Photon region](https://doc.photonengine.com/fusion/current/manual/connection-and-matchmaking/regions#available-regions) that corresponds to the server's deployed location in `PhotonAppSettings.asset`: `Fixed Region`. If left empty, it will by default use the Photon region with the lowest ping.
- Launch the game in the editor:
    - For room name, input your deployment's Host URL (the `fqdn` from the deploy response or the dashboard), in format `{request_id}.pr.edgegap.net`.
    - Click on `Start Edgegap`.

The game will search for an available room with the specified name. After a short moment, the client should successfully connect to the server.

## Set up with the API

`scripts/edgegap-setup.sh` (or `scripts/edgegap-setup.ps1` on PowerShell) creates your container registry, pushes the image with a short-lived credential, and creates the application and version (1 vCPU, 2 GB, port `7777` UDP). It reads your API token (dashboard: **User Settings > Tokens**) from the environment, can be run again safely, and deletes the credential when it finishes:

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
scripts/edgegap-setup.sh --image <your local server image>      # PowerShell: scripts/edgegap-setup.ps1 -Image <your local server image>
```

It prints the application and version name (default app `asteroids`, version = the UTC tag). `--app` and `--tag` change them. The `.sh` version needs `curl` and `jq`.

The same steps with curl:

```bash
AUTH="Authorization: $EDGEGAP_API_TOKEN"
# 1. Your registry (the same one every time)
curl -s -X POST https://api.edgegap.com/v3/container-registry -H "$AUTH"                    # -> registry_host, project
# 2. A short-lived credential (valid 24 h)
curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials \
  -H "$AUTH" -H 'content-type: application/json' -d '{"label":"asteroids"}'                  # -> id, username, secret
echo "<secret>" | docker login registry.edgegap.com --username "<username>" --password-stdin
docker tag <your local server image> registry.edgegap.com/<project>/asteroids:<tag>
docker push registry.edgegap.com/<project>/asteroids:<tag>
curl -s -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "$AUTH"
# 3. Application and version
curl -s -X POST https://api.edgegap.com/v1/app -H "$AUTH" -H 'content-type: application/json' \
  -d '{"name":"asteroids","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/asteroids/version -H "$AUTH" -H 'content-type: application/json' -d '{
  "name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap",
  "docker_image":"<project>/asteroids","docker_tag":"<tag>","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,
  "ports":[{"port":7777,"protocol":"UDP","to_check":false,"tls_upgrade":false,"name":"gameport"}]}'
# 4. Deploy it close to a player
curl -s -X POST https://api.edgegap.com/v1/deploy -H "$AUTH" -H 'content-type: application/json' \
  -d '{"app_name":"asteroids","version_name":"<tag>","ip_list":["<a player IP>"]}'
```

Prefer the dashboard? Create the application and version there with the same image, tag and port, and use the Container Registry credentials it shows for `docker login`.

## Troubleshooting

- If the client is unable to connect to the specified room name with an error code of `Game Does Not Exist (32758)` but the server is up and running correctly, it's possible that the [region](https://doc.photonengine.com/fusion/current/manual/connection-and-matchmaking/regions#available-regions) used by the client does not correspond to the same region that the server is in. You can double-check the server's location using the deployment map on the Edgegap dashboard, and compare it to the region code set in `PhotonAppSettings.asset`: `Fixed Region`.


You can see the full documentation [here](https://docs.edgegap.com/docs/sample-projects/photon-fusion-2-on-edgegap).
