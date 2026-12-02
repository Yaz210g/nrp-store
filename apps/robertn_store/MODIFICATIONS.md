# Modifications notice

This is a modified version of **mgu-store**.

- Original work: Copyright (C) 2026 Robert Nisipeanu and IterioDev.
- Upstream: https://github.com/robertnisipeanu/mgu-store
- License: GNU General Public License, version 3 or later (GPL-3.0-or-later). See `LICENSE`.
- Third-party components keep their own licenses; see `THIRD_PARTY_NOTICES.md`.

## Modified by
NRP Performance — 2026-12-02

## Changes
- App display name (`SID_STORE_TITLE`) changed from "Store" to "NRP Performance" for every language (source: `tools/gen_rhmi.js`).
- Added the brand word "NRP Performance" to every locale word map (`locales/*.json`).
- The in-menu tile icon (`package/rhmiData/variantGroups/Common/images/store_icon.png`) replaced with the NRP Performance logo.
- No functional changes. The internal application id (`robertn_store`) is unchanged.

This modified version remains licensed under GPL-3.0-or-later. Anyone who receives
this software (including the owner of a vehicle on which it is installed) is
entitled to the complete corresponding source code under the same license.
