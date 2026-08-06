# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

## Secret Management (Doppler)

Use Doppler for all secrets. Never store credentials in files.

- Login: `doppler login`
- Setup project: `doppler setup`
- Set secret: `doppler secrets set KEY=value`
- Get secret: `doppler secrets get KEY`
- Run command with secrets: `doppler run -- your-command`
- Export to env: `eval $(doppler secrets export)`

**Current secrets:**
- `CLAWDBOT_PASSWORD` - GOG keyring password

---

Add whatever helps you do your job. This is your cheat sheet.
