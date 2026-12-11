---

title: "Release Notes"
weight: 900
layout: "single"

menu:
  main:
    identifier: "release-notes"

---

The table below contains links to the release notes for all official versions of EximeeBPMS.

The **Community Edition (CE)** is distributed as open-source software. The **Enterprise Edition (EE)** provides additional enterprise features, long-term maintenance, and security patches on top of a CE minor baseline.

---

## All Releases

<style>
.rn-tabs{margin-top:16px}
.rn-tabbar{display:flex;gap:4px;background:rgba(120,125,255,.07);border:1px solid rgba(120,125,255,.25);border-radius:9px;padding:4px;max-width:420px}
.rn-tab{flex:1;appearance:none;border:none;background:transparent;padding:9px 16px;font-size:13.5px;font-weight:600;color:#5a5f78;border-radius:6px;cursor:pointer;transition:background .15s,color .15s}
.rn-tab:hover{color:#3f4260}
.rn-tab.on{background:#787DFF;color:#fff;box-shadow:0 1px 3px rgba(120,125,255,.4)}
.rn-panel{display:none;margin-top:16px}
.rn-panel.on{display:block}
.rn-panel table{width:100%;border-collapse:collapse}
.rn-panel th{text-align:left;font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:#7981a0;padding:8px 12px;border-bottom:2px solid rgba(120,125,255,.25)}
.rn-panel td{padding:9px 12px;border-bottom:1px solid rgba(120,125,255,.14);font-size:13.5px;vertical-align:top}
.rn-panel tr:last-child td{border-bottom:none}
.rn-panel tr:hover td{background:rgba(120,125,255,.05)}
.rn-panel td:first-child{font-variant-numeric:tabular-nums;white-space:nowrap}
</style>

<div class="rn-tabs">
  <div class="rn-tabbar" role="tablist">
    <button type="button" class="rn-tab on" data-rn-tab="oss" role="tab" aria-selected="true">Community Releases</button>
    <button type="button" class="rn-tab" data-rn-tab="ee" role="tab" aria-selected="false">Enterprise Releases</button>
  </div>

  <div class="rn-panel on" data-rn-panel="oss">
    <table>
      <thead><tr><th>Version</th><th>Release Date</th><th>Release Notes</th></tr></thead>
      <tbody>
        <tr><td>1.4.1</td><td>20.11.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4.0.md" >}}#141">EximeeBPMS 1.4.1</a></td></tr>
        <tr><td>1.4.0</td><td>15.09.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4.0.md" >}}">EximeeBPMS 1.4.0</a></td></tr>
        <tr><td>1.3.0</td><td>17.07.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.3.0.md" >}}">EximeeBPMS 1.3.0</a></td></tr>
        <tr><td>1.2.0</td><td>10.03.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2.0.md" >}}">EximeeBPMS 1.2.0</a></td></tr>
        <tr><td>1.1.2</td><td>25.10.2025</td><td><a href="{{< ref "/release-notes/release-notes-1.1.0.md" >}}#112">EximeeBPMS 1.1.2</a></td></tr>
        <tr><td>1.1.1</td><td>24.10.2025</td><td><a href="{{< ref "/release-notes/release-notes-1.1.0.md" >}}#111">EximeeBPMS 1.1.1</a></td></tr>
        <tr><td>1.1.0</td><td>19.10.2025</td><td><a href="{{< ref "/release-notes/release-notes-1.1.0.md" >}}">EximeeBPMS 1.1.0</a></td></tr>
        <tr><td>1.0.0</td><td>16.04.2025</td><td><a href="{{< ref "/release-notes/release-notes-1.0.0.md" >}}">EximeeBPMS 1.0.0</a></td></tr>
      </tbody>
    </table>
  </div>

  <div class="rn-panel" data-rn-panel="ee">
    <table>
      <thead><tr><th>Version</th><th>Release Date</th><th>Release Notes</th></tr></thead>
      <tbody>
        <tr><td>1.4.5-ee</td><td>11.12.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4-ee.md" >}}#145-ee">EximeeBPMS 1.4.5-ee</a></td></tr>
        <tr><td>1.4.4-ee</td><td>23.11.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4-ee.md" >}}#144-ee">EximeeBPMS 1.4.4-ee</a></td></tr>
        <tr><td>1.4.3-ee</td><td>06.11.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4-ee.md" >}}#143-ee">EximeeBPMS 1.4.3-ee</a></td></tr>
        <tr><td>1.4.2-ee</td><td>05.10.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4-ee.md" >}}#142-ee">EximeeBPMS 1.4.2-ee</a></td></tr>
        <tr><td>1.4.1-ee</td><td>24.09.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.4-ee.md" >}}#141-ee">EximeeBPMS 1.4.1-ee</a></td></tr>
        <tr><td>1.3.3-ee</td><td>10.09.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.3-ee.md" >}}#133-ee">EximeeBPMS 1.3.3-ee</a></td></tr>
        <tr><td>1.3.2-ee</td><td>11.08.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.3-ee.md" >}}#132-ee">EximeeBPMS 1.3.2-ee</a></td></tr>
        <tr><td>1.3.1-ee</td><td>29.07.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.3-ee.md" >}}#131-ee">EximeeBPMS 1.3.1-ee</a></td></tr>
        <tr><td>1.2.19-ee</td><td>15.07.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-19-ee">EximeeBPMS 1.2.19-ee</a></td></tr>
        <tr><td>1.2.18-ee</td><td>16.06.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-18-ee">EximeeBPMS 1.2.18-ee</a></td></tr>
        <tr><td>1.2.17-ee</td><td>03.06.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-17-ee">EximeeBPMS 1.2.17-ee</a></td></tr>
        <tr><td>1.2.16-ee</td><td>02.06.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-16-ee">EximeeBPMS 1.2.16-ee</a></td></tr>
        <tr><td>1.2.15-ee</td><td>22.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-15-ee">EximeeBPMS 1.2.15-ee</a></td></tr>
        <tr><td>1.2.14-ee</td><td>22.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-14-ee">EximeeBPMS 1.2.14-ee</a></td></tr>
        <tr><td>1.2.13-ee</td><td>21.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-13-ee">EximeeBPMS 1.2.13-ee</a></td></tr>
        <tr><td>1.2.12-ee</td><td>13.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.12-ee</a></td></tr>
        <tr><td>1.2.11-ee</td><td>13.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.11-ee</a></td></tr>
        <tr><td>1.2.10-ee</td><td>13.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.10-ee</a></td></tr>
        <tr><td>1.2.9-ee</td><td>13.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.9-ee</a></td></tr>
        <tr><td>1.2.8-ee</td><td>12.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.8-ee</a></td></tr>
        <tr><td>1.2.7-ee</td><td>12.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.7-ee</a></td></tr>
        <tr><td>1.2.6-ee</td><td>12.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.6-ee</a></td></tr>
        <tr><td>1.2.5-ee</td><td>12.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.5-ee</a></td></tr>
        <tr><td>1.2.4-ee</td><td>12.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.4-ee</a></td></tr>
        <tr><td>1.2.3-ee</td><td>11.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.3-ee</a></td></tr>
        <tr><td>1.2.2-ep</td><td>11.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.2-ep</a></td></tr>
        <tr><td>1.2.1-ep</td><td>08.05.2026</td><td><a href="{{< ref "/release-notes/release-notes-1.2-ee.md" >}}#infrastructure-releases">EximeeBPMS 1.2.1-ep</a></td></tr>
      </tbody>
    </table>
  </div>
</div>

<script>
(function(){
  document.querySelectorAll('.rn-tabs').forEach(function(wrap){
    var tabs = wrap.querySelectorAll('[data-rn-tab]');
    tabs.forEach(function(tab){
      tab.addEventListener('click', function(){
        var target = tab.getAttribute('data-rn-tab');
        tabs.forEach(function(t){
          var active = t === tab;
          t.classList.toggle('on', active);
          t.setAttribute('aria-selected', active ? 'true' : 'false');
        });
        wrap.querySelectorAll('[data-rn-panel]').forEach(function(panel){
          panel.classList.toggle('on', panel.getAttribute('data-rn-panel') === target);
        });
      });
    });
  });
})();
</script>
