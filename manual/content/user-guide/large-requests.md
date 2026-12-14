---

title: 'Large Requests'
description: "Logging of HTTP requests with a large body and an optional maximum request size, for the REST API and the web applications in every distribution."
weight: 205

menu:
  main:
    identifier: "user-guide-large-requests"
    parent: "user-guide"

---

{{< note title="Enterprise Edition only" class="warning" >}}
Logging of large requests and the maximum request size are available in Enterprise Edition 1.4.5-ee and later.
{{< /note >}}

A single request with a very large body, such as process variables carrying documents encoded in base64, can make the engine run out of memory: the body is read and turned into objects several times its size. EximeeBPMS logs every request whose body reaches a threshold, so that such a request can be found in the log, and can reject requests declaring a larger body than a maximum size. The threshold applies to the declared `Content-Length` or, without one, to the bytes read through the request's input stream until the request completes.

This applies to the REST API and the web applications, including their own API, in every distribution: EximeeBPMS Run, Spring Boot, Tomcat and WildFly. The body is never buffered, only counted: the bytes the application reads through the request's input stream, as the REST API does with the bodies it takes, are counted. The filter never changes how a request is handled, so a body the server reads past that stream can go uncounted, depending on the server: through the request's reader, after an asynchronous dispatch of the request, or parsed by the server itself, such as form parameters or multipart parts read with `getParameter` or `getParts` (the web applications' login form, for example). Such a request is still logged and limited by its declared `Content-Length`; without one, it is not logged.

# Logging

Logging is on by default, with a threshold of 1 MB. The first warning is written:

* before the body is read, when the declared `Content-Length` reaches the threshold, so the entry is written even if handling the request exhausts the heap;
* without a declared length (chunked transfer encoding), when the bytes read or skipped through the request stream reach the threshold; the application may already be processing the body by then. A `GET`, `HEAD`, `OPTIONS` or `TRACE` request without a declared length is not counted, as the REST API and the web applications do not read its body; in a Spring Boot application this also applies to the application's own endpoints.

A second warning follows when handling ends, with the response status (or the type of the exception that ended it), the duration and the number of bytes read. The status is the one when the request leaves the filter, or, for a request handled asynchronously, when the server reports it complete; the client can receive a different one when something sets it later, such as an error page or, after another asynchronous dispatch, the application:

```
WARN  ENGINE-REST-REQ001 Large request: POST /engine-rest/external-task/aBc1/complete, 52428800 bytes (Content-Length), at or above the threshold of 1048576 bytes; user worker-1 (Basic, not yet verified), from 10.0.0.5, User-Agent 'Apache-HttpClient/5.5', thread http-nio-8080-exec-7
WARN  ENGINE-REST-REQ002 Large request finished: POST /engine-rest/external-task/aBc1/complete, status 204 after 8412 ms, 52428800 bytes of the body read
```

Both entries name the method and path (without the query string and path parameters such as `;jsessionid=`). The first one, and the rejection entry described below, also name the remote address, the `User-Agent` header, the thread and the user as far as it is known before authentication: an already authenticated principal, a web application login, or the user name of a well-formed HTTP Basic `Authorization` header, marked as not yet verified; the response status in the second entry shows whether authentication accepted it. Passwords and bodies are never logged. The entries use the logger `org.eximeebpms.bpm.engine.rest.request`.

# Maximum Request Size

Optionally, a request declaring a larger body than the maximum size is rejected with status `413 Payload Too Large` before its body is read, and logged as `ENGINE-REST-REQ003`. There is no maximum by default.

The maximum applies to requests with a `Content-Length` only; requests without one (chunked) are not limited. On Tomcat, the server discards at most `maxSwallowSize` (2 MB by default) of a body nobody reads and then closes the connection, so a client that is still sending may see the connection reset instead of the `413` response.

The `413` response skips the filters after this one, so it carries none of the headers they add, such as CORS headers: a browser calling the REST API from another origin may report a CORS error instead of the `413`. It also carries none of the [HTTP security headers]({{< ref "/webapps/shared-options/header-security.md" >}}); the `413` response is plain text.

# Configuration

<table class="table desc-table">
  <tr>
      <th>Setting</th>
      <th>Description</th>
      <th>Default value</th>
  </tr>
  <tr>
      <td><code>log-enabled</code></td>
      <td>Logs requests whose body reaches the threshold.</td>
      <td><code>true</code></td>
  </tr>
  <tr>
      <td><code>log-threshold</code></td>
      <td>Body size from which a request is logged: a number of bytes, or a number followed by <code>KB</code>, <code>MB</code> or <code>GB</code>, for example <code>512KB</code>. Must be positive.</td>
      <td><code>1MB</code></td>
  </tr>
  <tr>
      <td><code>max-size</code></td>
      <td>Largest declared <code>Content-Length</code> that is accepted; a larger request is rejected with <code>413</code>. Same format, must be positive when set.</td>
      <td>no maximum</td>
  </tr>
</table>

An invalid setting stops the application or web application from starting: in a `web.xml`, a non-positive or invalid size (`ENGINE-REST-REQ004`) or a `log-enabled` other than `true` or `false` (`ENGINE-REST-REQ005`); in EximeeBPMS Run and Spring Boot, a value Spring cannot bind fails with Spring's own error, and a non-positive size with `ENGINE-REST-REQ004`. A `web.xml` checks the threshold even while logging is disabled; EximeeBPMS Run and Spring Boot still bind it then, but do not check that it is positive.

## EximeeBPMS Run and Spring Boot

Set the properties under `eximeebpms.bpm.large-request`, in the configuration file of EximeeBPMS Run or in the `application.yaml` of a Spring Boot application:

```yaml
eximeebpms.bpm:
  large-request:
    log-enabled: true
    log-threshold: 1MB
    max-size: 20MB
```

The application has one filter for the REST API and the web applications, registered on every path (`/*`). It therefore also covers the application's own endpoints, such as its controllers and Spring Boot Actuator: their large requests are logged, and `max-size` rejects their requests too, so set it above the largest body any endpoint of the application accepts.

## Tomcat and WildFly

The REST API web application (`engine-rest`) and the web applications (Cockpit, Tasklist and Admin) each declare the filter as the first filter of their `WEB-INF/web.xml`, with the settings as init-parameters, commented out with their default values. Each web application has its own filter and settings; to change them, edit its `web.xml`:

```xml
<filter>
  <filter-name>eximeebpms-large-request</filter-name>
  <filter-class>org.eximeebpms.bpm.engine.rest.filter.LargeRequestFilter</filter-class>
  <async-supported>true</async-supported>
  <init-param>
    <param-name>max-size</param-name>
    <param-value>20MB</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>eximeebpms-large-request</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

The web applications use `org.eximeebpms.bpm.webapp.impl.filter.WebappLargeRequestFilter`, which also names the user of a web application login. Keep the filter first, so that it sees requests that other filters reject.
