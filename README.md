OS Install Guide

A clean, modern, single-file web application that provides interactive, step-by-step installation guides for Windows 11, Linux (Ubuntu / Fedora), macOS, ChromeOS Flex, and Other / Advanced setups (FreeBSD, Virtual Machines, Dual-Boot).

Everything runs directly in the browser with no backend, build step, or dependencies to install—just open os-install-guide.html and follow along.

Features

5 Comprehensive OS Guides — Dedicated tabs with per-OS accent themes for:

Windows 11 (Clean install via USB, TPM 2.0 / UEFI, OOBE)

Linux (Ubuntu LTS & Fedora Workstation, Live USB, dual-booting)

macOS (Recovery Mode, createinstallmedia bootable USB, APFS)

ChromeOS Flex (Reviving older PCs & Intel Macs)

Other / Advanced (Virtual Machines, FreeBSD ZFS, multi-boot EFI & Ventoy)

Interactive Checklists with Auto-Save — Check off steps as you go. Your progress is automatically saved in localStorage and tracked per OS with visual progress bars.

One-Click Copy Commands — Terminal commands and BIOS/OOBE tips include a quick Copy button.

Live Search — Filter steps within the active OS guide and entries in the Troubleshooting & FAQ section in real time.

BIOS / Boot Menu Key Cheat Sheet Modal — Quick-reference, searchable table for Dell, HP, Lenovo, ASUS, Acer, MSI, Gigabyte, and Apple hardware.

Troubleshooting & FAQ Accordion — Practical fixes for undetected USB drives, TPM 2.0 / Secure Boot errors, BitLocker prompts, missing GRUB bootloaders, and EFI sizing.

Dark / Light Mode — Toggle between light and dark themes; your preference is saved automatically.

Getting Started

Download or clone the repository containing os-install-guide.html.

Double-click os-install-guide.html (or drag it into any modern web browser such as Chrome, Firefox, Edge, or Safari).

Select an operating system card and start checking off steps!

Note: Styling is loaded via the Tailwind CSS CDN and Google Fonts (Inter and JetBrains Mono), so an internet connection is recommended on first load for the best visual experience.

Project Structure

.
├── os-install-guide.html   # Complete self-contained web app (HTML, CSS, JS)
└── README.md               # Project documentation


Customization

All guide content is stored inside clearly labeled JavaScript arrays in os-install-guide.html:

OS_GUIDES — Edit existing steps, requirements, tools, or add a new operating system tab.

BIOS_KEYS — Add or update manufacturer BIOS/UEFI and Boot Menu keys.

FAQS — Add or customize troubleshooting questions and answers.

Browser Storage

This app uses localStorage locally on your device to remember:

os_install_guide_progress_v1 — Checked/unchecked status for every installation step.

os_install_guide_theme — Your preferred theme (light or dark).

You can clear the active guide's progress at any time using the Reset Current Progress button inside the app.

Safety Disclaimer

Installing an operating system or modifying disk partitions can permanently erase data. Always back up important files before formatting or repartitioning any drive, and verify target drive letters/sizes carefully.

License

This project is open source and free to use, modify, and share.
