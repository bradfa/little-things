These are just little things (scripts and such) that I hack together for certain
purposes.  Others might find them useful.

Run the examples from the top directory of this repository.

## acpi-battery-percent.sh

Reports the total charge of all batteries and the AC line state, for tools such
as xbattbar.

Needs: `acpi` and `bc`.

```sh
./acpi-battery-percent.sh
```

## borad

Switches a board on or off with a Synaccess PDU (outlet 2) and an SDWire3.

Needs: the `sdwire` and `synpdu` commands in `PATH`.

```sh
./borad on
./borad off
```

## dock-t420s.sh

Sets up a docked ThinkPad T420s: loads the trackball map, makes HDMI-3 the
primary screen, and turns off the LCD.

Needs: `xmodmap`, `xrandr`, a `~/.xmodmap` file, and an X session.

```sh
./dock-t420s.sh
```

## dtc-simple.sh

Builds a `.dtb` from a `.dts` file in a Linux kernel tree in one step, with `cpp`
and then `dtc`.

Needs: `cpp` and `dtc`.  Run it from the `arch/<arch>/boot/dts` directory.

```sh
tools=$PWD
cd ~/linux/arch/arm64/boot/dts
"$tools/dtc-simple.sh" ti/k3-am625-beagleplay.dts
cd "$tools"
```

## iommu-pci-ls.sh

Lists each PCI device with its IOMMU group, to help with PCI passthrough.

Needs: `lspci`, and the IOMMU enabled on the machine.

```sh
./iommu-pci-ls.sh
```

## lpkg

Installs APT packages for one user, without root, in an overlay that only your
own user namespace sees.

Needs: Ubuntu or Debian with `apt-get` and unprivileged user namespaces.  Run
`./lpkg help` for all commands.

```sh
./lpkg install tree
./lpkg run tree --version
./lpkg list
./lpkg remove tree
```

## restic-backup.sh

Backs up the system and home directories to a restic repository below the
directory that you give.

Needs: `restic`, the files `/home/andrew/.restic.passwd` and
`/home/andrew/.restic.excludes`, and a repository in `<directory>/restic-repo/`.

```sh
sudo ./restic-backup.sh /mnt/backup
```

## setupgateway.sh

Makes this machine a NAT router from an inside network interface to an outside
one, also when Docker runs.

Needs: root, `nft` and `iptables`.  Replace `eth0` (outside) and `eth1` (inside)
with your interface names.

```sh
sudo ./setupgateway.sh eth0 eth1
sudo ./setupgateway.sh flush
```

## strerror-tests

Compares the output of `strerror_r()` and `strerror_l()` for some error numbers.

Needs: `make` and a C compiler.

```sh
make -C strerror-tests
./strerror-tests/strerror-test
```

## thinkpad-brightness.sh

Increases or decreases the ThinkPad backlight brightness by 10%, for use from
ACPI events.

Needs: root, and `/sys/class/backlight/intel_backlight`.

```sh
sudo ./thinkpad-brightness.sh up
sudo ./thinkpad-brightness.sh down
```

## tmux-yank

Copies text from tmux to the X primary selection, also when tmux was started
locally and you connect over SSH.

Needs: `tmux` in vi copy mode, and `xsel`.  The example binds `y` in the running
tmux server.

```sh
tmux bind-key -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "$PWD/tmux-yank"
```

To use it in `tmux` on a remote machine, install `xsel` on that machine and
connect with X forwarding.  Use `ssh -Y host`, or set `ForwardX11 yes` and
`ForwardX11Trusted yes` for that host in `~/.ssh/config` on the local machine.
X forwarding gives the remote machine access to your local display, so use it
only with machines that you trust.

## udev.rules/90-raspberrypi-debug.rules

Adds a `/dev/ttyRASPI*` name for the serial port of a Raspberry Pi debug probe.

Needs: root and udev.

```sh
sudo cp udev.rules/90-raspberrypi-debug.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger
```
