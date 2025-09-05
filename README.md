# gedit-plugin-git

gedit-plugin-git is a fork from
[gedit-plugins](https://gitlab.gnome.org/World/gedit/gedit-plugins) to maintain
the Git plugin.

The plugin was removed from gedit-plugins in
[this commit](https://gitlab.gnome.org/World/gedit/gedit-plugins/-/commit/5f46002ae6200d9031952529eacbd13061d036ea).

The original README.md is [OLD_README.md](./OLD_README.md).

## Installation

### Method 1

Copy files from `plugins/git`. In this repo the files should look like:
```
plugins/git
|-- gedit-git.metainfo.xml.in
|-- git
|   |-- __init__.py
|   |-- appactivatable.py
|   |-- debug.py
|   |-- diffrenderer.py
|   |-- viewactivatable.py
|   |-- windowactivatable.py
|   `-- workerthread.py
|-- git.plugin.desktop.in.in
`-- meson.build
```

Copy the files to Gedit plugins directory. This is `/usr/share/gedit/plugins/`
for system or `~/.local/share/gedit/plugins` for user. Rename
`git.plugin.desktop.in.in` to `git.plugin`. The directory should look like
```
.../share/gedit/plugins
|-- git
|   |-- __init__.py
|   |-- appactivatable.py
|   |-- debug.py
|   |-- diffrenderer.py
|   |-- viewactivatable.py
|   |-- windowactivatable.py
|   `-- workerthread.py
`-- git.plugin
```

### Method 2

Follow the approach in
[gedit-plugins](https://gitlab.gnome.org/World/gedit/gedit-plugins).

This method is not tested. It may or may not succeed.

