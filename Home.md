![OSSIM Logo](https://github.com/ossimlabs/ossim/blob/master/ossim-logo.png)

Welcome to the OSSIM wiki! This page generally serves all ossimlabs repositories though each individual ossim-* repository may also have its own WIKI.

# Relationship between Repositories

The principal repository is [ossim](https://github.com/ossimlabs/ossim), containing not only the core classes but also the command line utility applications code as well as the cmake build system files and related scripts. This repository must be cloned first before attempting to work with other ossim-* repositories.

The remaining ossim-* repositories are independent of each other and can be cloned in any order. However, it will be necessary to re-run the [build script (linux version)](https://github.com/ossimlabs/ossim/blob/master/scripts/linux/build.sh) or at least regenerate makefiles with the [cmake script (linux version)](https://github.com/ossimlabs/ossim/blob/master/cmake/scripts/ossim-cmake-config-LINUX.sh) before building. This must be done each time a new ossim-* repository is added to the ossimlabs build. For detailed build instructions, refer to this repo's [README]((https://github.com/ossimlabs/ossim/blob/master/README.md).