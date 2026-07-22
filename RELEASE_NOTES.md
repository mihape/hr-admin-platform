# HR Admin Platform 0.3.8

## Highlights

- The sidebar can be collapsed and restored, giving wide tables and settlement views more working space.
- Invoice month tabs now show the newest month first on the left, with older months to the right.
- Utilities/rent printing now creates a client-facing A4 monthly settlement sheet instead of printing the full admin screen.
- Keeps all v0.3.7 invoice focus, due-date filter, reporting, export, fleet, utilities/rent, and decimal-input improvements.

## Recommended release asset

Upload this as the main GitHub Release installer:

`release-assets/HR.Admin.Platform.Setup.0.3.8.exe`

It starts with an empty local database on a fresh machine. Existing users can switch to a NAS/shared data file from Settings.

## Demo asset

Optional internal testing asset:

`release-assets/HR.Admin.Platform.Setup.0.3.8.Demo.exe`

This build starts with fictional sample data. Do not use it as the default public download.

## Summary

Local-first Windows desktop admin application for invoices, fleet records, attendance sheets, and utilities/rent settlements. Data can be stored locally or pointed to a NAS/shared JSON file; no backend server is required.

## Installation

1. Download `HR.Admin.Platform.Setup.0.3.8.exe`.
2. Run the installer.
3. Choose the installation directory.
4. Launch the app at the end of setup or from the Start menu.

## Existing installation note

Reinstalling the app may keep the existing local user data file. This is intentional to avoid accidental data loss.

## Verification

SHA256 checksums are available in `CHECKSUMS.txt`.

## Magyar összefoglaló

Windows desktop admin alkalmazás számlák, flotta, jelenlét és rezsi/albérlet nyilvántartására. A 0.3.8 kiadás a napi használatot javítja: bezárható oldalsó menü, frissebb hónapokkal induló számla hónapválasztó és ügyfélnek átadható rezsi/albérlet elszámolási nyomtatás. Az adatok alapból helyben tárolódnak, de Beállításokból közös NAS/hálózati JSON adatfájl is választható. A default release üresen indul, a demo telepítő csak fiktív mintaadatokkal való teszteléshez készült.
