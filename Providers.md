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

1. Create a new _Python_ in the directory showed by the table named `name.py` where the _name_ is the provider name in _lowercase_.
1. Import the libraries as needed (_try to not use any external dependency_), you may use:
 * `requests` to do _HTTP(S)_ requests.
 * `pyquery` to parse _(X)HTML_ responses.
 * `netaddr` to parse and manipulate _BSSID_'s.
1. Create a class named `ProviderName` where the _Name_ is the provider name in _StudlyCaps_ subclassing the class showed by the table.
1. Implement the function showed by the table.

 i. Create a new var to store the `ProviderResults` (_if it is not a online queryable provider_)

 ii. For each result fetched create a new `ProviderResult` using the following constructor:
  ```python
    def __init__(self, starting_mac: str, tools=None, pins=None)
  ```
     where:
     * `starting_mac`: the first 6 hex digits (_case insensitive_) of the mac (_without separator_).
     * `tools`: list of strings of the tools identifiers (_see [`tools/list.py`](/luskaner/wps-dict/blob/master/wps_dict/wps_dict/tools/list.py) for the possible values_ that are the dict keys).
     * `pins`: list of strings of 8 digit pins (_whether the checksum is valid does not matter_).

   and add it to the `ProviderResults` (_if it is not a online queryable provider_) using the following method:
  ```python
     def add(self, provider_result: ProviderResult) -> None
  ```

 iii. Return `ProviderResults` or `ProviderResult` where appropriate.
1. Add a dictionary key to the `list.py` file in the subfolder shown by the table, where the key is the provider's name and the value is `name.ProviderName` where the name is _obviously_ the provider's name.

## Cheatsheet table

<table>
    <thead>
        <tr>
            <td><b>Type</b></td>
            <td><b>Directory</b></td>
            <td><b>Base class</b></td>
            <td><b>Function signature</b></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Offline</td>
            <td><i>offline</i></td>
            <td rowspan="2"><code>DumpProviderBase</code><br/>(<i>core/base.py</i>)</td>
            <td rowspan="2"><code>def load_all() -> ProviderResults</code></td>
        </tr>
        <tr>
            <td>Online<br/>(<i>downloadable</i>)</td>            
            <td><i>online/<br/>downloadable</i></td>
        </tr>
        <tr>
            <td>Online<br/>(<i>queryable</i>)</td>
            <td><i>online/<br/>queryable</i></td>
            <td><code>OnlineQueryableProviderBase</code><br/>(<i>online/queryable/core/base.py</i>)</td>
            <td><code>def load(mac: EUI) -> ProviderResult</code></td>
        </tr>
    </tbody>
</table>

## Sample provider

_builtin_ provider located in `offline/builtin.py`:

```python
from ..core.base import DumpProviderBase
from ...providers.core.results import ProviderResult, ProviderResults

class ProviderBuiltin(DumpProviderBase):
    @staticmethod
    def load_all() -> ProviderResults:
        results = ProviderResults()
        results.add(ProviderResult('123456', pins=['12345678']))
        return results
```

## Provider list

Provider listing (_in this case the offline ones_) located in `offline/list.py`:

```python
from . import *

offline_providers = {
    'builtin': builtin.ProviderBuiltin,
}
```