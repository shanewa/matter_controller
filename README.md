# matter_controller
An IoT project.

# Set up compilation environment

The host information:

| Field | Value |
| -- | -- |
| Location | Finland |
| OS | Red Hat Enterprise Linux 8.10 (Ootpa) |
| Kernel | 4.18.0-553.58.1.el8_10.x86_64 |
| CPU | 18 |
| RAM | 32 GB |
| SWAP | 64 GB |

*Note: The ESP-IDF needs `CMake >= 3.22`, `Python >= 3.10`.*

1. Install the prerequisites.

```
dnf -y update
dnf install -y epel-release
dnf install git wget flex bison gperf python3 python3-setuptools cmake ninja-build libusbx

# CMake
wget https://github.com/Kitware/CMake/releases/download/v3.26.6/cmake-3.26.6.tar.gz
tar xvf cmake-3.26.6.tar.gz
cd cmake-3.26.6
./bootstrap
make -j$(nproc)
make install

# ccache
git clone https://github.com/ccache/ccache.git
cd ccache
mkdir build && cd build
cmake ..
make -j$(nproc)
make install

# dfu-util
dnf install --nogpgcheck libusbx libusbx-devel -y
wget https://dfu-util.sourceforge.io/releases/dfu-util-0.11.tar.gz
tar xvf dfu-util-0.11.tar.gz
cd dfu-util-0.11
./configure
make -j$(nproc)
make install
```

*Note: `Python 3.12.11` has been installed from source previously.*

2. Clone esp-idf code.

*Note: Get the latest stable version from [stable/esp32/](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32/). The current latest version is [v5.5.1](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32/).*

```
cd /root/iot
mkdir esp
cd esp
git clone --recursive https://github.com/espressif/esp-idf.git --branch v5.5.1
```

3. Set tools.

```
cd /root/iot/esp/esp-idf
./install.sh all
```

4. Set env.

```
cd /root/iot/esp/esp-idf
. ./export.sh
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

- **Border router (ESP32-S3)**

    ```powershell
    cd C:\path\to\border_router_bins

    python -m esptool --chip esp32s3 -b 460800 -p COM4 --before default_reset --after hard_reset write_flash `
        --flash_mode dio --flash_size 8MB --flash_freq 80m `
        0x0 bootloader.bin 0x8000 partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 thread_border_router.bin 0x4c0000 rcp_fw.bin
    ```

- **Border router coprocessor (ESP32-H2)**

    ```powershell
    cd C:\path\to\ot_rcp_bins

    python -m esptool --chip esp32h2 -b 460800 -p COM4 --before default_reset --after hard_reset write_flash `
        --flash_mode dio --flash_size 2MB --flash_freq 48m `
        0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 esp_ot_rcp.bin
    ```

- **Light board (ESP32-H2)**

    ```powershell
    cd C:\Users\shanewa\WORK\SBC\IoT\artifacts\light_bins_闫工\light_bins

    python -m esptool --chip esp32h2 -b 460800 -p COM4 --before default_reset --after hard_reset write_flash `
        --flash_mode dio --flash_size 4MB --flash_freq 48m `
        0x0 bootloader.bin 0xc000 partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 light.bin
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
