# Release checklist

[Back to the Real Labs profile](README.md)

Use this checklist for each public release or preview. Repository-specific requirements may add checks.

- [ ] Define release stage and exactly what is public.
- [ ] Match version, tag, artifact names, About, README FA/EN and website; label main separately if different.
- [ ] Record tested platforms, commands, results, limitations and artifact SHA-256. Distinguish VM/emulator from physical device, real traffic from local diagnostics, and signature from checksum.
- [ ] Test installation, upgrade and rollback or portable startup on a clean supported system; preserve user data.
- [ ] Publish versioned files and checksums in Releases and verify download links.
- [ ] Use actual UI screenshots from the same build; label earlier screenshots and illustrated covers.
- [ ] Verify licensing and third-party notices; distinguish public source from distribution-only documentation.
- [ ] Include changelog, known issues, install instructions, rollback/data backup, issue reporting and creator credits.
- [ ] Scan source and artifacts for unintended private data and credentials.
- [ ] Verify the public profile, repository, release, site and download before announcing.

## Repository-specific evidence / چک‌لیست اختصاصی پروژه‌ها

Each product keeps its own checklist at `RELEASE_CHECKLIST.md` with the audited release, test evidence, licensing scope, downloadable files and outstanding gates. This central checklist remains the shared release policy. / هر پروژه وضعیت و آزمون‌های اختصاصی خود را جداگانه مستند می‌کند؛ تیک‌ها فقط بر اساس شاهد.

- [RealArchitect](https://github.com/reallabsprojects/real-architect/blob/main/RELEASE_CHECKLIST.md)
- [RealSkillFounder](https://github.com/reallabsprojects/real-skill-founder/blob/main/RELEASE_CHECKLIST.md)
- [ShotLoop](https://github.com/reallabsprojects/shotloop/blob/main/RELEASE_CHECKLIST.md)
- [RealCreativeX](https://github.com/reallabsprojects/RealCreativeX/blob/main/RELEASE_CHECKLIST.md)
- [Byte Orbit](https://github.com/reallabsprojects/byte-orbit/blob/main/RELEASE_CHECKLIST.md)
- [Discord Crew](https://github.com/reallabsprojects/discord-crew/blob/main/RELEASE_CHECKLIST.md)
- [RealVPNX Falcon](https://github.com/reallabsprojects/RealVPNX/blob/main/RELEASE_CHECKLIST.md)
- [BeatSort](https://github.com/reallabsprojects/beatsort/blob/main/RELEASE_CHECKLIST.md)

[Expanded standard v2 (95 control IDs and required evidence)](RELEASE_STANDARD_V2.md). Product-specific evidence is tracked in each repository; this central list defines the common gate vocabulary.
