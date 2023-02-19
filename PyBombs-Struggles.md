# UHD Installation
For some reason I am always struggling with PyBOMBs UHD installation from source. Here's a collection of random notes:

2023-02-04:

On Ubuntu 22.04 the clang (or gcc/g++) compiler is installed in /usr/bin/ where the CMAKE in the UHD recipe expects them to be in /usr/*local*/bin. To set CMAKE options using PyBombs add the following in the global or local config:
```
- packages:
    uhd:
      vars:
        config_opt: '-D CMAKE_CXX_COMPILER=/usr/bin/g++'
```

# LimeSuite and gr-limesdr installation
2023-02-19:

To install gr-limesdr and LimeSuiteGUI (for flashing images), make sure you are using gnuradio=3.8 by using the recipe gnuradio38 on prefix initialization. Then apt-get install freeglut3-dev and libwxgtk3.0-dev (or [libwxgtk3.0-gtk3-dev on Ubuntu 20.04](https://askubuntu.com/questions/1241217/package-libwxgtk3-0-dev-has-no-installation-candidate-on-ubuntu-20-04)). Finally install gr-limesdr using `pybombs install gr-limesdr`