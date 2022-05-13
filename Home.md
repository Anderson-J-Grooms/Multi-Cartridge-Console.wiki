Project Team:
Anderson Grooms, Nathan Martin,
Mike Wilson, Brad Snyder

Welcome to the Multi-Cartridge-Console wiki!
For our ECE 387 Group Final Project, we created our own video game console with the capability of playing Super Nintendo cartridges, Nintendo-64 cartridges and Game Boy Advanced cartridges. Out console utilizes the sanni cartridge reader system in order to pull data from the cartridges. This data is then utilized by a raspberry pi based emulation system in order to actually play the game. Demonstrations of the cartridge reader and emulator can be found at these two links respectively: (https://youtu.be/eJ9QA7R2LNU) (https://youtu.be/YztCJlCr7Ro)

<img src="https://user-images.githubusercontent.com/99063461/168211186-a519a3f3-6afc-4f29-bca6-520850a3e16d.jpeg" width="600">

The Raspberry Pi was flashed with an image of RetroPie, serving as a base to handle emulation. On boot, the Pi runs a python script that can read and select the games. The first task the script does is mount the SD card, allowing us to read data from it. The SD card is detected on boot and stored in mmcblk3p1, and the line "sudo mount /dev/mmcblk3p1 /home/pi/rom_dump" mounts it to an easily accessible folder. Next, the user selects which game system they would like to use. After the game system is selected, the script reads every game rom in the respective folder of the system selected, and the roms are presented to choose from to the user. Finally, RetroPie's runcommand can load the game roms with the correct emulators using the command "'/opt/retropie/supplementary/runcommand/runcommand.sh 0 _SYS_ n64 ' + game_path". For the pi to recognize the SD card, this tutorial was followed: https://ralimtek.com/posts/2016/2016-12-10-raspberry_pi_secondary_sd_card/#1-sd-card-using-cs-0.