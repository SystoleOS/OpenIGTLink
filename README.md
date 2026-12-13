# OpenIGTLink — SystoleOS fork

This is **not** the official OpenIGTLink repository.  It is the [SystoleOS](https://github.com/SystoleOS/guix-systole) fork of [openigtlink/OpenIGTLink](https://github.com/openigtlink/OpenIGTLink), the OpenIGTLink protocol library.

SystoleOS packages OpenIGTLink in the [guix-systole](https://github.com/SystoleOS/guix-systole) Guix channel.  This fork is where the patches the channel applies are kept as git commits, on top of the exact upstream commit the package builds, so that they can be reviewed, rebased onto new upstream versions and contributed back upstream.

## Branches

guix-systole currently packages upstream OpenIGTLink without patches, so this fork has no active patch branch.

Branches under `archive/` are superseded patch branches, kept for their history.  Other branches come from upstream.

## Contributing

Changes that make sense for everyone belong upstream: open them against [openigtlink/OpenIGTLink](https://github.com/openigtlink/OpenIGTLink).  Issues with the SystoleOS packaging go to [guix-systole](https://github.com/SystoleOS/guix-systole/issues).
