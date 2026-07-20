*squeekboard-overlay*
========================================

*Squeekboard-overlay* is a fork of GNOME's *squeekboard* with the exclusive-zone (auto-squish) behavior disabled, to fix a compatibility bug with CODESYS WebVisu HMI pages in a touchscreen kiosk.

The original *squeekboard* is located at https://gitlab.gnome.org/World/Phosh/squeekboard

Features
--------

### The Problem

CODESYS WebVisu, a non-modifiable HTML, has a bug that appears when utilizing an on-screen-keyboard (OSK) that utilizes exclusivity zones. When the keyboard appears, WebVisu scales properly, however when the keyboard hides, WebVisu does not reset, rendering the webpage unusable. 

By removing the exclusivity zones entirely from *squeekboard,* the keyboard becomes a docked overlay. It may cover up the text input, but since this is meant for HMI applications, the text boxes can simply be placed in a readable location during programming. 

### What was Modified

- layersurface.c
    - where phosh_layer_surface_set_exclusive_zone is defined, the "zone" parameter is hardcoded to a -1, effectively disabling the exclusivity height, or squish, value. 
- panel.c
    - where phosh_layer_surface_set_exclusive_zone gets called inside panel_manager_resize, the height value is hardcoded to -1

### Dependencies

See `.gitlab-ci.yml` or run `apt-get build-dep .`

### Build from git repo

```sh
$ git clone https://gitlab.gnome.org/World/Phosh/squeekboard.git
$ cd squeekboard
$ mkdir _build
$ meson setup _build/
$ cd _build
$ ninja
```

To run tests use `ninja test`. To install squeekboard run `ninja install`.

Running
-------

```sh
$ cd ../build/
$ src/squeekboard
```

If no compatible Wayland compositor is running yet, you can use Phoc (after installing it):

```sh
$ phoc --exec 'src/squeekboard'
```

Squeekboard's panel will appear whenever a compatible application requests an input method. Click a text field in any GTK application, like `python3 ./tools/entry.py`.

Squeekboard honors the gnome "screen-keyboard-enabled" setting. Either enable this through gnome-settings under accessibility or run:

```sh
$ gsettings set org.gnome.desktop.a11y.applications screen-keyboard-enabled true
```

Alternatively, force panel visibility manually with:

```sh
$ busctl call --user sm.puri.OSK0 /sm/puri/OSK0 sm.puri.OSK0 SetVisible b true
```

or by using the environment-variable `SQUEEKBOARD_DEBUG=force_show`.

### What the compositor has to support

A compatible compositor has to support the protocols:

- layer-shell
- virtual-keyboard-v1

It's strongly recommended to support:

- input-method-v2

Settings
--------

You can change the height of the panel for the keyboard with:

```sh
$ gsettings set sm.puri.Squeekboard scale-in-horizontal-screen-orientation 1.0
$ gsettings set sm.puri.Squeekboard scale-in-vertical-screen-orientation 1.0
```
and wether or not layouts will stretch to fit the panel with:

```sh
$ gsettings set sm.puri.Squeekboard layout-shape-changes-to-fit-panel true
$ gsettings set sm.puri.Squeekboard layout-shape-changes-to-fit-panel false
```

Note: If the keyboard is open when the settings are changed, the changes will not be visible until the keyboard is opened again, or the layout is changed.
While using Phosh, you can long-click/long-tap the home-bar at the bottom, to open and close the keyboard.

To reset the settings to the default, you can use:

```sh
$ gsettings reset-recursively sm.puri.Squeekboard
```

Developing
----------

See [`doc/hacking.md`](doc/hacking.md) for this copy, or the [official documentation](https://world.pages.gitlab.gnome.org/Phosh/squeekboard) for the current release.
