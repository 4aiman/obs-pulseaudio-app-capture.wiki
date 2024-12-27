***The build script is broken.<br>***
It expects clang-format-13 whereas the minimum clang-format version in Ubuntu 22.04 upon 27.12.2024 is 14.<br>
I've manually replaced checks with 18.1.2 (current max version).<br>
Had to add libqt6-dev and libpulse-dev as well (you can find it, dood).<br>
Nothing else has changed and OBS 31 works with this plugin just fine after building.<br>

In the end I just `cmake ..` from an empty build directory and copied over the resulting files into  <br>
```
~/.config/obs-studio/plugins/obs-pulseaudio-app-capture
├── bin
│   └── 64bit
│       └── obs-pulseaudio-app-capture.so
└── data
    └── locale
        └── en-US.ini

```

If you wonder where to get the data folder, it's here (relative to the project dir) `/rundir/RelWithDebInfo/obs-plugins/obs-plugins/obs-pulseaudio-app-capture/data`