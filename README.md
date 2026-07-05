# releap-releases

Public distribution of **Releap Autopilot** local-service binaries
(`releap-service`, `tool-agent`, `indexer`) for macOS, Linux, and Windows.

Assets only — no source. Binaries are built and published automatically from the
`release-local` GitHub Actions workflow in the private `progadigital/releap`
monorepo.

## Install

Download the binaries for your platform from the latest
[release](https://github.com/progadigital/releap-releases/releases), verify them
against the attached `SHA256SUMS`, and place them on your `PATH`. The binaries are
currently unsigned — approve them past macOS Gatekeeper (right-click → Open) or
Windows SmartScreen (More info → Run anyway) on first launch.