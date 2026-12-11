# Building and Testing

These instructions are for illustrative purposes only as they show my method. The build process can take hours.

## Introduction

This tool is designed to be built and run on Armel Debian on an ARMv7(-a) CPU. It requires the 'librunt' and 'keystone' git repositories as well as other dependencies.

## Installation

To set up the project, clone the repo:

```bash
git clone https://github.com/mbeardwell/arm-fp-emu.git
cd arm-fp-emu
```

## Build instructions

1. Install dependencies

```
git submodule update --init --recursive
bash install-dependencies.sh
```

_Note: The script automates installation but does not guarantee robustness or safety._

2. Build

```bash
make librunt
make keystone
make arm-fp-emu
make build-tests
```

This can take hours which is why each must be made separately. If something goes wrong building one, less progress is lost restarting at the point of failure. I did not think of a good solution to this at the time of writing.
    
## Testing

To run tests:

```bash
make test
```

This will run something of the form

```bash
LD_LIBRARY_PATH=[...]/lib LD_PRELOAD=./build/arm-fp-emu.so ./tests/build/vadd10 10
```

LD\_LIBRARY\_PATH is necessary for how I'm using Keystone, but Keystone could technically be used in a way that removes the need to use this environment variable.
