# WELABS Document Portal

Single-page portal for the WELABS team: username/password sign-in and uploads to the shared WELABS OneDrive folder
(Microsoft Graph, OAuth 2.0 + PKCE, no server).

Live site: https://aabuelezz85.github.io/welabs-portal/

- User accounts are in the `USERS` list in `index.html` (salted PBKDF2-SHA256 hashes only).
- The OneDrive share link is encrypted per user (AES-GCM, key derived from the user's password).
- Direct upload needs `CONFIG.clientId` set to the Microsoft Entra app (SPA redirect URI = the live site URL).

Last updated: 2026-12-20
