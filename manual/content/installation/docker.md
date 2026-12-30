---

title: "Run EximeeBPMS using Docker"
weight: 20

menu:
  main:
    name: "Docker"
    identifier: "installation-guide-docker"
    parent: "installation-guide"
    pre: "Run the Full Distribution using Docker"

---

# Community Edition

The Community Edition docker images can be found on [GitHub](https://github.com/EximeeBPMS/eximeebpms-docker) and [GitHub Container Registry](https://github.com/orgs/EximeeBPMS/packages/container/package/eximeebpms-bpm-platform).

## Start EximeeBPMS Run using Docker

To start [EximeeBPMS Run]({{< ref "/user-guide/eximeebpms-bpm-run.md" >}}) execute the following commands:

```shell
docker pull ghcr.io/eximeebpms/eximeebpms-bpm-platform:latest
docker run -d --name eximeebpms -p 8080:8080 ghcr.io/eximeebpms/eximeebpms-bpm-platform:latest
```

Please note that by default the Spring Boot distribution is used. For a guide on how to use one of the other distributions, see the [tag schema](https://github.com/EximeeBPMS/eximeebpms-docker#supported-tagsreleases).

For deploying this image on Kubernetes or OpenShift, see [Run EximeeBPMS on Kubernetes / OpenShift]({{< ref "/installation/kubernetes.md" >}}).

# Enterprise Edition

Enterprise Edition Docker images are not published to a public registry. They are distributed through a private, authenticated container registry as part of an EximeeBPMS Enterprise Edition subscription — see [Licenses — Enterprise Edition]({{< ref "/introduction/licenses.md" >}}#enterprise-edition). Contact your EximeeBPMS account team to obtain registry credentials.

Once you have credentials, log in to the registry and pull/run the image the same way as the Community Edition image above:

```shell
docker login <registry-host-provided-by-support>
docker pull <registry-host>/eximeebpms/eximeebpms-bpm-platform:run-1.3.1-ee
docker run -d --name eximeebpms -p 8080:8080 <registry-host>/eximeebpms/eximeebpms-bpm-platform:run-1.3.1-ee
```

The Enterprise Edition image follows the same `<distro>-<version>` tag scheme as the Community Edition image.

For deploying the Enterprise Edition image on Kubernetes, see [Run EximeeBPMS on Kubernetes / OpenShift — Enterprise Edition]({{< ref "/installation/kubernetes.md" >}}#enterprise-edition).

The Web Modeler has an image of its own, see [Web Modeler]({{< ref "/user-guide/web-modeler.md#docker" >}}).

## MCP in Enterprise Run

Set `RUN_IMAGE` to the Enterprise Run image and tag that include MCP. For a local test on a new database,
set a unique password for the initial `demo` administrator and bind the published port to loopback.

~~~bash
read -rsp 'Initial administrator password: ' EXIMEEBPMS_BPM_ADMINUSER_PASSWORD; echo
: "${EXIMEEBPMS_BPM_ADMINUSER_PASSWORD:?Password required}"
export EXIMEEBPMS_BPM_ADMINUSER_PASSWORD
docker run --rm -p 127.0.0.1:8080:8080 \
  -e EXIMEEBPMS_BPM_ADMINUSER_PASSWORD \
  -e EXIMEEBPMS_BPM_RUN_AUTH_ENABLED=true \
  -e EXIMEEBPMS_BPM_AUTHORIZATION_ENABLED=true \
  "${RUN_IMAGE:?Set RUN_IMAGE to an Enterprise Run image}" ./eximeebpms.sh --mcp
~~~

The explicit wrapper is needed because a Docker command replaces the image's default command.
Add `--webapps` if you also need the web applications. Connect to `http://127.0.0.1:8080/mcp`
for this local test. Use TLS outside the local test and follow the [MCP server]({{< ref "/user-guide/mcp-server.md" >}}) guide for client setup.

For TLS, either terminate it at a reverse proxy that forwards `/mcp` to the container over a private network, or let
Run serve HTTPS with a mounted key store. Run then listens on its HTTPS port, for example:

~~~bash
read -rsp 'Initial administrator password: ' EXIMEEBPMS_BPM_ADMINUSER_PASSWORD; echo
: "${EXIMEEBPMS_BPM_ADMINUSER_PASSWORD:?Password required}"
export EXIMEEBPMS_BPM_ADMINUSER_PASSWORD
docker run --rm -p 8443:8443 \
  -v /path/to/keystore.p12:/certs/keystore.p12:ro \
  -e SERVER_PORT=8443 \
  -e SERVER_SSL_KEY_STORE=/certs/keystore.p12 \
  -e SERVER_SSL_KEY_STORE_TYPE=PKCS12 \
  -e SERVER_SSL_KEY_STORE_PASSWORD \
  -e EXIMEEBPMS_BPM_ADMINUSER_PASSWORD \
  -e EXIMEEBPMS_BPM_RUN_AUTH_ENABLED=true \
  -e EXIMEEBPMS_BPM_AUTHORIZATION_ENABLED=true \
  "${RUN_IMAGE:?Set RUN_IMAGE to an Enterprise Run image}" ./eximeebpms.sh --mcp
~~~

Export `SERVER_SSL_KEY_STORE_PASSWORD` in the shell first, and use a certificate whose host name your client connects to.
Without `EXIMEEBPMS_BPM_ADMINUSER_PASSWORD`, Run creates the `demo` administrator with the password `demo` whenever no
`demo` user exists.
