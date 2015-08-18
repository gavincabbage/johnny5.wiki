**Flashed fresh Raspian install**

Used instructions found here: https://www.raspberrypi.org/documentation/installation/installing-images/.

Configured via `raspi-config` on initial boot:
- Ran Expand Filesystem to ensure the entire SD card was available to the OS
- Internationalization Options
  - Set Locale to "en_US.UTF-8"
  - Set Timezone to "US" > "Eastern"
- Enabled the Rasperry Pi Camera
- Advanced Settings
  - Enabled I2C
  - Set Hostname to `johnny5`

**Set up wireless networking**

Installed `wicd-curses` with `apt-get`.

Connected to the network with 'Use DHCP Hostname' enabled and set to `johnny5`.

Also installed `nmap` with `apt-get`.

**Configured users**

Created a password for `root` user.

Created new user named `johnny` and added to sudoers file using `visudo`.

Left default `pi` user as backup.

