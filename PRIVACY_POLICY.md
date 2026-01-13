# Privacy Policy for Somali Translator

**Last Updated: January 2026**

**Developer: Khalid**

## Overview

Somali Translator ("the Extension") is a browser extension that helps users translate web content to Somali. This privacy policy explains how we handle information when you use our Extension.

## Information We Collect

### Information We DO NOT Collect

- We do NOT collect personal identification information
- We do NOT collect browsing history
- We do NOT track which websites you visit
- We do NOT store your translations on our servers
- We do NOT use analytics or tracking services
- We do NOT sell any data to third parties

### Information Processed Locally

The Extension processes the following information **locally on your device only**:

1. **Page Content**: Text content from webpages is processed locally to identify translatable content
2. **User Preferences**: Your settings (highlight preferences, translation mode) are stored locally in your browser using Chrome's storage API

### Information Sent to Third Parties

When you request a translation, the text you choose to translate is sent to **Google Translate API** for translation processing. This is the only external data transmission that occurs.

**Google Translate API**: 
- Text is sent securely via HTTPS
- Google's privacy policy applies to this data: https://policies.google.com/privacy
- We have no control over Google's data handling practices

## How We Use Information

- **Translation**: Text is sent to Google Translate API solely to provide you with Somali translations
- **Settings**: Your preferences are stored locally to remember your choices between sessions

## Data Storage

All user preferences are stored locally on your device using Chrome's `storage.local` API. This data:
- Never leaves your device
- Is not accessible to us or any third party
- Can be cleared by removing the extension or clearing browser data

## Data Retention

- **Local settings**: Retained until you uninstall the extension or clear browser data
- **Translation text**: Not retained; sent to Google Translate API only during active translation requests

## Third-Party Services

### Google Translate API

We use Google Translate API to provide translation services. When you translate text:
- The text is sent to Google's servers
- Google may log and process this data according to their privacy policy
- We recommend reviewing Google's privacy policy: https://policies.google.com/privacy

## Children's Privacy

The Extension does not knowingly collect any personal information from children. The Extension is designed for general audiences and does not target children under 13.

## Security

We implement appropriate security measures:
- All API communications use HTTPS encryption
- No personal data is collected or stored on external servers
- Local storage uses Chrome's secure storage API

## Your Rights

You have the right to:
- **Access**: All your data is stored locally and accessible through your browser
- **Delete**: Uninstall the extension to remove all locally stored data
- **Control**: Adjust settings at any time through the Extension popup

## Changes to This Policy

We may update this privacy policy from time to time. Changes will be reflected in the "Last Updated" date at the top of this policy. Continued use of the Extension after changes constitutes acceptance of the updated policy.

## Open Source

This Extension is open source. You can review the complete source code to verify our privacy practices.

## Contact

If you have questions about this privacy policy, please:
- Open an issue on our GitHub repository
- Contact us at: [your-email@example.com]

## Permissions Justification

The Extension requests the following permissions:

| Permission | Purpose |
|------------|---------|
| `activeTab` | Read page content to identify text for translation and inject translated content |
| `storage` | Save your preferences locally (translation mode, highlight settings) |
| `contextMenus` | Add "Translate to Somali" option when you right-click |
| `host_permissions` (translate.googleapis.com) | Send text to Google Translate API for translation |

---

**Summary**: Somali Translator respects your privacy. We don't collect personal data, don't track you, and only send text to Google Translate when you explicitly request a translation. All preferences are stored locally on your device.
