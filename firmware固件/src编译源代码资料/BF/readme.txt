# Build Betaflight 4.5.3 for OpenblF405RGT6

# 1. Clone the source and check out the stable release
git clone https://github.com/betaflight/betaflight.git
cd betaflight
git checkout 4.5.3

# 2. Apply the barometer patches (required)
#    Copy the files from patches/ into src/main/ using the same relative paths.
#    See patches/README.md for details.
#    These add SPL06-001 support (not present upstream) and let BMP280 probe 0x77.

# 3. Add the board config
mkdir -p src/config/configs
cp -r OpenblF405RGT6 src/config/configs/
# Note: 'make configs' is not needed with 4.5.3 when the config is provided locally.

# 4. ARM toolchain
#    The official toolchain is GCC 10.3.1:
make arm_sdk_install
#    Or reuse an existing 10.x toolchain and override the version check:
# make OpenblF405RGT6 ARM_SDK_DIR=$HOME/gcc-arm-none-eabi-10-2020-q4-major GCC_REQUIRED_VERSION=10.2.1 -j32

# 5. Build
make OpenblF405RGT6 -j32

# Output
# obj/betaflight_4.5.3_STM32F405_OpenblF405RGT6.hex
