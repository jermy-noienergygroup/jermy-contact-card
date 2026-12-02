# Jermy Tress contact card

A one-page contact card for Jermy Tress, Surveyor and On-Site Liaison at NOI Energy Group, in the NOI brand style. Scanning the QR code on a business card opens the page, and **Save contact** adds the details straight to the phone's contacts. There's no app, sign-up or tracking.

Live page: https://jermy-noienergygroup.github.io/jermy-contact-card/

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The page. Self-contained: brand colours, light and dark mode, Call / Text / WhatsApp / Email buttons. |
| `jermy-tress.vcf` | The contact file behind **Save contact** (vCard 3.0, with the NOI profile picture as the contact photo). |
| `qr/jermy-contact-qr.svg` | QR code for the live page, in brand navy, for print (business cards). |
| `qr/jermy-contact-qr.png` | The same QR code as a large PNG. |
| `assets/` | Logos, favicon, home-screen icon and the link-preview image. |

## Turning on the page

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. The page goes live at the address above within a minute or two.

## Updating details

Change the text in `index.html` and the matching lines in `jermy-tress.vcf`. In the `.vcf`, keep the Windows line endings (CRLF), and escape commas inside a value with `\,` (as in the `TITLE` line).

The QR code points at the page address, not at the details, so it never needs reprinting when the details change.
