# Unmade team view

This repository serves the team sign-in page at `/team/`. Everything behind it is in `vault.json` and `live.bin`, encrypted with AES-256-GCM. The key comes from the team's sign-in through PBKDF2-SHA256 with 1,000,000 rounds. Nothing in this repository can be read without signing in.

The main Unmade laptop keeps this repository up to date automatically, always as a single commit. Don't edit it here: change the project in the private repository and the next rebuild picks it up.
