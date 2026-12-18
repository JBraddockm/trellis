# Trellis

Trellis brings system-wide TLS 1.3 support and OAuth2 account integration to BlackBerry 10.

The project aims to restore compatibility with modern web services and email providers while preserving existing operating system functionality.

![Trellis Device Setup](screenshot-device-setup.png)

Trellis is currently in the testing phase. Given the scope of the system-level changes, extensive testing across different BlackBerry 10 devices and OS versions is required to ensure stability and compatibility.

## Installation and Important Notes

- **Installation:** Simply install the `.bar` file. The app automatically downloads the required libraries and configures your device. There is no need to install the libraries manually.
- **Gmail and Outlook:** You need to use [ChromeBerry](https://barinstaller.online/?cat=Browsers) to complete the OAuth2 sign-in process. If Outlook asks you for a passkey, click Cancel. If you encounter an error in the browser, try refreshing the page — it usually goes through. The app also needs to restart PIM, which may take a little while depending on your device, particularly after a reboot.
- **After a reboot:** Once you receive the root notification, Trellis will automatically re-enable TLS 1.3 and OAuth2 support. Give Hub, Contacts and Calendar some time to settle.
- **Gmail warning notifications:** Gmail users will receive a warning notification after a reboot. This happens because the system initially defaults to its built-in OAuth2 credentials, which Google blocks. Once Trellis finishes its setup, Gmail, Contacts and Calendar should resume working normally.
- **Other email providers:** OAuth2 support is not limited to Gmail and Outlook.
- **Troubleshooting:** If something doesn't seem right, open **Device Setup** in Trellis. It will indicate whether there is a problem with your setup.

## Patched Libraries

The versions of OpenSSL and libcurl used by Trellis are not standard upstream builds. Both contain BlackBerry 10-specific patches to maintain compatibility with various system components and services across the device, including SSH, Wi-Fi captive portals, WebDAV and other HTTP servers running on the device.

The goal is to introduce system-wide TLS 1.3 support without breaking existing functionality. This is also why testing is particularly important, as the changes extend well beyond the browser and Hub.

## Source Code and Documentation

Once the testing phase is complete, the following will be made available:

- The source code of Trellis.
- The source code of the patched libraries.
- A guide to configuring OAuth2 accounts for email providers other than Gmail and Outlook.

The current focus is on testing, stability and identifying any compatibility issues across the operating system.

## Distribution and Updates

The libraries should not be redistributed separately. Trellis should only be downloaded from the official download link provided below. The application will not be distributed through any app store.

Trellis supports self-updating, but automatic updates are disabled by default. They can be enabled in Settings. Alternatively, updates can be checked manually.

The app does not run a persistent background process. You do not need to keep Trellis open for TLS 1.3 or OAuth2 support to work.

## Download

[Download Trellis](https://github.com/JBraddockm/trellis/releases/tag/latest)

## Testing and Feedback

To help identify potential compatibility issues and regressions across different BlackBerry 10 devices, when submitting feedback, please include:

- BlackBerry device model.
- BlackBerry 10 OS version.
- Description of any issues or unexpected behaviour.
- Steps to reproduce the issue, where applicable.

Reports of successful installations and correctly functioning system services are equally valuable in assessing compatibility and stability across devices.

## Credits

Coming...
