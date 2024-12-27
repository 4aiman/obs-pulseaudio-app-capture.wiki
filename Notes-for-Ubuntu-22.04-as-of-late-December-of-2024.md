***The build script is broken.<br>***
It expects clang-format-13 whereas the minimum clang-format version in Ubuntu 22.04 upon 27.12.2024 is 14.<br>

I've tried running the script, but it failed.<br>
I've changed main.yml#L13 to remove `-13`<br>
I've also changed this code in `check-format.sh#L28`
```bash
# Discover clang-format
if type clang-format-18 2> /dev/null ; then
    CLANG_FORMAT=clang-format-18
elif type clang-format 2> /dev/null ; then
    # Clang format found, but need to check version
    CLANG_FORMAT=clang-format
    V=$(clang-format --version)
    if [[ $V != *"version 18.1.3"* ]]; then
        echo "clang-format is not 18.1.3 (returned ${V})"
        exit 1
    fi
else
    echo "No appropriate clang-format found (expected clang-format-18.1.3, or clang-format)"
    exit 1
fi
```

In the end I just `cmake ..` from an empty build directory and copied over the resulting files into  <br>
```sh
~/.config/obs-studio/plugins/obs-pulseaudio-app-capture
├── bin
│   └── 64bit
│       └── obs-pulseaudio-app-capture.so
└── data
    └── locale
        └── en-US.ini
```
Had to add libqt6-dev and libpulse-dev as well (you can find it, dood).<br>
Nothing else has changed and OBS 31 works with this plugin just fine after building.<br>


If you wonder where to get the data folder, it's here (relative to the project dir) `/rundir/RelWithDebInfo/obs-plugins/obs-plugins/obs-pulseaudio-app-capture/data`