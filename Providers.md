# Introduction

Providers suggest to the system how to proceed depending on the _OUI_ (vendor part of the _BSSID_) of the _AP_ in two ways:
* **Possible _WPS_ pins**.
* **Possible tools** that can generate the _WPS_ pins.

## Types

* **Offline**: no internet is required, the whole database is directly builtin in the class file.
* **Online**: internet is required
 * **_Queryable_**: a single OUI is checked at a time when the `generate` action is executed.
 * **_Downloadable_**: the whole database is downloaded when the `update_db` action is executed.

# Creating a new provider

<table>
    <thead>
        <tr>
            <td><b>Type</b></td>
            <td><b>Directory</b></td>
            <td><b>Class name</b></td>
            <td><b>Base class</b></td>
            <td><b>Function signature</b></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Offline</td>
            <td><i>offline</i></td>
            <td><code>OfflineProvider<i>Name</i></code></td>
            <td rowspan="2"><code>DumpProviderBase</code><br/>(<i>core/base.py</i>)</td>
            <td rowspan="2"><code>def load_all() -> ProviderResults</code></td>
        </tr>
        <tr>
            <td>Online<br/>(<i>downloadable</i>)</td>            
            <td><i>online/<br/>downloadable</i></td>
            <td><code>OnlineDownloadableProvider<i>Name</i></code></td>
        </tr>
        <tr>
            <td>Online<br/>(<i>queryable</i>)</td>
            <td><i>online/<br/>queryable</i></td>
            <td><code>OnlineQueryableProvider<i>Name</i></code></td>
            <td><code>OnlineQueryableProviderBase</code><br/>(<i>online/queryable/core/base.py</i>)</td>
            <td><code>def load(mac: EUI) -> ProviderResult</code></td>
        </tr>
    </tbody>
</table>