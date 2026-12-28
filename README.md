# ev3dev-rtl8821cu

Instructions and a build script for getting the RTL8821CU Wi-Fi chip working on LEGO MINDSTORMS EV3 devices running [ev3dev](https://www.ev3dev.org/) (the `ev3dev-stretch` kernel, version 4.14).

Documentation: <https://docs.sourceacademy.org>.

## What `setup.sh` does

1. Installs the build dependencies and the ARM cross-compiler (Linaro GCC 6.4).
2. Clones [`ev3dev-buildscripts`](https://github.com/ev3dev/ev3dev-buildscripts) and [`ev3-kernel`](https://github.com/ev3dev/ev3-kernel), and builds the EV3 kernel tree that the driver needs to compile against.
3. Clones the [RTL8821CU driver](https://gitee.com/coolflyreg163/rtl8821cu) and compiles it for the EV3, producing `8821cu.ko` and `8821cu.conf`.

The script expects a Debian or Ubuntu x86-64 machine and root rights (it runs `apt-get`). The working directory defaults to `~/work`; set `WORKDIR` to change it.

```sh
sudo --preserve-env=WORKDIR ./setup.sh
```

## Prebuilt files

Every push to `main` runs the `Build release` workflow, which builds the driver and publishes `8821cu.ko` and `8821cu.conf` as the pre-release `latest-main`. Download them from the [Releases](../../releases) page.

## Licence

The script and workflow in this repository are licensed under the Apache License 2.0 (see `LICENSE`). The driver that the script downloads and builds is third-party software with its own licence; see its repository.

## Maintenance

Kept for the EV3 work of Source Academy (`ev3-source` carries a configuration for the same driver): these are the instructions for the Wi-Fi chip on EV3 devices running ev3dev.

Maintained by the organisation owners of Source Academy. Who works on Source Academy: <https://sourceacademy.org/contributors>. To report a problem, open an issue in this repository.
