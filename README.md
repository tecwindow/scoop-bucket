# TecWindow Scoop Bucket

[![Tests](https://github.com/tecwindow/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/tecwindow/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/tecwindow/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/tecwindow/scoop-bucket/actions/workflows/excavator.yml)

Official [Scoop](https://scoop.sh) bucket for **TecWindow** open-source Windows applications.

## Usage

Add the bucket to Scoop:

```pwsh
scoop bucket add tecwindow https://github.com/tecwindow/scoop-bucket
```

Install an application:

```pwsh
scoop install tecwindow/a11yadbui
scoop install tecwindow/albayan
```

## Available Packages

| Package | Description | Upstream Repository |
| :--- | :--- | :--- |
| `a11yadbui` | Accessible desktop GUI for Android Debug Bridge (ADB) | [tecwindow/A11yAdbUI](https://github.com/tecwindow/A11yAdbUI) |
| `albayan` | Accessible Islamic application for reading the Quran, Tafsir, Hadith, and Azkar | [tecwindow/albayan](https://github.com/tecwindow/albayan) |

## Contributing

To contribute updates or new manifests, please follow the [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) guidelines.
