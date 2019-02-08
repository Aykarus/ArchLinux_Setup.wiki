
## [CAVA](https://github.com/karlstav/cava)

CAVA is a terminal based audio visualizer for Linux distributions
following the instructions on the official site should be fairly straight forward. However this guide will deal with some issues I've encountered and will be a journal on how I fixed them.


## Install Dependencies

>`pacman -S base-devel fftw ncurses alsa-lib iniparser pulseaudio cava`

If you are going to use pulseaudio you might want to install these as well

>`pacman -S pulseaudio-alsa pavucontrol paprefs`

These will help with controlling pulseaudios input/output

## Configure the Config
When all is installed you must go open the config file for me that was located in the `~/.config/cava/config` look through the inputs and choose accordingly, the easiest way is to go through pulse. so uncomment `method = pulse` & 'source = auto`.