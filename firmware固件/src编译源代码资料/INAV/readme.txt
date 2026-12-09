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

# 3. Apply the board patches (required)
#    patches/drivers/* -> src/main/drivers/
#    patches/io/*      -> src/main/io/
#    patches/sensors/* -> src/main/sensors/
#    - MAX7456: the RGT6 has an AT7456E footprint that is usually not
#      populated; without the patch the stock driver hangs forever during
#      OSD init.
#    - Barometer: BMP280/SPL06 detection also tries the alternate I2C
#      address 0x77 (SDO tied high); stock INAV only probes 0x76.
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
# Note: this board has no onboard SPI flash; build the normal target and flash
#       it by DFU/ST-Link (INAV bootloader variants are not provided for this
#       target).

# SD card (blackbox)
# INAV's FAT driver (asyncfatfs) only mounts a FAT16/FAT32 volume that lives
# inside an MBR partition table. A partitionless "super floppy" card (for
# example one formatted with NuttX mkfatfs or mkfs.vfat -I) is rejected and
# `sd_info` reports:
#     Filesystem: Fatal - no FAT MBR partitions
# This is standard INAV behaviour, not a firmware issue.
#
# Correct way to prepare the card (pick one):
#   - On a PC: create an MBR partition table and format it as FAT32
#     (Windows: diskpart -> select disk N -> clean -> create partition primary
#      -> format fs=fat32 quick; or use the SD Card Formatter).
#   - No card reader: with the card in the board, run `msc` in the INAV CLI.
#     The board reboots as a USB mass-storage device; format the exposed disk
#     as FAT32 on the PC, then power-cycle the board.
#
# Verify: CLI `sd_info` -> `Filesystem: Ready`.
# No card-detect pin: insert the card before power-up. INAV initializes the SD
# card only once at boot (blackbox_device = SDCARD by default) and does not
# re-mount a card inserted later.
# Logs are written to logs/LOGxxxxx.TXT; with the default
# blackbox_arm_control = 0, logging starts when armed.

# IMU orientation (baked into the target)
# The IMU (gyro + accelerometer) orientation is corrected in firmware, not via
# the runtime board alignment: target.h sets IMU_MPU6500_ALIGN = CW90_DEG_FLIP
# and IMU_ICM42605_ALIGN = CW270_DEG_FLIP, which combine each chip's default
# alignment with the airframe installation (board upside down, arrow pointing
# to the left side of the airframe). After a full-chip flash no manual
# `set align_board_*` is needed; align_board_roll/pitch/yaw stay 0.
