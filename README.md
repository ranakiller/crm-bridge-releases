# CRM Bridge

A Chrome / Edge extension for the Nebras eCRM (`setup.nebraspk.com`). It keeps the CRM's lists in the browser, exports them as CSV / XLSX, answers **Nuskomate** and handles reservation requests from WhatsApp agent groups. It works only with that CRM and needs a CRM login.

**This repo hosts release downloads.** Get the newest build from [Releases](https://github.com/ranakiller/crm-bridge-releases/releases/latest).

## Installation

1. Download the `.zip` from [Releases](https://github.com/ranakiller/crm-bridge-releases/releases/latest) and unzip it into a folder you will keep.
2. Open `chrome://extensions` (or `edge://extensions`), switch on **Developer mode**, click **Load unpacked** and choose that folder.
3. Open the extension. Nuskomate is already allowed; other extensions go in *Allowed extension IDs*.
4. If the browser does not fill the CRM login form by itself, save the CRM username and password in the extension.
5. Click **Start** and leave the CRM tab open, best in its own window.

For WhatsApp, also install the [Nuskomate WhatsApp Bridge](https://github.com/ranakiller/wa-campaigns-releases/releases/latest). Changing reservations in the CRM and sending WhatsApp messages stay switched off until you switch them on.

## Updating

Download the new `.zip`, replace the files in the same folder and press the reload button on the extensions page. Your data and settings stay.
