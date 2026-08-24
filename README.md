# LibreSprite Portable

LibreSprite Portable is a **PortableApps.com Format** package of the official LibreSprite Windows x86_64 v1.1 stable release. It can be installed to a local folder, removable drive, or cloud-synchronized directory and launched without a conventional system installation.

The package uses the official PortableApps.com Format 3.9, Launcher Generator 2.2.9, and Installer 3.9.18. It is a **community-built package using official PortableApps.com tools** and is not an official listing in the PortableApps.com App Directory.

## Download

The packaged installer is:

```text
LibreSpritePortable_1.1.paf.exe
```

Its SHA-256 checksum is:

```text
5cfc1e408d8b534e0b3c7d268ba608f4e812f54e9922b37e77fc1c1458c4529e
```

## Installation

Open `LibreSpritePortable_1.1.paf.exe` and select the folder where the portable application should be installed. The installer will create a `LibreSpritePortable` directory containing the application launcher, program files, portable data directory, help documentation, and source/license notices.

After installation, run `LibreSpritePortable.exe` from the package directory. The package requires a **64-bit Windows operating system** and does not require administrator privileges.

## Portability behavior

LibreSprite normally stores user settings and palettes in `%APPDATA%\\LibreSprite`. The portable launcher temporarily maps the package's `Data\\LibreSprite` directory to that runtime location while LibreSprite is running. When LibreSprite closes, the launcher returns the data to the portable package.

The launcher is configured to support moving the package to another directory, changing drive letters, and running from UNC paths. Application binaries remain under `App\\LibreSprite`; user data is kept separately under `Data` so it is not lost during upgrades.

## Included release

The package contains the official LibreSprite `v1.1` Windows x86_64 release asset:

```text
libresprite-development-windows-x86_64.zip
```

LibreSprite v1.2 was not selected because the official release page marks it as a pre-release. The package therefore uses the latest stable official Windows release available at build time.

LibreSprite is distributed under the **GNU General Public License version 2**. The complete license text is included at `Other\\Source\\LibreSprite-LICENSE.txt`.

## Source versions and official resources

| Component | Version | Official resource |
|---|---:|---|
| LibreSprite Windows x86_64 | 1.1 stable | [LibreSprite v1.1 release](https://github.com/LibreSprite/LibreSprite/releases/tag/v1.1) |
| PortableApps.com Format | 3.9 | [Format specification](https://portableapps.com/development/portableapps.com_format) |
| PortableApps.com Launcher | 2.2.9 | [Launcher product page](https://portableapps.com/apps/development/portableapps.com_launcher) |
| PortableApps.com Installer | 3.9.18 | [Installer product page](https://portableapps.com/apps/development/portableapps.com_installer) |
| PortableApps.com Application Template | 3.9.2 | [Official template download](https://downloads.sourceforge.net/portableapps/PortableApps.com_Application_Template_3.9.2.zip) |

The official LibreSprite project and its source code are available in the [LibreSprite repository](https://github.com/LibreSprite/LibreSprite). Support for the project is available through [LibreSprite's Liberapay page](https://liberapay.com/LibreSprite/).

## SHA-256 checksums

| Artifact | SHA-256 |
|---|---|
| `LibreSpritePortable_1.1.paf.exe` | `5cfc1e408d8b534e0b3c7d268ba608f4e812f54e9922b37e77fc1c1458c4529e` |
| Official LibreSprite source ZIP | `b6b078a8342a20277b16cae4aa6b880ffced7db1f1b8bd5d0387193a7c3fe43d` |
| PortableApps.com Launcher 2.2.9 | `7bc93e47b885d5e953fa2082a2e65169ae98128026ac4d747f774a23bd01345b` |
| PortableApps.com Installer 3.9.18 | `8dc84002f08ae7bf31dd2f422f6f173b6b8ba2371fd508a9876e13f2eb6ef75a` |

## Validation

The final installer passed a 7-Zip integrity test. Its extracted contents included the expected PortableApps.com directory structure, launcher, metadata, official LibreSprite executable, application icons, and license files, with no template placeholder files remaining.

The launcher was tested under Wine with LibreSprite's `--help` option and exited successfully with code 0. The same test passed when the package was extracted under a path containing spaces and launched from a different working directory. Portable settings were created under `Data\\LibreSprite`, and no LibreSprite data remained in the test host's `%APPDATA%` directory after exit.

## Package structure

```text
LibreSpritePortable/
├── App/
│   ├── AppInfo/
│   │   ├── Launcher/LibreSpritePortable.ini
│   │   ├── appicon.ico
│   │   └── appinfo.ini
│   ├── LibreSprite/
│   └── Readme.txt
├── Data/
├── Other/
│   └── Source/
├── LibreSpritePortable.exe
└── help.html
```

## References

1. [PortableApps.com Format specification](https://portableapps.com/development/portableapps.com_format)
2. [PortableApps.com Launcher manual](https://portableapps.com/manuals/PortableApps.comLauncher/)
3. [PortableApps.com Launcher release checklist](https://portableapps.com/manuals/PortableApps.comLauncher/topics/checklist.html)
4. [PortableApps.com Launcher 2.2.9](https://portableapps.com/apps/development/portableapps.com_launcher)
5. [PortableApps.com Installer 3.9.18](https://portableapps.com/apps/development/portableapps.com_installer)
6. [LibreSprite v1.1 release](https://github.com/LibreSprite/LibreSprite/releases/tag/v1.1)
7. [LibreSprite official repository](https://github.com/LibreSprite/LibreSprite)
8. [PortableApps.com Application Template 3.9.2](https://downloads.sourceforge.net/portableapps/PortableApps.com_Application_Template_3.9.2.zip)
9. [Support LibreSprite development](https://liberapay.com/LibreSprite/)
