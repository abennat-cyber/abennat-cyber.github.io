<!--
  README.md
  What: Overview of this repository.
  Why: Tesla's Fleet API requires the app's public key to be reachable at a fixed
  public URL. This repository exists only to serve that one file.
-->
# abennat-cyber.github.io

This repository hosts the **public key** for the personal Tesla Fleet API app
**Botti Home Climate**, which lets the owner's assistant precondition his own car.

## Why the file is at a fixed path

Tesla fetches the key from:

```
https://abennat-cyber.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

That URL is the app's registered origin, so two things must stay true:

- This repository must stay **public** (Tesla fetches the key unauthenticated).
- The repository must stay named **`abennat-cyber.github.io`**, because that is the
  only name that gives GitHub Pages the bare root domain. Renaming it or moving the
  key into a differently named repository breaks command signing.

## What's in here

| Path | What it is | Why it's here |
|---|---|---|
| `.well-known/appspecific/com.tesla.3p.public-key.pem` | EC (prime256v1) public key | Tesla verifies signed vehicle commands against it. |
| `.nojekyll` | Empty marker file | Jekyll skips dot-folders, which would hide `.well-known`. |
| `index.html` | Small landing page | Explains what the domain is for. |

## Security

- Only the **public** key belongs here. It is not a secret and is safe to publish —
  that is the point of it.
- The private key, client secret, access and refresh tokens stay outside this
  repository, on the machine that signs the commands.
- No notes, scripts, addresses, coordinates or location data belong in this
  repository. It is public, and GitHub keeps every version of every file forever,
  so anything committed here is effectively permanent.
