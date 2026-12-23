# Homelab

Documentation for an Ubuntu Linux home server that I built and ran on a
self-built PC.

The server self-hosted Jellyfin and other media-streaming services for
playback around the home. I built it to learn more about Linux system
administration, networking, media servers and running services on my own
hardware rather than relying entirely on commercial streaming platforms.

> **Status:** This is documentation of a previous build. The computer was
> later needed by someone else, so it was reset and returned to Windows.
> The server is not currently running.

## What I built

- Assembled the computer from individual components.
- Installed and configured Ubuntu Linux.
- Set up Jellyfin as a home media server.
- Ran additional media-streaming services alongside Jellyfin.
- Organised media so it could be browsed and played through client devices
  on the home network.
- Maintained the machine as a learning project and used it to develop my
  Linux administration skills.

## Why I built it

I wanted practical experience outside university coursework. Running a home
server gave me a reason to learn about:

- Installing and maintaining a Linux operating system
- User accounts and file permissions
- Storage layout and media-library organisation
- Local networking and service access
- Troubleshooting when a service or client device did not behave as expected
- The difference between something merely working and something being
  maintainable, backed up and secure

## Architecture

```text
                    Home network
                         |
        +----------------+----------------+
        |                                 |
  Client devices                    Ubuntu server
  - Browser                         - Jellyfin
  - TV / media client               - Other media services
  - Phone / tablet                  - Media storage
```

The exact hardware specification and service versions were not recorded
before the machine was repurposed, so I have not reconstructed details that
I cannot verify.

## Repository contents

- [`docs/architecture.md`](docs/architecture.md) — overview of the original
  setup and how the components fitted together
- [`docs/lessons-learned.md`](docs/lessons-learned.md) — what worked, what
  I would change and what I learned
- [`docs/rebuild-plan.md`](docs/rebuild-plan.md) — how I would rebuild the
  server more securely

## Security and privacy

This repository contains no passwords, API keys, tokens, private IP
addresses or personal media.

## Lessons learned

### Document as you go

The biggest weakness of the original project was not the server itself; it
was that I did not keep sufficiently detailed notes. When the machine was
repurposed, I lost the exact configuration and hardware details. I would now
document the build from the beginning and keep configuration notes in
version control.

### Backups need to be tested

A service is not properly backed up merely because a copy of some files
exists. A rebuild should include a documented restore process and a test
restore before the server contains anything important.

### Convenience is not the same as security

Self-hosting gives you control, but it also makes you responsible for
updates, access control, backups and credential storage. I would now use a
properly encrypted password vault, restrict administrative access to the
local network or a VPN, and avoid unnecessary internet-facing ports.

### Past tense matters

The original server no longer exists in that form. This repository records
what I actually built and learned rather than presenting it as a currently
running production system.

## Planned rebuild

When I rebuild the server, I plan to:

1. Use a dedicated machine that will not need to be repurposed.
2. Install a currently supported Ubuntu LTS release.
3. Run services using Docker Compose so the configuration is repeatable.
4. Self-host Jellyfin for home media playback.
5. Add Vaultwarden as a properly encrypted password vault.
6. Keep administrative access on the local network or behind a VPN such as
   Tailscale.
7. Use separate configuration, cache and media volumes.
8. Mount the media library read-only where write access is unnecessary.
9. Automate backups and test restoring them.
10. Document every material change in this repository.

## Skills demonstrated

- PC building and hardware troubleshooting
- Ubuntu Linux installation and administration
- Self-hosting and service configuration
- Home networking fundamentals
- Media-server administration
- Technical documentation
- Security awareness and reflective project evaluation
