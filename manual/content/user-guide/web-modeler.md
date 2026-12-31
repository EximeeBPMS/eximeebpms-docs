---

title: 'Web Modeler'
description: "Model BPMN and DMN in the browser and deploy to your engines: using the EximeeBPMS Web Modeler, and running it as a jar, with Docker or on Kubernetes."
weight: 53

menu:
  main:
    identifier: "user-guide-web-modeler"
    parent: "user-guide"

---

{{< note title="Enterprise Edition only" class="warning" >}}
The web modeler is a separate application with its own version line, independent of the engine's.
This page describes version **1.2.0**.
{{< /note >}}

The EximeeBPMS Web Modeler edits BPMN and DMN models in the browser and deploys them to the engines an
operator has configured. Users install nothing. It includes the ad-hoc subprocess's properties and checks of the
[plugin for Camunda Modeler]({{< ref "/user-guide/ai-agent/modeler-plugin.md" >}}) and the
[element templates]({{< ref "/user-guide/ai-agent/element-templates.md" >}}) of the AI agent and the connectors.

It stores no models: they live in the open page and in your files. It does not start process instances and has
no shared repository or versions.

# Model and Deploy

## Deploy a process

1. Open the modeler's address. A BPMN diagram to start from is open; **New BPMN**, **New DMN** and
   **Open…** add further models, each in a tab.
2. Edit the model. **Problems** lists what the modeler finds in a BPMN model; click a problem to go to
   its element. These problems do not prevent a deployment.
3. Click **Engines**, choose an engine and log in with your user of that engine. For an engine with single
   sign-on, the login opens in a window of its own; allow the page to open windows.
4. Click **Deploy…**. Check the engine, the deployment name and the tenant, choose which of the open files to
   deploy, and click **Deploy**. With *Deploy only changed resources*, the engine creates no new version of
   a file that equals its latest version among the modeler's deployments with the same deployment name and
   tenant. What other applications deployed does not count.
5. The result names the new versions, if there are any. If the engine finds problems in a model, they are
   listed by file and marked on their elements; click one to go to the element, correct it and deploy again. Other
   refusals, such as a missing permission, are a single message.
6. If the page says that it is not known whether the engine deployed, look at the deployments under
   **Engines** before you try again.

{{< img src="../img/web-modeler-problems.png" title="A deployment the engine refused: the problem is listed and marked on its element" >}}

To deploy, you need the permission **Create** on Deployment in the engine.

## Save your work

A ● on a tab marks a model that is not saved to a file. The page keeps models in memory only: **Save** them
before you close it. Closing a tab with changes asks first, and so does the browser when you leave the page, but
a browser that crashes takes unsaved models with it.

Chrome and Edge save back into the opened file. Other browsers download the file instead, and so does every browser
when the modeler's address is neither `https://` nor `localhost`.

## Open a deployed model

**Engines** lists the deployed processes, decisions and deployments you may read. A model you open from
there is a copy, not saved to a file. Only **Deploy…** changes anything on the engine.

## XML, pictures and DMN versions

* **XML…** shows the model as **Save** would write it, to copy or edit. **Apply** replaces the model with the
  edited XML and starts a new undo history. XML the editor cannot show is refused, and so
  is DMN of another version than 1.3. If content would be lost, the page says so and applies the XML only when you
  click **Apply** again.
* **Export PNG** and **Export SVG** write the whole diagram to a file: a BPMN diagram or the requirements
  diagram of a DMN model. Open a collapsed subprocess to export its diagram.
* DMN 1.1 and 1.2 models are converted to DMN 1.3 when they are opened, and the page says so. The file
  changes only when you save the converted model. DMN 1.4 and later are refused.
* A BPMN model without diagram data cannot be opened.

# Run the Web Modeler

## Prerequisites

* Java 21 or later for the jar; the image brings its own.
* An address with TLS for the users, such as `https://modeler.example.com`, without a path. See [TLS](#tls).
* Engines whose REST API the modeler reaches over `https`. The browsers do not call the engines, so these need
  no CORS configuration.

### Requirements on the engines

An engine must require authentication on `/version` and all operations the modeler calls, and have authorization
enabled. In EximeeBPMS Run that is `eximeebpms.bpm.run.auth.enabled=true` and
`eximeebpms.bpm.authorization.enabled=true`; for others see
[REST authentication]({{< ref "/reference/rest/overview/authentication.md" >}}).

The engine decides what a user may do; the modeler has no permissions of its own. To deploy, a user needs
**Create** on Deployment; to list and open what others have deployed, **Read** on Deployment, Process Definition
and Decision Definition. See [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md" >}}).

{{< note title="Without authorization every user may deploy" class="warning" >}}
The modeler cannot see whether an engine has authorization enabled. Without it, everybody who can log in to the
engine can deploy to it.
{{< /note >}}

The modeler asks every engine for `/version` without credentials, at the start and every `probe-interval`. It
does not use an engine that answers otherwise than configured, and the log says why. It checks no other
operation: that the rest is protected too is up to the engine's configuration.

An engine without REST authentication works only if it is configured with `auth: anonymous`. Then everybody who
reaches the modeler can deploy to it, and the page warns of it permanently. Never use this on a shared environment.

**Tenants.** The engine does not check that a user belongs to the tenant they deploy to, and the modeler does not
restrict it: who may deploy, may deploy to any tenant. `tenant-id` is only the value the modeler proposes.

## Executable jar

Obtain `eximeebpms-web-modeler-<version>.jar` through the channel you receive Enterprise artifacts from. Put the
[configuration](#configuration) into `application.yml` in the directory you start it from:

```shell
java -Xmx512m -jar eximeebpms-web-modeler-<version>.jar
```

To try it on your own computer with an engine there, without TLS:

```shell
java -jar eximeebpms-web-modeler-<version>.jar --server.port=8090 --server.address=127.0.0.1 \
  --eximeebpms.web-modeler.public-url=http://localhost:8090 \
  --eximeebpms.web-modeler.allow-plain-http=true \
  --eximeebpms.web-modeler.engines.local.url=http://localhost:8080/engine-rest
```

Use `allow-plain-http` for development only, with Chrome or Firefox: Safari does not accept the session cookie
from `http://localhost`. For an engine without REST authentication add
`--eximeebpms.web-modeler.engines.local.auth=anonymous`.

## Docker

The image is `<registry-host>/eximeebpms/eximeebpms-web-modeler`, in the same private registry as the other
Enterprise images; see [Docker]({{< ref "/installation/docker.md" >}}#enterprise-edition) for how to obtain access. It is
tagged with the version, without `-ee`, is built for `linux/amd64` and runs as user `1000`, who must be able to
read the mounted configuration.

```shell
docker run -p 127.0.0.1:8080:8080 --memory 1g \
  -v "$PWD/application.yml:/opt/eximeebpms-web-modeler/config/application.yml:ro" \
  -v "$PWD/engine-ca.crt:/etc/web-modeler/engine-ca.crt:ro" \
  <registry-host>/eximeebpms/eximeebpms-web-modeler:1.2.0
```

The port is open to the host only, where the reverse proxy runs. The modeler sees such a proxy at the gateway
of the Docker network, so that is its `internal-proxies`: `172.17.0.1/32` on the default bridge.

Java takes 75% of the container's memory for its heap; `JAVA_TOOL_OPTIONS` replaces that. The health
endpoint is `/actuator/health`.

## Configuration

```yaml
eximeebpms.web-modeler:
  public-url: https://modeler.example.com   # required: the address users open
  engines:
    production:
      url: https://engine.example.com/engine-rest
      label: Production
      tenant-id: sales                      # proposed for a deployment
      tls.bundle: engine                    # only for a CA that Java does not know
spring.ssl.bundle.pem:
  engine.truststore.certificate: file:/etc/web-modeler/engine-ca.crt
server:                                     # TLS ends at a reverse proxy
  # address: 127.0.0.1                      # for the jar with the proxy on the same host, not in a container;
                                            # internal-proxies is then 127.0.0.1/32
  request.header.forwarded.strategy: web-server
  tomcat.remoteip.internal-proxies: 10.0.0.4/32   # the address the proxy connects from
```

The modeler does not start without the `server` settings of a proxy or a certificate of its own, see
[TLS](#tls), nor with a `tls.bundle` whose file it cannot read. For an engine with a certificate of a public CA,
leave out `tls.bundle` and `spring.ssl.bundle.pem`.

| Property under `eximeebpms.web-modeler` | Default | Meaning |
| --- | --- | --- |
| `engines.<name>.auth` | `basic` | `basic`, `bearer` ([single sign-on](#single-sign-on)), or `anonymous` for an engine without REST authentication |
| `engines.<name>.oidc.*` | | the identity provider of a `bearer` engine |
| `connect-timeout`, `read-timeout` | `5s`, `30s` | of a call to an engine; `connect-timeout` is also how long a call waits for one of `max-concurrent-calls` |
| `transfer-timeout` | `60s` | for a browser to send a deployment, and to receive an answer |
| `probe-interval` | `30s` | how often each engine's authentication is checked |
| `max-upload-size` | `5MB` | of one deployment, which is held in memory; at most `1GB` |
| `max-response-size` | `10MB` | of one answer of an engine, which is held in memory; at most `1GB`. A larger resource cannot be opened |
| `max-concurrent-calls` | `10` | calls to one engine at a time; further ones wait, then get `engine-busy` |
| `session.idle-timeout`, `session.max-lifetime` | `30m`, `8h` | when a login ends |
| `session.max-active` | `10000` | sessions held at a time |
| `login.attempts-per-session`, `login.attempts-per-address` | `5`, `20` | login attempts a minute |
| `element-templates.dir` | | a directory with your own element templates (`*.json`) |

The modeler reads the configuration and the element templates only when it starts. It does not start
with a template file that is not valid JSON, or with a template that has no `id` or repeats the `id` and `version` of
another one in your files; the log names the file.

## TLS

The browser sends passwords to the modeler, or the code of a login at an identity provider;
the modeler sends passwords and tokens to the engine, and codes and refresh tokens to the provider.
So it does not start with an `http` engine or provider, or without TLS to the browser.
TLS ends either at the modeler (`server.ssl.*`) or at a reverse proxy, as in the example above.

Behind a proxy, the modeler receives passwords in plain HTTP and cannot check that they came through the
proxy. So make sure that

- nobody but the proxy can connect to the modeler: a firewall or a network policy, or
  `server.address: 127.0.0.1` with the proxy on the same host. An internal address alone does not do it;
- the proxy serves the modeler over HTTPS only, and at most redirects plain HTTP;
- the proxy sets `X-Forwarded-For` and `X-Forwarded-Proto` itself and does not pass on what a client sent
  in them;
- `internal-proxies` names the proxy's address only, or the narrowest range it can have.

The modeler does not start with the strategy's deprecated name,
`server.forward-headers-strategy`.

A proxy that authenticates users itself must remove the `Authorization` header: the modeler
refuses a request that has one.

For TLS at the modeler itself, put this in place of the proxy's `server` settings, and add the port that users open
to `public-url`, here `https://modeler.example.com:8443`; otherwise the modeler refuses their logins:

```yaml
server:
  port: 8443
  ssl:
    certificate: file:/etc/web-modeler/tls.crt       # with the chain
    certificate-private-key: file:/etc/web-modeler/tls.key
```

In Docker, mount both files, which user 1000 must be able to read, and publish that port instead:
`-p 8443:8443`.

An engine or identity provider whose certificate comes from a CA that Java does not know needs a
bundle with that CA, named in its `tls.bundle`:

```yaml
spring.ssl.bundle.pem:
  engine.truststore.certificate: file:/etc/web-modeler/engine-ca.crt
```

## Sessions and memory

Logins are in memory: a restart logs everybody out, and several instances need sticky
sessions. The passwords and tokens of logged-in users are in the process's memory, and so in a
heap dump of it; they are never written to disk or logged.

As a guide for each engine, reckon with `max-concurrent-calls` × (2 × `max-response-size`
+ 2 × `max-upload-size`) for the calls, 300 MB by default, and about 150 MB for the modeler itself. It is no
hard limit: reading an upload can briefly take more, and logins and the checks of the engines come on top. Java
takes a quarter of the machine's or container's memory for its heap unless told otherwise: with one
engine give it 512 MB of heap (`-Xmx512m`), and more with further engines or higher limits. The
process needs memory beside its heap, so a container's limit must be higher than that. Watch the use under your load.

## Single sign-on

An engine that takes [JWT access tokens]({{< ref "/reference/rest/overview/authentication.md#jwt-access-tokens" >}})
on its REST API is a `bearer` engine. That needs Enterprise engine **1.4.6-ee** or later,
with bearer tokens chosen as its authentication method as described there. Its users log in at the
OpenID Connect provider that issues those tokens:

```yaml
eximeebpms.web-modeler:
  public-url: https://modeler.example.com
  engines:
    production:
      url: https://engine.example.com/engine-rest
      auth: bearer
      oidc:
        issuer: https://idp.example.com/realms/company   # the engine's issuer-uri
        client-id: web-modeler
        client-secret: ${WEB_MODELER_CLIENT_SECRET}      # not for a public client
        user-claim: preferred_username                   # the engine's user-claim
```

| Property under `engines.<name>.oidc` | Default | Meaning |
| --- | --- | --- |
| `issuer` | | exactly as the provider's metadata names it, which the modeler reads from `<issuer>/.well-known/openid-configuration` at the first login |
| `client-id` | | the modeler's client at the provider |
| `client-secret` | | none makes it a public client; PKCE is used either way. The client sends it by `client_secret_basic`, or by `client_secret_post` if the provider offers only that |
| `scopes` | | to ask for beside `openid`, such as the engine's API scope or `offline_access` |
| `user-claim` | `sub` | the claim of the ID token with the user's name in the engine |
| `trusted-audiences` | | audiences an ID token may name beside `client-id`; one with any other is refused |
| `authorization-parameters.*` | | further parameters of the login's URL, such as `audience`, `resource` or `prompt` |
| `tls.bundle` | | a `spring.ssl.bundle.*` with the provider's CA |

At the provider, register a client for the authorization code flow with the redirect URI
`<public-url>/?engine=<name>`, such as `https://modeler.example.com/?engine=production`: each engine
has its own. The access tokens must have the audience the engine expects: in
Keycloak through an audience mapper, in Microsoft Entra ID through the engine's API scope in
`scopes`, elsewhere often through `authorization-parameters.audience`.

The engine takes the user from the access token, by its own `user-claim`; the modeler shows the one
from the ID token. Name the same claim in both, one the provider puts into both tokens and
that never changes for a user: a login renewed for another name ends. In
Entra ID `sub` differs between the two: use `oid`.

- The provider signs its ID tokens with RS, PS or ES and 256, 384 or 512; others, such as EdDSA, are
  refused, and the log names them.
- A login has to be completed within 30 minutes, and before the session it was begun in ends: with a login to
  another engine, that is after `session.idle-timeout` or `session.max-lifetime`.
- The modeler renews a token with the refresh token when the user next calls the engine and the token has ended or
  ends within 10 seconds. Without a refresh token the login ends with the first token.
- A token whose lifetime the provider does not tell is renewed once the engine refuses it; what the user did
  then has to be tried again. If the engine refuses it within 10 seconds of its issue, the login ends.
- While the provider cannot be reached, the login stays and the token is used until it ends or the engine
  refuses it; then calls fail until the provider is back. The login ends when the provider refuses to renew the token for good,
  when the engine refuses a token before its known end, and with the modeler's session.
- **Log out** makes the modeler forget the tokens; the user stays logged in at the provider, so the
  next login may ask for nothing. `authorization-parameters.prompt: login` makes it ask.
- Every `bearer` engine has a login of its own, also with the same provider.
- An engine that takes Basic beside bearer tokens can be configured as either.

## Kubernetes

The example runs one replica behind an ingress that ends TLS, also in a namespace that enforces the Pod Security
Standard *restricted*. Create first, in the modeler's namespace:

```shell
login=$(mktemp -d)                              # a new directory, with this login only
docker --config "$login" login <registry-host> &&   # asks for the password
  grep -q '"auth"' "$login/config.json" &&
  kubectl create secret generic eximeebpms-registry --type=kubernetes.io/dockerconfigjson \
    --from-file=.dockerconfigjson="$login/config.json"
rm -r "$login"
kubectl create secret tls web-modeler-tls --cert=tls.crt --key=tls.key
kubectl create configmap web-modeler-engine-ca --from-file=ca.crt      # the CA of the engine's certificate
```

If Docker keeps passwords in a credential store, the file has none and these commands create no secret `eximeebpms-registry`: then
take the pull secret from your registry's or cluster's tooling. The registry's user needs read access only.

If the registry's certificate comes from a CA the nodes do not know, add that CA to their container runtime.
A manifest cannot do that; without it the pod's events show `x509: certificate signed by unknown authority`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-modeler
  labels:
    app.kubernetes.io/name: web-modeler
data:
  application.yml: |
    eximeebpms.web-modeler:
      public-url: https://modeler.example.com
      engines:
        production:
          url: https://engine.example.com/engine-rest
          label: Production
          tls.bundle: engine              # not for a certificate of a public CA
    spring.ssl.bundle.pem:
      engine.truststore.certificate: file:/etc/web-modeler/engine-ca/ca.crt
    server:
      request.header.forwarded.strategy: web-server
      tomcat.remoteip.internal-proxies: 10.42.0.0/16   # the ingress controller's pods
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-modeler
  labels:
    app.kubernetes.io/name: web-modeler
spec:
  replicas: 1                             # more need sticky sessions
  strategy:
    type: Recreate                        # never two pods, which would not share the logins
  selector:
    matchLabels:
      app.kubernetes.io/name: web-modeler
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-modeler
    spec:
      automountServiceAccountToken: false
      enableServiceLinks: false
      imagePullSecrets:
        - name: eximeebpms-registry
      nodeSelector:
        kubernetes.io/arch: amd64
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: web-modeler
          image: <registry-host>/eximeebpms/eximeebpms-web-modeler:1.2.0
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 100m
              memory: 1Gi
            limits:
              memory: 1Gi                 # Java's heap takes 75% of it
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: [ALL]
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            periodSeconds: 2
            failureThreshold: 60
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: http
          volumeMounts:
            - name: config
              mountPath: /opt/eximeebpms-web-modeler/config
              readOnly: true
            - name: engine-ca
              mountPath: /etc/web-modeler/engine-ca
              readOnly: true
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: config
          configMap:
            name: web-modeler
        - name: engine-ca
          configMap:
            name: web-modeler-engine-ca
        - name: tmp                       # the web server's working directory
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: web-modeler
  labels:
    app.kubernetes.io/name: web-modeler
spec:
  selector:
    app.kubernetes.io/name: web-modeler
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-modeler
  labels:
    app.kubernetes.io/name: web-modeler
  annotations:
    # HTTPS only: nobody shall enter a password on a page sent in plain HTTP
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  # ingressClassName: ...                 # unless the cluster has a default one
  tls:
    - hosts:
        - modeler.example.com
      secretName: web-modeler-tls
  rules:
    - host: modeler.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-modeler
                port:
                  name: http
---
# Passwords reach the pod in plain HTTP and it believes the forwarded headers of its proxies:
# only the ingress controller may connect. Other policies that select the pod add to this one, and
# the pod's own node can always connect.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-modeler
  labels:
    app.kubernetes.io/name: web-modeler
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: web-modeler
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system   # the ingress controller's
          podSelector:
            matchLabels:
              app.kubernetes.io/name: traefik
      ports:
        - port: http
```

Replace in the file:

| What | With |
| --- | --- |
| `modeler.example.com` (three times) | the modeler's address |
| `engines` | your engines. Their URLs must be `https`, also inside the cluster: usually the engine's own ingress |
| `tls.bundle`, `spring.ssl.bundle.pem`, the volume and mount `engine-ca` | nothing, if the engine's certificate comes from a public CA |
| `internal-proxies` | the addresses the ingress controller connects from, as narrow a range as it can have; the example's is the whole pod network of k3s, so there only the NetworkPolicy keeps other pods from forging the headers. Without the right range the modeler takes all users for one address and limits their logins together; see also *Client addresses* below |
| the NetworkPolicy's `namespaceSelector` and `podSelector` | those of your ingress controller; the example's are those of Traefik in k3s. It needs a network plugin that enforces policies. Policies add up: check that no other one admits more to the pod. The pod's own node can connect all the same |
| `ingressClassName` and the Ingress's annotations | what your ingress controller needs; in the example, Traefik takes requests at its HTTPS entry point only (`router.entrypoints`) and with TLS (`router.tls`). It must serve the modeler over HTTPS only, replace the `X-Forwarded-*` headers of clients, and let through request bodies as large as `max-upload-size` |
| `<registry-host>` and the image's tag | your registry and the version to run |

```shell
kubectl apply -f web-modeler.yaml
kubectl rollout status deployment/web-modeler
kubectl logs deployment/web-modeler          # says which engines are not used, and why
```

A secret of the configuration, such as the `client-secret` of a `bearer` engine, goes into a Secret:
write `client-secret: ${WEB_MODELER_CLIENT_SECRET}` and set that variable from the Secret
(`env`, `secretKeyRef`). After a change of the ConfigMap run
`kubectl rollout restart deployment/web-modeler`; it logs everybody out, but models open in browsers
stay.

The probes ask the modeler only, not the engines: a pod is ready also while an engine is down.

**Client addresses.** The modeler limits login attempts per client address, 20 a minute by default. If the load
balancer in front of the ingress controller replaces the clients' addresses, all users share that limit, and one
person with a wrong password can block the logins of all. A default k3s does so. There, keep the
addresses with this manifest, which k3s applies to its Traefik:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    service:
      spec:
        externalTrafficPolicy: Local
```

If the cluster has a `HelmChartConfig` for Traefik already, add the setting to its `valuesContent` instead: applying
this one would replace its other settings. It changes Traefik for the whole cluster, and only nodes that run
Traefik then take requests. It may not help where requests reach the nodes through NAT, such as with
`node-external-ip`; see
[k3s's ServiceLB](https://docs.k3s.io/networking/networking-services#service-load-balancer). Where the
addresses cannot be kept, raise `login.attempts-per-address`.

**More replicas** need sticky sessions by a cookie at the ingress, set in its own way: without them a
login fails at once. With Traefik it is the annotation
`traefik.ingress.kubernetes.io/service.sticky.cookie: "true"` on the Service. The replicas do not
share logins, so the users of a pod that ends log in again, and each replica limits login attempts for
itself. Also change the Deployment's `strategy` to `RollingUpdate`: `Recreate` stops all replicas at once
on every update. Add a replica to shorten an outage, or if one is not enough for your load.
