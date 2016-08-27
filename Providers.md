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