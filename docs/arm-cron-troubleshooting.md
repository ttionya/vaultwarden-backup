# CRON not working on ARM devices

On some older ARM systems (for example Raspberry Pi or NAS devices), the time inside the container can look random when running `date`:

```
bash-5.1# date
Thu May  7 03:56:00 CEST 2037
```

Because `supercronic` schedules backups from the container clock, CRON jobs may never run, and generated backup filenames can contain wrong dates.

## Cause

Old versions of Docker or `libseccomp` on the host do not allow the 64-bit time system calls used by newer container images. The container then sees an unreliable clock.

## Fix

Update the host first:

1. Use Docker 19.03.9 or newer.
2. Update the host's `libseccomp` to 2.4.2 or newer.

On an older armhf Raspberry Pi OS, for example, install a newer `libseccomp2` package and reboot:

```sh
curl -O http://ftp.us.debian.org/debian/pool/main/libs/libseccomp/libseccomp2_2.5.1-1_armhf.deb
sudo dpkg -i libseccomp2_2.5.1-1_armhf.deb
sudo reboot
```

For Raspberry Pi OS versions where the package above does not install, see the [workaround for older Raspberry Pi OS](https://blog.samcater.com/fix-workaround-rpi4-docker-libseccomp2-docker-20/).

If you cannot update `libseccomp` on the host (for example, on a NAS), use a custom Docker seccomp profile. Download Docker's default seccomp profile, change `"defaultAction": "SCMP_ACT_ERRNO"` to `"defaultAction": "SCMP_ACT_TRACE"`, and start the container with:

```sh
docker run --security-opt seccomp=default.json ...
```

This lets the container fall back to 32-bit time calls. The trade-off is that dates after 2038 will not work correctly inside the container.

## Verify

After applying a fix, check the container clock and restart the container:

```sh
docker exec vaultwarden_backup date
```

The time should now match the host. See the related reports [#7](https://github.com/ttionya/vaultwarden-backup/issues/7), [#34](https://github.com/ttionya/vaultwarden-backup/issues/34), [#44](https://github.com/ttionya/vaultwarden-backup/issues/44), and [#52](https://github.com/ttionya/vaultwarden-backup/issues/52).
