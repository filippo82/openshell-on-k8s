# OpenShell on DGX Spark

This installs the full course on one ARM64 DGX Spark running DGX OS. Run setup
over SSH as a user with sudo access. Spark needs outbound access to the package
and image registries and to your OpenAI-compatible model endpoint. Use a host
dedicated to this lab or rerun against an existing installation of this lab.

## Install from your laptop

From this checkout on your laptop, copy the source to
`~/openshell-on-k8s` on Spark so the course commands can find it. The file
list excludes ignored files such as `.env` and generated credentials.

```bash
git ls-files -z --cached --others --exclude-standard |
  tar -cf - --null -T - |
  ssh user@spark 'mkdir -p ~/openshell-on-k8s && tar -xf - -C ~/openshell-on-k8s'
```

You can also clone the repo on Spark at the same path. Set up `.env` on Spark.

```bash
ssh user@spark
cd ~/openshell-on-k8s
cp .env.example .env
chmod 600 .env
${EDITOR:-nano} .env
```

Set `MODEL_BASE_URL`, `MODEL_API_KEY`, and `MODEL_NAME` for your existing
endpoint. An inference service on Spark must listen at an address reachable
from the LiteLLM pod. Use a host IP or DNS name that resolves inside k3s.

Start setup in the SSH session with `./dgx-spark/setup.sh`. To launch it in a
separate session from your laptop, run:

```bash
ssh -t user@spark 'cd ~/openshell-on-k8s && ./dgx-spark/setup.sh'
```

On Spark, `openshell status` and `openshell sandbox list` check the gateway and
sandbox. To verify inference through LiteLLM:

```bash
openshell --workspace lab sandbox exec -n agent-0 -- pi --no-session -p "Write a haiku about Kubernetes pods"
```

If inference fails, check the endpoint URL, model ID, and credential on Spark,
and check LiteLLM's logs with `kubectl -n litellm logs deployment/litellm`.

## Choose the sandbox image

Both choices configure the default workload image for new OpenShell sandboxes.
Full course compatibility requires an image with pi and the lab's LiteLLM
configuration.

| `.env` setting | Behavior |
|---|---|
| `SANDBOX_IMAGE_SOURCE=local` | Spark's default. Builds `images/pi-sandbox` with the Docker engine on Spark and imports the image into k3s. The default tag is `localhost/openshell-lab/pi-sandbox:1.5.2`. |
| `SANDBOX_IMAGE_SOURCE=remote` | Pulls a registry image. Set `SANDBOX_IMAGE` to an ARM64-compatible reference with a tag or SHA-256 digest. |
| `SANDBOX_IMAGE` | In local mode this sets the output tag. In remote mode it selects the registry image, for example `registry.example.com/lab/pi-sandbox:arm64`. |

After editing these settings, rerun setup or run
`ANSIBLE_TAGS=gateway ./dgx-spark/setup.sh` on the installed cluster. Recreate an
existing sandbox to apply the new default image reference.

## Open the UIs through SSH

On your laptop, map both names to loopback in `/etc/hosts`:

```text
127.0.0.1 openshell.spark.test console.spark.test
```

Copy the public lab CA certificate from Spark:

```bash
scp user@spark:/etc/rancher/k3s/openshell-lab-ca.crt ./openshell-lab-ca.crt
```

Trust the certificate in your browser or laptop trust store. On macOS, import
it into Keychain Access and mark it trusted for SSL. Keep this tunnel running
in a laptop terminal:

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:30443:127.0.0.1:30443 user@spark
```

| UI | URL |
|---|---|
| Course, terminal, and Run buttons | [https://openshell.spark.test:30443/](https://openshell.spark.test:30443/) |
| Grafana | [https://openshell.spark.test:30443/grafana](https://openshell.spark.test:30443/grafana) |
| Keycloak | [https://openshell.spark.test:30443/auth](https://openshell.spark.test:30443/auth) |
| OpenShell Console | [https://console.spark.test:30443/](https://console.spark.test:30443/) |

Sign in to the Console and Grafana as `demo` or `learner`. The passwords are
in `~/openshell-on-k8s/.sso-secrets.env` on Spark. SSH is the access boundary
for the course terminal, which uses the lab's operator credentials. Keep the
tunnel local to your laptop.

If you set `PUBLIC_BASE_URL` and `CONSOLE_URL` before the first install, use two
different HTTPS names on port `30443` and map those names instead. With
`ENABLE_SSO=false`, forward the loopback `TRAINING_PORT` over SSH and open the
training site at `http://127.0.0.1:3000/` using the configured port on both ends.
