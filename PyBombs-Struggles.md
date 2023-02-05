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