# Build LineageOS 24.0 for the Galaxy Tab A 10.1 (2016) Wi-Fi (SM-T580)

How to build the files [`INSTALL.md`](INSTALL.md) installs: the boot image,
the recovery, the install package and the two packages that convert the
partition table and go back to the factory one.

The sources are in these repositories:

| repository | what |
|---|---|
| [android_device_samsung_gtaxlwifi](https://github.com/alessandro-fontana/android_device_samsung_gtaxlwifi) | the device tree |
| [linux-exynos7870](https://github.com/alessandro-fontana/linux-exynos7870) | the kernel: Linux 7.3 and this board's commits |
| [android_external_gtaxl-loader](https://github.com/alessandro-fontana/android_external_gtaxl-loader) | the loader S-BOOT starts, in front of the kernel |
| [android_external_libcamera](https://github.com/alessandro-fontana/android_external_libcamera) | the cameras: TI's libcamera for Android and this device's commits |
| this repository | changes to other projects, release tools, instructions |

## What you need

- a 64-bit Linux computer with **32 GB of RAM** and more swap than
  usual: the analysis step of the build alone takes more than 42 GB of RAM
  and swap together; and **300 GB free** on a fast disk;
- Debian 13 or Ubuntu 24.04 (others work with the equivalent packages):

  ```sh
  sudo apt install bc bison build-essential ccache curl flex fontconfig git \
    git-lfs gcc-aarch64-linux-gnu libelf-dev libssl-dev libxml2-utils lz4 \
    openjdk-21-jdk-headless python-is-python3 python3 python3-mako \
    python3-ply python3-yaml rsync unzip zip zlib1g-dev zstd
  ```

- Google's `repo` tool:

  ```sh
  mkdir -p ~/bin
  curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
  chmod a+x ~/bin/repo
  export PATH=~/bin:$PATH
  ```

- a git identity (`git config --global user.name` and `user.email`): the
  changes to other projects are applied with `git am`.

In what follows, `REPO` is where this repository is and `TOP` where the
LineageOS tree goes:

```sh
export REPO=~/gtaxlwifi-lineageos TOP=~/lineage
```

## 1. Sources

```sh
mkdir -p $TOP && cd $TOP
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
cp $REPO/local_manifests/gtaxlwifi.xml .repo/local_manifests/
repo sync -c --no-clone-bundle -j8
```

The local manifest adds the device tree, the kernel, the loader,
`device/mainline/common` and the projects it needs, and the camera's
libcamera: TI's Android branch with this device's commits.

## 2. Changes to other projects

Until they are merged, some projects need the commits in `patches/`, one
directory per project:

```sh
P=$REPO/patches
while read dir series; do
  git -C $TOP/$dir am -q $P/$series/*.patch || echo "FAILED: $series"
done << 'END'
frameworks/base                    frameworks_base
hardware/interfaces                hardware_interfaces
external/drm_hwcomposer-upstream   external_drm_hwcomposer-upstream
external/minigbm-upstream          external_minigbm-upstream
hardware/linaro/libpm              hardware_linaro_libpm
hardware/intel/sensors-iio         hardware_intel_sensors-iio
external/v4l2_codec2               external_v4l2_codec2
external/tinyhal                   external_tinyhal
packages/apps/Aperture             packages_apps_Aperture
external/mesa                      external_mesa
END
```

Nothing may print `FAILED`. A `repo sync` undoes all of this: apply it
again afterwards.

## 3. Proprietary files

Nine files: the GPS daemon and its HAL library, the Wi-Fi and Bluetooth
firmware and the video codec firmware, from Samsung and Qualcomm, and the
Widevine service from a Pixel image. `proprietary-files.txt` in the device
tree lists them, with the public firmware each one comes from and its
SHA-1. With the files in a directory, at the paths the list gives:

```sh
cd $TOP/device/samsung/gtaxlwifi
./extract-files.py <directory>
```

or, from a tablet running this build, with adb: `./extract-files.py`.
It must be run from that directory. It writes `vendor/samsung/gtaxlwifi`.

## 4. Signing keys

The release is signed as LineageOS signs its own builds, with keys of
yours (see the wiki's *Signing builds*). Create them once and keep them: a
build signed with other keys cannot update an installation of this one
without erasing its data.

```sh
cd $TOP
K=vendor/lineage-priv/keys
mkdir -p $K
subject='/C=XX/ST=State/L=City/O=Name/OU=Name/CN=Name/emailAddress=name@example.org'
for c in $(ls build/make/target/product/security/*.x509.pem | xargs -n1 basename \
           | sed 's/\.x509\.pem//' | grep -v '^testkey$') releasekey; do
  ./development/tools/make_key $K/$c "$subject"
done
cp $K/releasekey.pk8 $K/testkey.pk8
cp $K/releasekey.x509.pem $K/testkey.x509.pem
cat > $K/keys.mk << 'END'
PRODUCT_DEFAULT_DEV_CERTIFICATE := vendor/lineage-priv/keys/releasekey
PRODUCT_OTA_PUBLIC_KEYS := vendor/lineage-priv/keys/releasekey.x509.pem
PRODUCT_MAINLINE_BLUETOOTH_SEPOLICY_DEV_CERTIFICATES := vendor/lineage-priv/keys
END
```

Press Enter at the password prompts (no password). LineageOS includes
`vendor/lineage-priv/keys/keys.mk` by itself.

## 5. Build

```sh
cd $TOP
source build/envsetup.sh
lunch lineage_gtaxlwifi-cp2a-userdebug
m target-files-package otatools
$REPO/tools/build-release.sh ~/gtaxlwifi-release
```

The first build takes hours. `build-release.sh` signs the target files
(`sign_target_files_apks`), makes the install package
(`ota_from_target_files`) and writes in `~/gtaxlwifi-release`:

| file | what |
|---|---|
| `gtaxlwifi-boot.img` | the boot image, for `BOOT` |
| `gtaxlwifi-recovery.img` | LineageOS Recovery, for `RECOVERY` |
| `gtaxlwifi-repartition.zip` | converts the factory partition table, once |
| `gtaxlwifi-los24-install.zip` | install and update |
| `gtaxlwifi-revert-to-factory.zip` | back to the factory partition table |
| `gtaxlwifi-odin-AP.tar.md5` | boot image and recovery in one file, for Odin |
| `SHA256SUMS` | checksums |

Then follow [`INSTALL.md`](INSTALL.md).
