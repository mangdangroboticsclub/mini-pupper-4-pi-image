# Mini Pupper 4+ ROS 2 image

A ready-to-flash Raspberry Pi image for the **Mini Pupper 4+**. It carries ROS 2 Jazzy and the robot's whole autonomy
stack, built and ready: the servo driver, the learned walking policy, odometry, SLAM and Nav2 navigation. Flash it,
give it your Wi-Fi, calibrate your robot once, and it walks to goals you send.

The code on the image comes from
[mangdangroboticsclub/mini-pupper-4-ros](https://github.com/mangdangroboticsclub/mini-pupper-4-ros); each release names its exact commit. The same
code runs in simulation, so you can try everything on your computer first.

> This image is built from Ubuntu Server 24.04 LTS packages. It is not made or endorsed by Canonical.

## What you need

- A Mini Pupper 4+ with its lidar, and a charged battery.
- A microSD card of 16 GB or more, and a card reader.
- A computer on the same Wi-Fi network as the robot (the robot needs a 2.4 or 5 GHz network with a password; networks
  with a login page don't work).
- The servo board's firmware: use the latest release from MangDang
  ([mini-pupper-4-mcu releases](https://github.com/mangdangroboticsclub/mini-pupper-4-mcu/releases)) and its flashing
  guide. Each release of this image says which firmware it was tested with.

## 1. Download and check

From [Releases](../../releases), download the `.img.xz` file and the `.sha256` file of the latest release. To check the
download, run this in the folder you downloaded to, with the release's exact file name (on macOS use
`shasum -a 256 -c --ignore-missing` instead); it should print `... .img.xz: OK`:

```bash
sha256sum -c --ignore-missing minipupper4-ros2-jazzy-v3-c0e2930.sha256
```

## 2. Flash the card

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or any image writer (balenaEtcher, `dd`).

In Raspberry Pi Imager, choose **Raspberry Pi 5** as the device, then **Use custom** and pick the `.img.xz` file. When it
offers OS customisation, answer **No**: you'll set your Wi-Fi in the next step instead. Writing erases the card.

## 3. Give it your Wi-Fi

After flashing, take the card out and put it back in: a drive called `system-boot` appears. Open the file
`network-config` in a text editor and replace its contents with this, using your own network's name and password
(keep the quotes around both, and indent with spaces). Do this before the robot's first boot: the robot reads the file
only then.

```yaml
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      optional: true
      access-points:
        "YOUR-WIFI-NAME":
          password: "YOUR-WIFI-PASSWORD"
```

For example, for a network called `Home WiFi` with the password `my secret password`, the last two lines become:

```yaml
        "Home WiFi":
          password: "my secret password"
```

Only the words inside the quotes change: the name stays on its own line, ending with a colon, and the password goes on
the line below it.

Save, eject the card, and put it in the robot's Raspberry Pi.

## 4. First boot

Switch the robot on. The first boot takes under a minute while the card grows to its full size and the robot makes
its own keys. When it is ready, the robot's screen shows the Pi's IP address. Log in from your computer:

```bash
ssh ubuntu@<the IP address>
```

The password is `ubuntu`, and you'll be asked to choose a new one straight away.

**If no address appears** after a couple of minutes, try `ssh ubuntu@minipupper.local`, or look for a device called
`minipupper` in your router's list. If the robot isn't there either, it most likely couldn't read `network-config`: a
line in the wrong place or a missing quote is enough, and the robot simply stays off the network. It reads that file
only on its very first boot, so correcting the file afterwards changes nothing. Flash the card again, edit
`network-config` as in step 3, compare it with the example there, and boot again.

`cat /etc/minipupper-image` tells you which release and code commit you have.

## 5. Choose the robot's ROS domain

Each robot on a network needs its own ROS domain, a number from 1 to 101, so that robots don't hear each other's
commands. Pick one that no other robot on your network uses (here 21) and save it:

```bash
echo 'export ROS_DOMAIN_ID=21' >> ~/.mp4_env
```

A computer that runs ROS 2 itself needs the same number to see this robot; `robot_link` (below) doesn't.

## 6. Calibrate your robot (once)

Every Mini Pupper's servos have slightly different zero positions, stored on its servo board. The walking policy
has to be adapted to them once, or the robot refuses to arm. Put the robot on the floor or on its stand, keep your
hands clear (the legs go limp while the board is read, then the robot stands itself up), and run:

```bash
bash ~/mp4-workshop/src/mini_pupper_4_bringup/scripts/calibrate_robot.sh
```

It asks you to press Enter, reads the zero positions, adapts the walking and get-up policies, and prints a report:
PASS, WARN or FAIL for each check. The result is saved in `~/.config/mini_pupper_4/policies/`, and the start uses it
from then on. A FAIL on a joint's range means that leg is mounted far from where the policy was trained: the robot
may still walk, but read `report.md` there, and consider remounting that leg or redoing MangDang's servo calibration,
then run the command again with `FORCE=1` in front: `FORCE=1 bash ~/mp4-workshop/src/mini_pupper_4_bringup/scripts/calibrate_robot.sh`.

## 7. Start it

Put the robot on the floor with some free space ahead. Start a `tmux` session first, so the robot keeps going if your
connection drops (`tmux attach` brings it back):

```bash
tmux
bash ~/mp4-workshop/src/mini_pupper_4_bringup/scripts/start_robot.sh
```

The start checks the robot, brings up the sensors, SLAM and Nav2 with the legs not yet armed, then asks you to keep
your hands off and press Enter. Once it says `ready for goals`, type a goal as `x y` in metres (x ahead, y to the left;
an empty Enter ends the run), or send goals from a
laptop: in the [Mini Pupper 4 ROS workstation image](https://github.com/orgs/mangdangroboticsclub/packages/container/package/mini-pupper-4-ros-workstation),
`robot_link <the robot's address>` shows the robot live in RViz, and **2D Goal Pose** sends it a goal. `Ctrl-C` stops it; the robot then lies limp until you press Enter, and stands itself up
about 2 seconds later. If the start fails with `Nav2 did not come up`, one cause is a loose lidar cable (the lidar spins
but sends nothing): switch the robot off and reseat it. The full list of options is at the top of `start_robot.sh` and in the
[bringup package's README](https://github.com/mangdangroboticsclub/mini-pupper-4-ros/tree/main/src/mini_pupper_4_bringup).

Servos warm up as the robot walks. If the start reports a servo at 60 °C or more, let the robot rest (limp or switched
off) for 10 minutes.

## 8. Switch it off

`sudo poweroff`, wait for the Pi's light to stop blinking, then switch the robot off. The "Shut down Pi" button in
MangDang's phone app does the same. (Anyone on the same network can send that shutdown request.)

## Good to know

- **Updates:** Ubuntu's automatic updates are off, so that an update never takes the Pi's processor in the middle of a
  walk. Update by hand now and then: `sudo apt update && sudo apt upgrade`.
- **Updating the robot code:** `cd ~/mp4-workshop && git pull --ff-only origin main`, then
  `bash src/mini_pupper_4_bringup/scripts/install_robot.sh`, or flash a newer release. Laptops that watch the robot with
  `robot_link` should then pull the newest workstation image too, or RViz may not draw the robot properly.
- **Keep the user name `ubuntu`:** the robot's code lives in that user's home folder.
- **Firmware for hardware a Raspberry Pi can't have** (graphics and network cards for desktops and servers) is left
  out to keep the download small; USB Wi-Fi and Bluetooth adapters keep theirs.

## Licences

Our code is under the Apache License 2.0 (see the repository linked above). The image also contains Ubuntu and ROS 2
packages under their own licences; their copyright files are in `/usr/share/doc/` on the image, and each release lists
every package and version.
