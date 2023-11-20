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
