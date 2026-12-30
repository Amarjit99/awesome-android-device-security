# Awesome Android Device Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, documentation and guides for securing and managing Android devices — for individuals, groups and organizations.

Android devices hold personal photos, work data, banking apps and company secrets on the same phone. This list collects the best resources to understand Android device security and management: official Android Enterprise documentation, open-source MDM platforms, security testing tools, and practical checklists.

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Official Documentation](#official-documentation)
- [Device Management Modes](#device-management-modes)
- [Open-Source MDM Platforms](#open-source-mdm-platforms)
- [Sample & Reference Apps](#sample--reference-apps)
- [Security Testing Tools](#security-testing-tools)
- [Security Standards & Guides](#security-standards--guides)
- [Device Security Checklist](#device-security-checklist)
- [Related Lists](#related-lists)

## Official Documentation

- [Android Enterprise device management overview](https://source.android.com/docs/devices/admin) - How Android Enterprise works: device policy controllers (DPC), fully managed devices and work profiles, straight from AOSP.
- [Android Management API — enroll and provision a device](https://developers.google.com/android/management/provision-device) - Google's cloud API (AMAPI) for managing devices: enrollment tokens, QR/NFC/zero-touch provisioning, work profile vs fully managed.
- [Android Security Bulletins](https://source.android.com/docs/security/bulletin) - Official index of Android security bulletins; use it to see which vulnerabilities each security patch level fixes and check whether a device is up to date.

## Device Management Modes

Android has three practical levels of control. Choosing the right one is the most important decision in any device security setup:

| Mode | Who owns the device | What can be controlled | Typical use |
| --- | --- | --- | --- |
| **Personal (no management)** | User | App-level settings only | Single user securing their own phone |
| **Work profile (profile owner)** | User or company | Work apps and work data only; personal side stays private | BYOD, company-owned personally-enabled (COPE) |
| **Fully managed (device owner)** | Company | The whole device: apps, policies, kiosk mode, wipe | Company phones, kiosks, POS terminals, field devices |

Key facts:

- A work profile keeps work and personal data separate; management policies apply to the work profile only.
- Fully managed mode must be set up during out-of-box setup or after a factory reset, and should only be used on organization-owned devices.
- Enrollment methods include QR code, NFC, zero-touch enrollment and enrollment tokens.

## Open-Source MDM Platforms

- [Headwind MDM](https://github.com/h-mdm/hmdm-docker) - Android-first MDM with an Apache 2.0 community edition: QR enrollment, group policies, app deployment, kiosk mode and a REST API. Self-hostable with Docker.
- [Fleet](https://github.com/fleetdm/fleet) - Open-core device management (MIT core) for macOS, Windows, Linux, iOS and Android, with GitOps-based configuration.

> Note: older projects such as Flyve MDM and OneMDM are archived/unmaintained. Do not start a new deployment on them — they no longer receive security fixes for new Android versions.

## Sample & Reference Apps

- [TestDPC](https://github.com/googlesamples/android-testdpc) - Google's sample device policy controller. Set up a work profile or device owner on a test device and try policies, app restrictions and security settings before building your own DPC.

## Security Testing Tools

- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - All-in-one mobile app security framework: static and dynamic analysis, malware analysis and API testing for Android/iOS.
- [jadx](https://github.com/skylot/jadx) - Dex to Java decompiler. See exactly what an attacker can read inside your APK.
- [Apktool](https://github.com/iBotPeaches/Apktool) - Reverse-engineer Android APK files: decode resources and smali, rebuild modified packages.
- [Frida](https://github.com/frida/frida) - Dynamic instrumentation toolkit: hook running apps to test runtime behavior, certificate pinning and root detection.

## Security Standards & Guides

- [OWASP Mobile Application Security (MAS)](https://mas.owasp.org/) - The definitive reference: MASVS (what "secure" means), MASTG (how to test it) and the MAS Checklist.
- [OWASP DevSecOps Guideline — Mobile Application Security Testing](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-4-Test/2-4-3-Mobile-Application-Security-Test/) - How MASVS/MASTG fit into a DevSecOps pipeline, with testing profiles (L1, L2, R, P).

## Device Security Checklist

A practical baseline for any Android device, personal or managed:

- [ ] Screen lock with PIN/password/biometric, short auto-lock timeout
- [ ] Latest Android version and security patch installed; automatic updates on
- [ ] Google Play Protect enabled; install apps only from trusted sources
- [ ] Developer options and USB debugging off on production devices
- [ ] Device encryption on (default on modern Android)
- [ ] Find My Device / remote lock and wipe enabled
- [ ] Work and personal data separated (work profile) on BYOD devices
- [ ] App permissions reviewed; location/camera/microphone only where needed
- [ ] Backup enabled and tested — a backup you never restored is a guess
- [ ] For organizations: enrollment, policy enforcement, lost-device wipe and offboarding process documented

## Related Lists

- [awesome-frida](https://github.com/dweinstein/awesome-frida) - Curated Frida resources for dynamic analysis.
- [awesome.re](https://awesome.re) - The index of all awesome lists.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work.
