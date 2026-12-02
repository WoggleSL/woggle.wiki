# Building for macOS

> [!WARNING]
> Woggle only publishes Linux and Windows builds. This guide comes from Halloy and is untested for Woggle.

This guide explains how to build the Woggle `.app` for macOS. If you want to install a signed release version of Woggle on macOS, then you should consult the [Installation](Installation) documentation instead.

## Prerequisites

- **macOS 11.0 or later**
- [**Latest Rust toolchain**](https://www.rust-lang.org/tools/install)
- **Xcode Command Line Tools** (`xcode-select --install` or <https://developer.apple.com/download/all/>)

## Steps

1. **Clone the Repository**

   If you haven’t already, clone the Woggle repository:

   ```sh
   git clone https://github.com/WoggleSL/woggle.git
   cd woggle
   ```

2. **Run the Build Script**

   Execute the `build-macos` script:

   ```sh
   ./scripts/build-macos.sh
   ```

   This script will:
   - Build the Woggle binary for both `x86_64` and `aarch64` architectures.
   - Combine them into a universal binary using `lipo`.
   - Copy the binary and resources into a macOS `.app` bundle template located at `assets/macos/Woggle.app`.
   - Place the `.app` bundle in `target/packaging/macos`.

3. **Locate the Built Application**

   After the script completes, you’ll find the generated `.app` bundle at:

   ```
   target/packaging/macos/Woggle.app
   ```
