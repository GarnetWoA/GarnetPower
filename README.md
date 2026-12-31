# GarnetPower

`garnetminipep` is an ARM64 Windows power management plugin for the SPI
stack on the Redmi Note 13 Pro 5G. It relies on resources configured by
UEFI. It does not implement dynamic clock or voltage control.

For normal installation use the [GarnetWoA driver kit](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/DRIVER_KIT.md).
For a standalone build, prepare [GarnetKit](https://github.com/GarnetWoA/GarnetKit)
beside this checkout and run `sh build.sh` on Linux. See
[INSTALL.md](INSTALL.md) for signing, device requirements and diagnostics.

## License

Original project code and documentation are available under the [MIT license](LICENSE).
Keep the copyright and permission notices when redistributing copies or substantial portions.
