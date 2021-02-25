<p align="center"><img src="https://github.com/cronyxllc/DeveloperConsole/blob/main/docs/images/Git_logo.PNG" alt="Git Logo" height="100px"/></p>

<div>
<p>
Using the <a href="https://docs.unity3d.com/Manual/upm-ui.html">Unity Package Manager</a>, packages can be installed using the package's git URL. There are (currently) a few downsides to using this approach:
</p>
<ul>
<li><b>No version control.</b> In order to update the package, you will have to do so manually (see below).</li>
<li><b>Requires Git.</b> You and your collaborators will need to have installed the Git CLI in order to download the package.</li>
</ul>
<p>
Nonetheless, this approach is provided for convenience sake. If you decide to install the DeveloperConsole like this, keep in mind the points above.
</p>
</div>

## Prerequisites

1. Unity `2019.3` or greater.
2. <img src="https://github.com/cronyxllc/DeveloperConsole/blob/main/docs/images/Git_logo_64.PNG" height=16px/> Git. To download git, see [this page](https://git-scm.com/downloads).

## Installation

### Using Package Manager Window

Open the package manager window by going to <kbd>Window > Package Manager</kbd>. Click the ➕ icon in the top left corner of the window and choose `Add package from git URL...`:

<img src="https://github.com/cronyxllc/DeveloperConsole/blob/main/docs/images/Install_UPMGit_URL.PNG" height=225px/>

To install the latest released version of the package, paste the following URL into the input field:

```
https://github.com/cronyxllc/DeveloperConsole.git#upm
```

To use any other version of the package, replace `upm` in the above URL with your desired version number, e.g.:

```
https://github.com/cronyxllc/DeveloperConsole.git#v1.0.0
```

For a list of all version numbers, see [the list of Git tags for this repository](https://github.com/cronyxllc/DeveloperConsole/tags).

### Using `manifest.json`

Open your project's `manifest.json` file. This should be located at `[UNITY PROJECT DIR]/Packages/manifest.json`.  Add a dependency for this package inside `manifest.json` like so:

```json
{
    "dependencies": {
        "com.cronyx.console": "https://github.com/cronyxllc/DeveloperConsole.git#upm"

        // ... other packages ...
    }
}
```

This will install the latest released version of the package. To use a different version, replace `upm` in the above git URL with your desired version number, e.g.:

```json
{
    "dependencies": {
        "com.cronyx.console": "https://github.com/cronyxllc/DeveloperConsole.git#v1.0.0"

        // ... other packages ...
    }
}
```

For a list of all version numbers, see [the list of Git tags for this repository](https://github.com/cronyxllc/DeveloperConsole/tags).

## Updating

### Using Package Manager Window

Open the Package Manager Window (<kbd>Window > Package Manager</kbd>) and follow the same [installation instructions](#installation) using the Package Manager for a new version's git URL.

### Using `manifest.json`

To update the package when using git URLs, first open your project's `manifest.json` file located at `[UNITY PROJECT DIR]/Packages/manifest.json`. Update the version number of the package to one of the URLs specified in the [Installation](#installation) section above, and finally remove the package lock inside `manifest.json` to force Unity to re-download the package:

```diff
@@ Packages/manifest.json @@
{
    "dependencies": {
-        "com.cronyx.console": "https://github.com/cronyxllc/DeveloperConsole.git#v1.0.0",
+        "com.cronyx.console": "https://github.com/cronyxllc/DeveloperConsole.git#v1.1.0",

         // ... other packages ...
    },
    "lock": {
-        "com.cronyx.console": {
-            "revision": "v1.0.0",
-            "hash": "d276148f4003d2e816c1ad6c40f67f611de7f0e3"
-        }
    }
}
```
