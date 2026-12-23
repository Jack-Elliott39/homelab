# Rebuild plan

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
