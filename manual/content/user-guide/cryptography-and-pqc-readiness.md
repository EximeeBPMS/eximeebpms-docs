---

title: 'Cryptography and Post-Quantum Readiness'
description: "Where cryptography is used around an EximeeBPMS installation, which parts the product and the deployment are responsible for, and how to verify post-quantum (hybrid) TLS key exchange."
weight: 215

menu:
  main:
    identifier: "user-guide-cryptography-pqc"
    parent: "user-guide"

---

This page helps you assess an EximeeBPMS installation's readiness for post-quantum cryptography (PQC).
It complements the [Security Instructions]({{< ref "/user-guide/security.md" >}}).

It describes the cryptography used by the product and the connections around it, and shows how to
verify the outcome in your deployment. It does not certify any installation and is not a claim of
CNSA 2.0 or any other compliance. Most of the cryptography that matters for PQC, in particular TLS
key exchange on external connections, is determined by the Java runtime, the infrastructure and the
integrated systems. EximeeBPMS does not select TLS protocol versions or key-exchange groups.

# What post-quantum readiness covers

Two concerns migrate separately:

* **Key exchange** protects the confidentiality of traffic. An attacker can record encrypted traffic
  today and decrypt it once a capable quantum computer exists ("harvest now, decrypt later"). Hybrid
  key exchange such as `X25519MLKEM768` combines classical ECDHE with ML-KEM to counter this. Both
  peers must support and negotiate it.
* **Authentication and signatures** cover TLS certificates, token signatures (for example JWTs from
  an identity provider) and software release signatures. Current certificates and signatures are
  classical, such as RSA or ECDSA. Hybrid TLS key exchange does not change them, and their migration
  depends on certificate authorities, identity providers and verification tooling.

TLS 1.3 alone does not imply post-quantum protection. Larger RSA keys or stronger hash functions do not
make public-key cryptography quantum-resistant either. Prioritize connections that carry data which must
stay confidential long into the future.

# Responsibilities

| Area | Product (EximeeBPMS) | Deployment (operator) |
| --- | --- | --- |
| TLS on the ingress or reverse proxy | Kubernetes deployment selects a certificate Secret; an example ingress TLS profile is provided | Controller, TLS library, protocol versions, key-exchange groups, certificates |
| TLS terminated in Run or an application server | Run accepts a keystore and Spring Boot SSL settings | JVM vendor and patch level, keystore, certificates, explicit group lists |
| Outgoing connections (database, LDAP, identity provider, REST/MCP/LLM services) | Uses the Java runtime's TLS stack (JSSE) or the configured client library | Drivers, truststores, server-side TLS settings, the remote system's capabilities |
| Certificates and token signatures | Verifies what the configured trust stores and libraries accept | Certificate authorities, identity provider signing keys and algorithms |
| Software signatures | Community Maven artifacts, images and the Helm chart are signed (see [Release and image signatures](#release-and-image-signatures)) | Verifies signatures before deployment |
| Stored passwords | Hashes passwords of internally managed users with salted SHA-512 by default (see [Password Hashing]({{< ref "/user-guide/process-engine/password-hashing.md" >}})) | Protects the database and its backups |

# Inventory the connections

Check each TLS connection separately, because each is negotiated independently:

1. Browser or REST client to the ingress or reverse proxy.
2. Ingress or reverse proxy to the application. In the Kubernetes deployment this hop uses plain HTTP by default.
3. Application to the database, LDAP, identity provider and external services called from processes or connectors.

Record the following for each connection: the termination point, the TLS version, the negotiated key-exchange
group, and the certificate signature algorithm. Also record the runtime or image digest and who owns the
configuration. Configuring hybrid TLS on the ingress protects only the connections that the ingress terminates.

# TLS key exchange

## Ingress

On Kubernetes, `ingress.tls` selects the certificate. Protocol versions and key-exchange groups are
configured on the ingress controller. See [TLS at the ingress]({{< ref "/installation/kubernetes.md" >}}#tls-at-the-ingress)
for an example profile that offers `X25519MLKEM768` with a classical fallback.

## Java runtime

TLS terminated in Run, and outgoing connections that use JSSE, depend on the exact JVM vendor, patch level,
security provider and client configuration. The Java major version alone is not a reliable indicator,
because vendors backport features. The ML-KEM Java API being available does not by itself mean that TLS
can negotiate a hybrid group. See the [Java cryptographic roadmap](https://www.java.com/en/configure_crypto.html).

Observations on 4 December 2026, against a test server offering `X25519MLKEM768`, `X25519` and `secp384r1`:

| Image | Java runtime | Negotiated group |
| --- | --- | --- |
| Enterprise Run `1.4.4-ee` | Alpine OpenJDK `25.0.5.1+2-alpine-r0` | `X25519MLKEM768` |
| Community Run `1.4.1` | Alpine OpenJDK `21.0.13.1+2-alpine-r0` | `x25519` (classical) |

These results apply only to the tested image builds. They do not guarantee the result for every
deployment, rebuilt image tag or JDK. Custom SSL contexts, security properties and remote servers can
change the outcome.

## Verifying the negotiated group

1. Record the deployed image digest and the output of `java -version`.
2. Test with the actual client and server, or a faithful copy of them. A ClientHello offering a hybrid
   group is not enough; the server's choice determines the outcome.
3. For JSSE, enable handshake diagnostics in a controlled test (`-Djavax.net.debug=ssl:handshake`), then
   check the selected `key_share` in the consumed `ServerHello`. These logs can contain sensitive data.
   Disable them after testing.
4. For an ingress, use a client that supports hybrid groups, for example OpenSSL 3.5+ `s_client` with
   `-groups X25519MLKEM768`, with certificate and hostname verification enabled. This shows whether the
   server accepts the hybrid group. Repeat with a classical group and with the client's default offer
   to see what is negotiated in practice. See [TLS at the ingress]({{< ref "/installation/kubernetes.md" >}}#tls-at-the-ingress).
5. Repeat after runtime, provider or ingress controller upgrades, and after changes to explicit group lists.

Keep certificate and hostname verification enabled.

# Certificates and trust

* The keystore bundled with Run (`keystore.p12`) holds a demonstration self-signed RSA certificate for
  `localhost`. Its private key and passwords are public. Run's `production.yml` enables HTTPS on port
  8443 with this keystore by default. Before production use, replace the key, certificate and passwords,
  or terminate TLS elsewhere and remove the setting. See
  [HTTPS configuration in Run]({{< ref "/user-guide/eximeebpms-bpm-run.md" >}}#https).
* For LDAP over SSL, keep `acceptUntrustedCertificates` set to `false` and add the LDAP server's
  certificate chain to the truststore instead. When enabled, the option installs a trust-all SSL
  context as the JVM-wide default. It can therefore also disable certificate verification for other
  clients that use the default context, not only for LDAP.

# Release and image signatures

Signatures on released artifacts are classical. Verify them before deployment, and keep their migration
separate from TLS:

* Community Maven artifacts published to Maven Central are signed with OpenPGP keys.
* Community images and the Helm chart are signed keylessly with cosign. See
  [Supply chain]({{< ref "/installation/kubernetes.md" >}}#supply-chain) for verification commands.
* For Enterprise artifacts and images, ask EximeeBPMS support which signatures are provided and how to verify them.

# HTTP security headers

Run's production configuration enables HSTS (`eximeebpms.bpm.webapp.header-security.hsts-disabled: false`)
and secure session cookies (`server.servlet.session.cookie.secure: true`). HSTS makes browsers use
HTTPS. It does not select TLS groups. When TLS ends at a proxy, verify HSTS on the public HTTPS
response and configure proxy trust explicitly. The CSRF cookie's `Secure` flag is configured
separately from the session cookie. See [HTTP Header Security in Webapps]({{< ref "/user-guide/security.md" >}}#http-header-security-in-webapps).

# Checklist

* List every TLS connection and its termination point.
* Classify the data each connection carries by how long it must stay confidential.
* Verify the negotiated key-exchange group on each connection with the deployed components.
* Record runtime and image digests, and repeat the check after upgrades.
* Inventory certificate, token and release signature algorithms separately from key exchange.
* Replace demonstration keystores and avoid trust-all options.
* Agree migration priorities and dates with your security team and the owners of integrated systems.
