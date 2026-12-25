# Before publishing

The repository ZIP contains the original Packet Tracer binary for private reproduction. It is renamed, not sanitized or modified. Packet Tracer is not available in the packaging environment, so its embedded running/startup configuration, console history, project metadata, and credential contents could not be independently inspected. The screenshots show an IOS Type 5 enable secret hash, and the original project may retain it. The original training password was intended to be disposable, but absence of additional or reused credentials cannot be verified.

**Do not upload the original ZIP wholesale into a public repository.** The supplied .gitignore excludes the original binary by default for command-line Git; browser drag-and-drop does not necessarily respect .gitignore.

1. Open the .pkt privately in Packet Tracer. Confirm the four intended PCs are connected; the rogue PC is disconnected. Review project metadata, device configurations, console history, user accounts and credentials on every device.
2. On SW2-ACCESS, review running and startup configuration. Confirm no real/reused secrets, SNMP strings, keys or personal information. If there is any doubt, remove the secret with `no enable secret` in global config mode or replace it with a new disposable lab-only value that is never reused. Inspect any other credential-bearing settings. Removing the secret disables privileged-access password protection; disclose that change and do not use such a configuration outside the isolated lab. A replacement secret will still leave a hash in the saved project.
3. Save using `copy running-config startup-config`; save a separate sanitized Packet Tracer project. Inspect again. If you cannot confidently rule out hidden sensitive state, rebuild a clean copy using the sanitized configuration guide without credentials.
4. Verify expected functionality and record any differences from the historical screenshots. The screenshots are historical evidence of the original lab and are not proof of a newly sanitized binary.
5. Remove the binary ignore rule only after you've reviewed and approved the replacement. Do not commit the raw input ZIP, originals of unredacted screenshots, or any credentials. If using the GitHub web uploader, manually omit the unverified original binary.
6. Review README and screenshot evidence; commit the sanitized text and images. Start with a private repository if you want to review before going public.

No GitHub repository has been created, pushed, or published by this packaging process.
