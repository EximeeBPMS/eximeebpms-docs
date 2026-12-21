---

title: 'REST API specification'
description: "Links to the REST API references for the Enterprise Edition, which marks its Enterprise-only endpoints, and for the Community Edition."
weight: 20

menu:
  main:
    name: "Specification ↗"
    identifier: "rest-api-spec"
    parent: "rest-api"

---

* [EximeeBPMS Enterprise Edition REST API Reference](/rest/{{< minor-version >}}-ee/): the endpoints that only the
  Enterprise Edition provides are marked *Enterprise Edition*.
* [EximeeBPMS Community Edition REST API Reference](/rest/{{< minor-version >}}/)

## Enterprise Edition: business key conflicts

In the next Enterprise release, the optional [Business Key Uniqueness plugin]({{< ref "/user-guide/process-engine/business-key-uniqueness.md" >}}) returns `409 Conflict` for synchronous refusals. The JSON error message contains `businessKeyAlreadyExists`. This applies to process start and start forms, synchronous restart, message correlation, conditional start and synchronous work triggered by task completion, external-task completion, instance modification (also `POST /modification/execute`) or job execution (`POST /job/{id}/execute`). Asynchronous work reports failure through jobs and incidents.
