# Retired: hi3519v101 is built in OpenIPC/u-boot

This repository is archived. U-Boot for Hi3519V101 and Hi3516AV200 is now
built from the same tree as every other HiSilicon and Goke SoC OpenIPC
supports: the `openipc-hisilicon` branch of
[OpenIPC/u-boot](https://github.com/OpenIPC/u-boot/tree/openipc-hisilicon),
with its CI on the `openipc` branch. Those builds are published as
`u-boot-hi3519v101-nor.bin` and `u-boot-hi3516av200-nor.bin` in the
[OpenIPC/firmware `latest`](https://github.com/OpenIPC/firmware/releases/tag/latest)
release; they find the flash layout at boot, fixed slots or the split NOR
image (OpenIPC/u-boot#63).

The U-Boot 2010.06 images this repository built,
`u-boot-hi3519v101-universal.bin` and `u-boot-hi3516av200-universal.bin`, stay
on `latest` as they are. OpenIPC/u-boot builds no NAND image for these SoCs,
so openipc.org's installer and defib still write the Hi3516AV200 one for a
NAND install; qemu-bench CI boots the Hi3519V101 one, and cameras in the field
run them. They are no longer rebuilt.

The upstream U-Boot documentation is in `README`; the history here stays
readable for reference.
