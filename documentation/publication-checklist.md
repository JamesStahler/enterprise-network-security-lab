# Credential hygiene and publication checklist

The author approved publication of the original simulator project and confirmed that its training credentials were disposable lab-only values. The `.pkt` is unchanged from the saved lab; its embedded running/startup configuration, console history, project metadata and credential contents have not been independently scanned. Visible password values and hashes were redacted from the screenshot evidence. No real or reused credentials should ever be placed in a public repository.

When extending or republishing this lab:

1. Open the project in Packet Tracer and confirm the intended endpoints, topology and switch configuration.
2. Review device running and startup configurations, console history, project metadata, user accounts, keys and other credential-bearing settings. Use only new, disposable lab-only credentials, never production or personal credentials.
3. Save configuration changes with `copy running-config startup-config` and separately save the `.pkt` project.
4. Verify expected functionality and record differences from the historical screenshots. Historical evidence does not establish that a later modified binary has been tested.
5. Review screenshots and text before committing; exclude raw unredacted captures and private archives. The `.gitignore` rule prevents newly added Packet Tracer binaries from being accidentally staged; the published original is intentionally tracked.
