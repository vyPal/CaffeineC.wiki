# Install on Windows (WIP)
## Installing tools
I have not (yet) confirmed that this method works, but I don't see any reason for it not to.
### Using Chocolatey
If you do not yet have Chocolatey installed, you can [follow their guide](https://chocolatey.org/install) to install it on your system.
Bur if you do, it should be as easy as running these three commands (if you already have any of these installed a different way, you can skip them):
```bash
choco install llvm --version 17.0.5 -y
choco install mingw --version 12.2.0.03042023 -y
choco install golang --version 1.21.4 -y
```
This will install the (currently) latest versions of llvm and golang, and install a slightly older version of mingw (gcc), because the latest versions don't seem to work.
## Installing CaffeineC compiler
I don't make any prebuilt binaries yet (amybe sometime in the future), so you will have to clone the repository and run `go build ./src` from the root folder to build the executable. 
# Install on Linux
Linux is really the only OS that I've tested this on, so it's the only one that I have confirmed to work.
## Installing tools
For CaffeineC, you don't need much besides the compiler itself.

The only other required tools are:
- GCC
- LLVM

You should probably already have GCC installed by default (idk really, depends on distro).
If you don't, run this if you are on a debian based distro: `sudo apt install build-essential`

LLVM probably won't be installed by default, so you can try running `bash -c "$(wget -O - https://apt.llvm.org/llvm.sh)"` on a debian based system. I use fedora, for me it was enough to do `sudo dnf install llvm`.
## Installing CaffeineC compiler
I don't make any prebuilt binaries yet (amybe sometime in the future), so you will have to clone the repository and run `go build ./src` from the root folder to build the executable. 
