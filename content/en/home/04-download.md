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
    architecture: x86_64
    action_label: Download AppImage
    variant_label: Package format
    variants:
      - id: appimage
        name: AppImage · portable
        action_label: Download AppImage
        instruction: Download the AppImage, make it executable with the command below, and run it. If the device is not detected, install suitable udev rules for the Vial/HID device and reconnect it.
        command: chmod +x entropy-*.AppImage
      - id: deb
        name: DEB · Debian / Ubuntu
        action_label: Download DEB
        instruction: Install the DEB using your distribution's package manager, then launch Entropy from the applications menu. The package includes udev rules; reconnect the device after installation.
      - id: rpm
        name: RPM · Fedora / openSUSE
        action_label: Download RPM
        instruction: Install the RPM using your distribution's package manager, then launch Entropy from the applications menu. The package includes udev rules; reconnect the device after installation.
      - id: arch
        name: Arch · pkg.tar.zst
        action_label: Download Arch package
        instruction: Install the downloaded package with pacman, then launch Entropy from the applications menu. The package includes udev rules; reconnect the device after installation.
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
