---
title: Your device is already capable. Unlock it.
eyebrow: Download Entropy
secondary:
  label: Explore the source
flow:
  os_label: Operating system
  installation_label: Installation and launch
  loading: Finding the latest release on GitHub…
  ready: Latest release · Version {version} · {architecture} · {size}
  unavailable: This release has no matching build for {platform}. View all assets on GitHub.
  error: Release details could not be loaded. You can still open GitHub Releases.
  unknown: A supported desktop operating system was not detected. Choose one above or view all releases.
  detected: "Detected: {platform}"
  selected: "Selected: {platform}"
  action_loading: Open GitHub Releases
  action_releases: View all releases
  release_notes: What's new
  noscript: JavaScript is unavailable, so automatic system detection is off. Choose a build on GitHub Releases.
platforms:
  - id: linux
    name: Linux
    build_title: Entropy for Linux
    action_label: Download AppImage
    variant_label: Package format
    architecture_label: Architecture
    architectures:
      - id: x86_64
        name: Intel / AMD · x86_64
      - id: aarch64
        name: ARM · aarch64
    variants:
      - id: appimage
        name: AppImage · portable
        action_label: Download AppImage
        instruction: Download the AppImage, make it executable with the command below, and run it. If the device is not detected, install suitable udev rules for the Vial/HID device and reconnect it.
        command: chmod +x entropy-*.AppImage
      - id: deb
        name: DEB · Debian / Ubuntu
        action_label: Download DEB
        instruction: |-
          1. Download the DEB using the button above.
          2. Open a terminal in the folder containing the downloaded file and run:

             `sudo apt install ./entropy-*.deb`

          3. Confirm the installation and wait for it to finish. Reconnect your keyboard, then open Entropy from the applications menu or run:

             `entropy`

          APT installs the required dependencies. Device access rules (udev) are included in the package; you do not need to install them separately.

          **Updates:** quit Entropy, download the new DEB, and repeat the installation command. You do not need to uninstall the previous version.

          The asterisk matches the version number and architecture. If the folder contains several Entropy packages, use the exact filename of the one you want to install.
      - id: rpm
        name: RPM · Fedora / openSUSE
        action_label: Download RPM
        instruction: |-
          1. Download the RPM using the button above and open a terminal in the folder containing the file.
          2. Run the command for your distribution.

             **Fedora:**

             `sudo dnf install ./entropy-*.rpm`

             **openSUSE:**

             `sudo zypper install ./entropy-*.rpm`

          3. Confirm the installation and wait for it to finish. Reconnect your keyboard, then open Entropy from the applications menu or run:

             `entropy`

          The package manager installs the required dependencies. Device access rules (udev) are included in the package.

          **Updates:** quit Entropy, download the new RPM, and repeat the command for your distribution. You do not need to uninstall the previous version.

          The asterisk matches the version number and architecture. If the folder contains several Entropy packages, use the exact filename of the one you want to install.
      - id: arch
        name: Arch · pkg.tar.zst
        action_label: Download Arch package
        instruction: |-
          1. Download the Arch package using the button above. Do not unpack the .pkg.tar.zst file.
          2. Open a terminal in the folder containing the file and run:

             `sudo pacman -U ./entropy-*.pkg.tar.zst`

          3. Confirm the installation and wait for it to finish. Reconnect your keyboard, then open Entropy from the applications menu or run:

             `entropy`

          Pacman installs the required dependencies from your configured repositories. Device access rules (udev) are included in the package.

          **Updates:** quit Entropy, download the new package, and repeat the same command. You do not need to uninstall the previous version.

          The asterisk matches the version number and architecture. If the folder contains several Entropy packages, use the exact filename of the one you want to install.
  - id: windows
    name: Windows
    build_title: Entropy for Windows
    architecture: x86_64
    action_label: Download EXE
    instruction: Download and run the portable EXE. Because the build is unsigned, Windows SmartScreen may ask you to confirm.
  - id: macos
    name: macOS
    build_title: Entropy for macOS
    action_label: Download DMG
    variant_label: Mac architecture
    variants:
      - id: arm64
        name: Apple Silicon · arm64
      - id: x86_64
        name: Intel · x86_64
    instruction: |-
      **Homebrew:** install Entropy from Ergohaven's tap. Homebrew selects the build for your Mac.

      `brew install --cask ergohaven/tap/entropy`

      **Manual DMG installation:**

      1. Download and open the DMG for your Mac.
      2. Drag Entropy.app onto Applications, eject the image, and launch Entropy from Applications.
      3. If macOS blocks it, open **System Settings → Privacy & Security → Open Anyway** and confirm.

      **Text Expander:** allow Accessibility and Input Monitoring, then quit with ⌘Q and reopen.

      **Updates:** quit Entropy with ⌘Q. For a manual installation, replace the app with the new DMG copy. Keep existing permission grants. For a Homebrew installation, run:

      `brew upgrade --cask ergohaven/tap/entropy`

      The app uses a project self-signed certificate and is not notarized by Apple.
  - id: other
    name: Other / not sure
    build_title: All Entropy builds
    action_label: View all releases
    instruction: Open GitHub Releases and choose the asset that matches your system.
---

Choose a build, connect a Vial-compatible device, and start with the layout already stored in its firmware.\
No account, no cloud, no lock-in.
