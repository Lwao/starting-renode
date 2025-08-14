# Starting with renode (notes)

https://interrupt.memfault.com/blog/intro-to-renode
https://designer.antmicro.com/hardware/devices/stm32f4_disco
https://github.com/renode/renode/blob/master/scripts/single-node/stm32f4_discovery.resc


toolchain: https://developer.arm.com/downloads/-/gnu-rm
stm firmware: https://www.st.com/en/embedded-software/stsw-stm32068.html

https://github.com/prtzl/Embedded_videos/tree/master
https://www.youtube.com/watch?v=pHyz2-wbDw4

## Renode

Start renode in current console: `renode --console --disable-gui`
Launch renode script in terminal: `(monitor) start @script.resc`
Run renode headless and access it via telnet: `renode -P 1234; telnet 127.0.0.1 1234`


https://medium.com/@pc0is0me/getting-started-with-stm32f4-emulation-using-renode-f6cb158d27d1
https://interrupt.memfault.com/blog/intro-to-renode#installing-renode


## Tutorial

```sh
$ curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
Installing in /home/user/workspace/bin
ARCH=64bit
OS=Linux
Using curl as download tool
Downloading https://downloads.arduino.cc/arduino-cli/arduino-cli_1.2.0_Linux_64bit.tar.gz
install.sh: arduino-cli not found. You might want to add "/home/user/workspace/bin" to your $PATH
arduino-cli  Version: 1.2.0 Commit: 9c495211 Date: 2025-02-24T15:57:30Z installed successfully in /home/user/workspace/bin
```
```sh
$ bin/arduino-cli core install arduino:mbed
Downloading packages...
arduino:arm-none-eabi-gcc@7-2017q4 downloaded
arduino:bossac@1.9.1-arduino2 downloaded
arduino:dfu-util@0.10.0-arduino1 downloaded
arduino:imgtool@1.8.0-arduino.2 downloaded
arduino:openocd@0.11.0-arduino2 downloaded
arduino:rp2040tools@1.0.6 downloaded
arduino:mbed@3.3.0 downloaded
Installing arduino:arm-none-eabi-gcc@7-2017q4...
Configuring tool....
arduino:arm-none-eabi-gcc@7-2017q4 installed
Installing arduino:bossac@1.9.1-arduino2...
Configuring tool....
arduino:bossac@1.9.1-arduino2 installed
Installing arduino:dfu-util@0.10.0-arduino1...
Configuring tool....
arduino:dfu-util@0.10.0-arduino1 installed
Installing arduino:imgtool@1.8.0-arduino.2...
Configuring tool....
arduino:imgtool@1.8.0-arduino.2 installed
Installing arduino:openocd@0.11.0-arduino2...
Configuring tool....
arduino:openocd@0.11.0-arduino2 installed
Installing arduino:rp2040tools@1.0.6...
Configuring tool....
arduino:rp2040tools@1.0.6 installed
Installing platform arduino:mbed@3.3.0...
Configuring platform....
Please run as root

Platform arduino:mbed@3.3.0 installed
```


```sh
$ bin/arduino-cli sketch new hello_world
$ bin/arduino-cli compile -b arduino:mbed:nano33ble --build-path hello_world/build/ hello_world/hello_world.ino
Sketch uses 84320 bytes (8%) of program storage space. Maximum is 983040 bytes.
Global variables use 43968 bytes (16%) of dynamic memory, leaving 218176 bytes for local variables. Maximum is 262144 bytes.
```

arduino:mbed_nano:nano33ble

## stm32f4 on arduino

```sh
$ bin/arduino-cli sketch new hello_world
$ bin/arduino-cli core install STMicroelectronics:stm32 --additional-urls https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json
Downloading index: package_index.tar.bz2 downloaded
Downloading index: package_stmicroelectronics_index.json downloaded
Downloading packages...
STMicroelectronics:xpack-arm-none-eabi-gcc@14.2.1-1.1 downloaded
STMicroelectronics:xpack-openocd@0.12.0-6 downloaded
STMicroelectronics:STM32Tools@2.3.0 downloaded
STMicroelectronics:CMSIS@5.9.0 downloaded
STMicroelectronics:STM32_SVD@1.18.0 downloaded
STMicroelectronics:stm32@2.10.1 downloaded
Installing STMicroelectronics:xpack-arm-none-eabi-gcc@14.2.1-1.1...
Configuring tool....
STMicroelectronics:xpack-arm-none-eabi-gcc@14.2.1-1.1 installed
Installing STMicroelectronics:xpack-openocd@0.12.0-6...
Configuring tool....
STMicroelectronics:xpack-openocd@0.12.0-6 installed
Installing STMicroelectronics:STM32Tools@2.3.0...
Configuring tool....
STMicroelectronics:STM32Tools@2.3.0 installed
Installing STMicroelectronics:CMSIS@5.9.0...
Configuring tool....
STMicroelectronics:CMSIS@5.9.0 installed
Installing STMicroelectronics:STM32_SVD@1.18.0...
Configuring tool....
STMicroelectronics:STM32_SVD@1.18.0 installed
Installing platform STMicroelectronics:stm32@2.10.1...
Configuring platform....
Platform STMicroelectronics:stm32@2.10.1 installed
$ bin/arduino-cli board listall | grep "Board Name\|STM32F4"
Board Name                   FQBN
Generic STM32F4 series       STMicroelectronics:stm32:GenF4
$ bin/arduino-cli compile --fqbn STMicroelectronics:stm32:GenF4 --build-path hello_world/build/ hello_world/hello_world.ino
Sketch uses 10772 bytes (2%) of program storage space. Maximum is 524288 bytes.
Global variables use 1128 bytes (0%) of dynamic memory, leaving 129944 bytes for local variables. Maximum is 131072 bytes.
```