# Build INAV 9.0.1 for OpenblF405RGT6

# Requirements: arm-none-eabi-gcc 13.2.1 (INAV 9.0.1 checks this exact version),
# ruby, cmake, ninja, python3 with PyYAML.
sudo apt-get update
sudo apt-get install git cmake ninja-build ruby python3 python3-yaml gcc-arm-none-eabi

# 1. Clone the source and check out 9.0.1
git clone https://github.com/iNavFlight/inav.git
cd inav
git checkout 9.0.1

# 2. Add the board target
cp -r OpenblF405RGT6 src/main/target/

# 3. Apply the MAX7456 patch (required)
#    patches/drivers/* -> src/main/drivers/
#    patches/io/*      -> src/main/io/
#    The RGT6 has an AT7456E footprint that is usually not populated.
#    Without the patch the stock driver hangs forever during OSD init.
#    See patches/README.md.

# 4. Configure and build (INAV 9.x uses CMake + Ninja; run cmake inside the build dir)
mkdir -p build && cd build
cmake -GNinja ..
ninja OpenblF405RGT6

# Note: after changing target.h (for example enabling/disabling USE_SDCARD or
# USE_VCP), re-run "cmake -GNinja ..". CMake parses target.h at configure time
# to decide whether to add sources such as SD/afatfs; otherwise linking fails
# with undefined references.
# This target enables the SPI2 microSD blackbox (CS = PC1) by default.

# Output
# build/inav_9.0.1_OpenblF405RGT6.hex

# Flashing
# DFU or ST-Link directly at 0x08000000, full chip erase recommended.
# Note: this board has no onboard flash/SD, so the INAV bootloader targets
#       (_bl / _for_bl / _with_bl) fail with "No storage backend available".
