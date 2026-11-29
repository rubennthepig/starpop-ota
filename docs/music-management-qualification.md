# Music management candidate qualification

Status: development only. Do not publish an OTA from this branch before the full candidate and physical qualification pass. The production channel remains unchanged.

## Candidate provenance

- Upstream target: baseline-294, with baseline-283 retained in the unit/application test matrix.
- Preserve the existing Starpop skin, RGB animation, boot handoff and public key.
- Candidate workflow builds unsigned images only, after both host test jobs and mounted exFAT tests pass.
- Do not flash the unsigned artifact directly.
- Check the final artifact hashes and source archives; confirm the root image identity and layout, update sequence, trust key and channel.
- Check current installed release and highest accepted sequence before signing an owner-delivered test package. Do not reuse a sequence already accepted by the player.
- Use the existing signing key only inside the restricted signing job; no key material in the repository, artifact or logs.
- A signed owner-delivered package can be staged locally using upstream's `y2-platform update stage --package <directory>` interface, without changing the public channel. Verify the actual device's access path, free space, stable external power and recovery status first. Use the normal verified updater; never bypass signature, compatibility or rollback protections.

## Disposable hardware fixtures

Back up the current music and playlists to the host before testing. Use only a dedicated test album and playlist with a few small copied audio files, not the real library. Test internal storage first, then an expendable SD card if available. Record initial SHA256 hashes, byte sizes and playlist entry order on the host. Include a repeated path, an unmatched path, two different files with the same title, and a playlist with non-ASCII text and comments.

## Physical acceptance checklist

- [ ] Boot, correct Starpop skin, original rainbow focus/progress motion, album art and boot animation.
- [ ] Existing playlists, favorites, queue, library and settings still available.
- [ ] Add/remove/reorder a disposable playlist, move to top/bottom and multi-select.
- [ ] Save album/disc/track sort, reverse, shuffle, exact-path duplicate cleanup; different recordings with matching titles remain.
- [ ] Undo last edit restores the original playlist bytes; external edit refuses undo.
- [ ] Search by title, artist, album and filename, including unmatched entries; result opens exact position.
- [ ] Song Info shows expected metadata and membership; membership opens correct playlist.
- [ ] Trash cancel makes no filesystem change; moving a current or actively playing song is refused.
- [ ] Move one disposable file to Trash, verify source path gone, no duplicate audio, library rescan and queue cleanup.
- [ ] Restore it, verify original path, SHA256, playback and playlist membership.
- [ ] Put another file at original path; restore refuses to overwrite it and keeps the trashed audio.
- [ ] Move multiple disposable files; UI remains responsive and playback/sleep restrictions work; restore them.
- [ ] Purge one disposable trashed file only after confirmation; verify unrelated files unchanged.
- [ ] Empty listed Trash only after confirming it contains exclusively disposable files.
- [ ] Repeat on SD/exFAT if available; verify card removal does not target another storage.
- [ ] Reboot and verify persistence, ordinary playback, USB transfers and Wi-Fi update check.

## Failure handling

Stop at the first unexpected storage behavior. Do not empty Trash or clean unmatched entries to troubleshoot. Preserve logs, original files, playlist backups and trash records; record the exact error. Use the platform's verified rollback procedure only after checking its status and policy. Root rollback does not undo user-data changes. Do not promise recovery of files already purged.

Remaining qualification: real Y2 filesystem/kernel, wheel/UI behavior, power management and update/rollback behavior. Host tests are not a substitute.
