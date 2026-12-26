# A private house in 3D

This repository serves a personal, password-protected 3D model of a home. It is not an open-source project.

- **Everything about the house is encrypted.** The model, pictures, plans and settings in `data/` can only be read with the password. File names are scrambled too.
- **The password never leaves your browser.** It is turned into the key on your own device, and nothing is sent to a server.
- **What is readable** is the viewer: a general program for walking through 3D rooms, which holds nothing about this house.

If you were given the password, open the site and enter it. If not, there is nothing here to see. Please do not copy or share what you find.

## How the lock works

| Step | Method |
|---|---|
| Password to key | PBKDF2 with SHA-256, 1,000,000 rounds, random salt |
| Files | AES-256-GCM, each with its own nonce and bound to its own path |
| File names | HMAC-SHA-256 of the path |
| Private link | the owner can hand out a link with the password behind its `#`; browsers do not send that part to the web host, and the page takes it out of the address at once |
| Remembering a device | after the first time, a key the browser can use but not reveal stays on that device; "Lock this house again" under More removes it |
| Keeping the files | what was downloaded stays in the browser, still encrypted, so the next visit hardly loads anything; "Lock this house again" removes that too |

## Rights

All rights reserved, see [LICENSE](LICENSE). The libraries inside the viewer keep their own licences, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
