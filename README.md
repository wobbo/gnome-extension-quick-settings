# Wobbo Quick Settings v1.0

A GNOME Shell 48 extension that simplifies the Quick Settings menu by hiding selected built-in controls and status icons.

<img width="502" height="444" alt="image" src="https://github.com/user-attachments/assets/39982a23-2f26-4597-a0e4-408cbdea34af" />


## Features

- Hide the Airplane Mode, Power Mode and Night Light buttons.
- Hide the airplane and night-light status icons in the top panel.
- No changes to hardware, services, power profiles or dconf settings.
- Restore native visibility when the extension is disabled.
- Leave the calendar and notification menu unchanged.

## Installation

Download `wobbo-quick-settings@wobbo.org.zip` and run the following command from the download directory:

```bash
wget https://github.com/wobbo/gnome-extension-quick-settings/releases/download/v1.0/wobbo-quick-settings@wobbo.org-v1.0.zip
gnome-extensions install --force wobbo-quick-settings@wobbo.org-v1.0.zip
```

Log out and back in, then enable the extension:

```bash
gnome-extensions enable wobbo-quick-settings@wobbo.org
```

## Compatibility

GNOME Shell 48. Other Shell versions are not declared as supported.

## License

GPL-3.0-or-later, as declared in the extension source.
