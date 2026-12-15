# vtds-platform-ubuntu

An Ubuntu Linux Virtual Blade-based vTDS Platform Layer Implementation.

## Description

This Platform Layer Implementation provides the code and
[base configuration](https://github.com/Cray-HPE/vtds-platform-ubuntu/blob/main/vtds_platform_ubuntu/private/config/config.yaml)
to configure a set of Ubuntu Linux-based Virtual Blades for use under
vTDS. For more information about configuring this Layer Implementation
see the annotated base configuration linked above.

A brief introduction to vTDS can be found in the [vTDS Core Project
Repository](https://github.com/Cray-HPE/vtds-core/blob/main/README.md).

## What the Platform Layer Does

The Platform Layer prepares Virtual Blades (provided by the Provider
Layer) to host a Cluster Layer. The base configuration is apt-based, so
this implementation only supports Ubuntu Linux Virtual Blades. It:

- Installs Linux packages on Virtual Blades, grouped into named
  categories. The base configuration defines:
  - `node_virtualization`: the libvirt / QEMU / KVM packages needed to
    run Virtual Nodes (for example `qemu-kvm`, `libvirt-daemon-system`
    and `virtinst`), and enables the `libvirtd` service.
  - `sushy_emulator_support`: packages supporting the Sushy Tools
    Redfish emulator: `libvirt-dev`, `apache2-utils` (for `htpasswd`)
    and `nginx`. `nginx` is installed but left disabled until an
    Application Layer configures it.
- Creates a shared Python virtual environment on each Virtual Blade
  (default `/root/blade-venv`, set by `blade_venv_path`) and installs
  Python modules into it: `sushy-tools`, `libvirt-python` and `pyyaml`.
  Other layers find the environment through the Platform API methods
  `get_blade_venv_path()` and `get_blade_python_executable()`.

Each package category has a `blade_classes` setting (all Virtual Blades
when `null`, none when empty, otherwise only the listed Blade classes)
so additional packages can be limited to the blades that need them.
Each Python module can be left out of the installation by overriding
its `delete` setting with `true`.

### Sushy Tools Fork

The Sushy Tools Redfish emulator is not installed from PyPI. It is
installed from a fork of the upstream
[openstack/sushy-tools](https://opendev.org/openstack/sushy-tools)
project, found at
[Cray-HPE/sushy-tools-vshasta-v3](https://github.com/Cray-HPE/sushy-tools-vshasta-v3),
using the
[`With-Libvirt-By-Name`](https://github.com/Cray-HPE/sushy-tools-vshasta-v3/tree/With-Libvirt-By-Name)
branch. The fork allows managed hosts in the Redfish instance to be
addressed by virtual machine (libvirt domain) name as well as by
UUID. The source is configured under `platform.modules` in the base
configuration and can be changed with a configuration overlay.

NOTE: that module's key in the base configuration is spelled
`sushi-tools`. Use that spelling when overriding it in an overlay.

## Using the Platform Layer Implementation

To use this Platform Layer Implementation, set the Platform Layer in
your core configuration to pull in `vtds-platform-ubuntu`. Here is the
form of the configuration for pulling it from PyPI:

```
    platform:
      package: vtds-platform-ubuntu
      module: vtds_platform_ubuntu
      source_type: pypi
      metadata:
        version: null
```

and from GitHub:

```
    platform:
      package: vtds-platform-ubuntu
      module: vtds_platform_ubuntu
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-platform-ubuntu.git"
        version: null
```

A `null` version selects the latest release (PyPI) or the `main` branch
(GitHub). The canned core configurations in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs) already include
this Layer Implementation, so you usually only need to override settings
in it. Instructions for building a vTDS can be found in the
[vTDS Core Getting Started guide](https://github.com/Cray-HPE/vtds-core/blob/main/README.md#getting-started-with-vtds).
