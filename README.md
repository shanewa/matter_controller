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

# Flash the program

| Field | Value |
| -- | -- |
| Location | PC (laptop) |
| OS | Win11 WSL2 |
| Kernel | 5.10.16.3-microsoft-standard-WSL2 |
| CPU | f8 |
| RAM | 8 GB |
| SWAP | 2 GB |

1. Prerequisites

```
# Update WSL2
wsl --shutdown
wsl --update

# Install esptool tool in WSL2
python3 -m pip install esptool
export PATH=$PATH:/opt/Python/bin/
esptool version

# Forward COM port to WSL2
# In PowerShell (as Administrator):
# Download the usbipd msi package from https://github.com/dorssel/usbipd-win/releases

# On Windows PowerShell with Admin run
# The tool path C:\'Program Files'\usbipd-win\usbipd.exe
PS C:\WINDOWS\system32> usbipd list
BUSID  VID:PID    DEVICE                                                        STATE
2-1    1bcf:0005  USB Input Device                                              Not shared
2-2    04f2:b6bf  HP HD Camera, HP IR Camera                                    Not shared
2-4    303a:1001  USB Serial Device (COM4), USB JTAG/serial debug unit          Not shared
2-10   8087:0026  Intel(R) Wireless Bluetooth(R)                                Not shared

# List All Distributions
PS C:\WINDOWS\system32> wsl -l -v
  NAME            STATE           VERSION
* wsl-vpnkit      Running         2
  Ubuntu-22.04    Running         2
  Ubuntu          Stopped         2

# Share the device from Windows
PS C:\WINDOWS\system32> usbipd attach --busid 2-4 --wsl

# To solve: usbipd: warning: A firewall appears to be blocking the connection; ensure TCP port 3240 is allowed

# List WSL2 devices
ls /dev/ttyUSB*
```

# References

- [官方仓库](https://github.com/project-chip/connectedhomeip)
- [乐鑫基于官方仓库适配自己产品的仓库](https://github.com/espressif/esp-matter)
- [Working with the CHIP Tool](https://project-chip.github.io/connectedhomeip-doc/development_controllers/chip-tool/chip_tool_guide.html?utm_source=chatgpt.com)
- [Home Assistant Frontend](https://github.com/home-assistant/frontend)
- [Home Assistant Frontend development](https://developers.home-assistant.io/docs/frontend/development/)
- [宜巢融合网关](https://www.douyin.com/video/7544327223554182438)
- [ESP32-H2-DevKitM-1](https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32h2/esp32-h2-devkitm-1/index.html)
- [ESP32-h2烧录步骤](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32h2/get-started/index.html)
- [WSL2 Connect USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
