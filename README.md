# matter_controller
An IoT project.

# Set up compilation environment

The host information:

| Field | Value |
| -- | -- |
| Location | Finland OpenStack Cloud |
| OS | [Ubuntu 22.04 LTS (Jammy Jellyfish)](https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64-disk-kvm.img) |
| Kernel | 5.15.0-1088-kvm |
| CPU | 32 |
| RAM | 32 GB |
| SWAP | 32 GB |

*Note: The ESP-IDF needs `CMake >= 3.22`, `Python >= 3.10`.*

1. Install the prerequisites.

```
apt-get -y update

apt-get install -y git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0

apt-get install -y git gcc g++ pkg-config libssl-dev libdbus-1-dev libglib2.0-dev libavahi-client-dev ninja-build python3-venv python3-dev python3-pip unzip libgirepository1.0-dev libcairo2-dev libreadline-dev

apt-get silversearcher-ag zip unzip ninja-build libncurses5-dev

pip3 install pyyaml xlrd

pip3 install --upgrade "esptool~=4.10"

# Install GN from https://chrome-infra-packages.appspot.com/p/gn/gn/linux-amd64/+/latest
cd /usr/local/bin
unzip /root/tmp/gn-linux-amd64.zip
chmod +x gn
```

*Note: Set `KbdInteractiveAuthentication yes` in `/etc/ssh/sshd_conf` file to enable root login.*

2. Clone esp-idf code.

*Note: Get the latest stable version from [stable/esp32/](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32/). The current latest version is [v5.5.1](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32/). But we use `v5.1.2` to be compatible with the `Matter` build.*

```
mkdir ~/esp
cd ~/esp

git clone --recursive --branch v5.1.2 https://github.com/espressif/esp-idf.git
```

3. Install tools.

```
export IDF_PATH=$(pwd)

./install.sh all
```

4. Set env.

```
. ./export.sh
```

Probably needs to upgrade esptool,

```
pip list | grep esptool
source /root/.espressif/python_env/idf5.5_py3.10_env/bin/activate
pip install --upgrade pip
pip install --upgrade "esptool~=4.10"
pip list | grep esptool
```

# Build esp-matter SDK.

1. Clone and install esp-matter SDK.

```
cd ~/esp

git clone --recursive https://github.com/espressif/esp-matter.git

cd esp-matter

export ESP_MATTER_PATH=$(pwd)

./install.sh

cd ./connectedhomeip/connectedhomeip/scripts

source ./scripts/activate.sh

cd ../../

. ./export.sh
```

2. Double-check the IDF and Matter version are compatible.

The ESP-IDF version must be compatible with the Matter (connectedhomeip) submodule version, or it can lead to compilation error: `'CONFIG_ESP_WIFI_DYNAMIC_RX_MGMT_BUF' was not declared in this scope`.

Matter’s ESP32 platform layer (as of late 2024 / early 2025) officially supports ESP-IDF `v5.1.2`.

To check your current IDF version:

```
cd $IDF_PATH
git describe --tags
v5.1.2
```

If not `v5.1.2`, you should downgrade IDF:

```
cd $IDF_PATH
git fetch origin
git checkout v5.1.2
git submodule update --init --recursive
```

3. Build.

For more targets, check below table:

| target | chip |
| -- | -- |
| esp32 | classic ESP32 |
| esp32s2 | ESP32-S2 |
| esp32s3 | ESP32-S3 |
| esp32c3 | ESP32-C3 |
| esp32c2 | ESP32-C2 |
| esp32h2 | ESP32-H2 |

- Controller

```
. ~/esp/esp-idf/export.sh
export ESP_MATTER_PATH=/root/esp/esp-matter
cd ~/esp/esp-matter/examples/controller
rm -rf build && idf.py fullclean
idf.py set-target esp32s3
time idf.py build
find build -name "*.bin" | grep -v CMakeFiles
pkg_name="esp32s3_controller"
```

- RCP (Radio Co-Processor)

```
. ~/esp/esp-idf/export.sh
cd ~/esp/esp-idf/examples/openthread/ot_rcp
rm -rf build && idf.py fullclean
idf.py set-target esp32h2
time idf.py build
find build -name "*.bin" | grep -v CMakeFiles
pkg_name="esp32h2_rcp"
```

4. Package the artifacts.

```
zip -j build/"${pkg_name}"_firmware.zip $(find build -name "*.bin" | grep -v CMakeFiles)
ls -l $PWD/build/"${pkg_name}"_firmware.zip
```

# Flash firmware

| Field | Value |
| -- | -- |
| Location | PC (laptop) |
| OS | Win11 PowerShell |
| CPU | 4 cores / 8 threads |
| RAM | 16 GB |
| SWAP | 2 GB |

1. Prerequisites

```
# On Powershell with admin
# python --version
# Python 3.13.5
pip install --proxy http://10.144.1.10:8080 esptool

esptool version
```

2. Find the COM port.

```
Get-WmiObject Win32_SerialPort

Name                        : USB Serial Device (COM4)
```

- **ESP32-S3: Controller/Border Router**

    ```powershell
    cd C:\Users\shanewa\WORK\SBC\IoT\artifacts\firmwares\esp32s3_controller_firmware

    python -m esptool --chip esp32s3 -b 460800 -p COM4 --before default_reset --after hard_reset write_flash `
        --flash_mode dio --flash_size 8MB --flash_freq 80m `
        0x0 bootloader.bin 0x8000 partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 thread_border_router.bin 0x4c0000 controller.bin
    ```

- **ESP32-H2: RCP**

    ```powershell
    cd C:\Users\shanewa\WORK\SBC\IoT\artifacts\firmwares\esp32h2_rcp_firmware

    python -m esptool --chip esp32h2 -b 460800 -p COM4 --before default_reset --after hard_reset write_flash `
        --flash_mode dio --flash_size 2MB --flash_freq 48m `
        0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 esp_ot_rcp.bin
    ```

# References

- [官方仓库](https://github.com/project-chip/connectedhomeip)
- [Espressif's SDK for Matter](https://github.com/espressif/esp-matter)
- [Working with the CHIP Tool](https://project-chip.github.io/connectedhomeip-doc/development_controllers/chip-tool/chip_tool_guide.html?utm_source=chatgpt.com)
- [Home Assistant Frontend](https://github.com/home-assistant/frontend)
- [Home Assistant Frontend development](https://developers.home-assistant.io/docs/frontend/development/)
- [宜巢融合网关](https://www.douyin.com/video/7544327223554182438)
- [ESP32-H2-DevKitM-1](https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32h2/esp32-h2-devkitm-1/index.html)
- [ESP32-h2烧录步骤](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32h2/get-started/index.html)
- [WSL2 Connect USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
- [ESP Matter](https://docs.espressif.com/projects/esp-faq/zh_CN/latest/application-solution/esp-matter.html)
- [esp-matter SDK 软件编译环境搭建步骤](https://blog.csdn.net/Marchtwentytwo/article/details/136461417)
- [OpenThread](https://openthread.google.cn/guides/thread-primer?hl=zh-cn)
