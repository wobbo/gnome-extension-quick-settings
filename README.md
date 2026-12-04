# Wobbo GNOME Extensions

Two independent extensions for GNOME Shell 48, designed for Debian and Raspberry Pi OS with GNOME.

## Wobbo Calendar Layout v1.0

- Two-column calendar and notification layout.
- Reorder cards with drag and drop.
- Open GNOME Calendar on the selected date.
- Preserve the aspect ratio of media artwork.
- Automatic menu resizing and scrolling.

[Download ZIP](wobbo-calendar-layout@wobbo.org-v1.0.zip)

## Wobbo Quick Settings v1.0

- Hide the Airplane Mode, Power Mode and Night Light buttons.
- Hide the airplane and night-light status icons.
- Leave the underlying GNOME settings and functionality unchanged.

[Download ZIP](wobbo-quick-settings@wobbo.org.zip)

## Installation

Download the desired ZIP file and run the corresponding command from the download directory:

```bash
gnome-extensions install --force wobbo-calendar-layout@wobbo.org-v1.0.zip
gnome-extensions install --force wobbo-quick-settings@wobbo.org.zip
```

Log out and back in, then enable the installed extension(s) using the Extensions app or the following commands:

```bash
gnome-extensions enable wobbo-calendar-layout@wobbo.org
gnome-extensions enable wobbo-quick-settings@wobbo.org
```

Each extension can be installed and enabled independently.

## Compatibility

- GNOME Shell 48
- Debian 13 (Trixie) and Raspberry Pi OS with GNOME
- Other GNOME Shell versions are not listed as supported.

## License

See the original license information included in the extensions.
