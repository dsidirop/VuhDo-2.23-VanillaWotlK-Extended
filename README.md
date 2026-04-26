# VuhDo-2.23-VanillaWotlK-Extended

VuhDo fork for **Vanilla-WotLK (30300) environments** (non-Retail), based on the original
**VuhDo 2.23** code line.

## What this is

This repository contains a maintained variant of VuhDo intended for servers/clients
in the Vanilla -> WotLK progression ecosystem.

- Addon name: `VuhDo`
- Base version in addon metadata: `2.23`
- WoW interface target in `.toc`: `30300`
- Scope: **Vanilla-WotLK style clients only**
- Not targeted at: **Retail WoW**

## Compatibility

This fork is for legacy client environments used by Vanilla/WotLK projects.

- If you play Retail, use a modern VuhDo version instead.
- If your client uses the WotLK-era addon API (`Interface: 30300`), this is the
  intended branch.

## Core functionality

Like original VuhDo, this addon provides raid/party frames with healing workflow
tools, including:

- Click-cast style mouse/key spell bindings
- Customizable unit frame panels
- Buff/debuff visibility and tracking
- HoT and aggro/status indicators
- Group, class, tank, and special unit sorting models

## Installation

1. Copy this folder as `VuhDo` into your AddOns directory:
   - `World of Warcraft\Interface\AddOns\VuhDo`
2. Confirm `VuhDo.toc` exists directly inside that folder.
3. Start the game and verify `VuhDo` is enabled in the AddOns list.

## First setup

1. Enter game and run `/vd opt` (or open VuhDo from your addon options path).
2. Choose/import a profile, or start with defaults.
3. Configure spell assignments for your class and keybind style.
4. Lock frame positions once your layout is done.

## Troubleshooting

- **Addon not showing in list:** check folder nesting (no extra `VuhDo\VuhDo\...`).
- **Settings reset unexpectedly:** verify write permissions for `WTF`/SavedVariables.
- **UI errors on login:** disable conflicting frame/heal addons and re-test.
- **Wrong client version:** this branch is not for Retail API.

## Origin and attribution

This project is **derived from original VuhDo 2.23** and adapted for
Vanilla-WotLK usage.

- Original addon concept and core architecture belong to VuhDo's original authors.
- This repository focuses on compatibility/maintenance for non-Retail environments.

## Disclaimer

This is an unofficial fork and is not affiliated with Blizzard Entertainment.
