# Digital Detective Cloud

Digital Detective Cloud is a single-owner automation for the [Digital Detective YouTube channel](https://www.youtube.com/channel/UCFABBZHqcT-9fBRaZhDWx8g). It renders original educational short videos on a private GitHub repository's hosted workflow and uses the YouTube Data API to check the authorized channel and upload videos. It is not offered to other users.

[Privacy notice](#privacy-notice) · [YouTube channel](https://www.youtube.com/channel/UCFABBZHqcT-9fBRaZhDWx8g)

## Privacy notice

Updated 27 December 2026.

### Information accessed and purposes

The workflow requests the YouTube upload and read-only OAuth scopes. It uses the authorized channel identifier, upload history and video metadata to confirm the intended channel, avoid duplicate uploads, submit original videos, and verify publication. It does not request Gmail, Drive, contact, or payment information.

### Storage and processing

The OAuth client credentials and refresh token are stored as encrypted GitHub Actions secrets in the private production repository. GitHub-hosted runners use them to communicate with Google's OAuth and YouTube Data API endpoints. Publication receipts contain the episode identifier, video identifier, URL, date, visibility status and file hash. The production source, unpublished videos, and credentials are not included in this public documentation repository.

### Sharing and retention

The workflow uses Google and GitHub to perform the authorized publishing task. It does not sell Google user data or use YouTube account data for advertising or training an AI model. Preview artifacts are retained for 30 days; publication receipts are retained in the private repository to prevent duplicate uploads. The account owner can remove the credentials and receipts through the repository settings and revoke access through [Google Account connections](https://myaccount.google.com/connections).

### Control and contact

The account owner can disable the GitHub workflow, remove repository secrets, and revoke Google authorization at any time. For questions about this single-owner integration, contact the owner through the [Digital Detective channel](https://www.youtube.com/channel/UCFABBZHqcT-9fBRaZhDWx8g). Google data handling is also governed by the [Google Privacy Policy](https://policies.google.com/privacy) and [YouTube Terms of Service](https://www.youtube.com/t/terms).

This documentation is informational and does not grant public access to the publishing integration.
