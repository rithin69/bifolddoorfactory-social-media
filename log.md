# Run log

Each weekly run adds an entry here: what it drafted, what it skipped and why.

## 2026-11-12
- No real Ideas found. Only the two default Buffer welcome Ideas exist (skipped/rejected, recorded in processed.json). No drafts created.

## 2026-11-12 (second run)
- Idea 6af5ec90da1a7c9c3c8ae258 ("schuco bi fold doors installation for a house"), 4 photos, all used. Slot: Tue 2026-11-17 18:00 Europe/London (this week's Tuesday had passed).
- Captions: "Five panels fold back..." Schüco bifold doors on a house extension, roof lantern, home website. No place given, so no place hashtag.
- Drafts: Instagram 6af5ed4a6b041da7276034fd, Facebook 6af5ed4ed95eb37c36f3e8f4, TikTok 6af5ed516b041da7276036b6.
- Edits (originals in /tmp, not committed): photo 1 focus 0.3,0.55 contrast 1.05; photo 2 focus 0.5,0.55; photo 3 focus 0.62,0.5 brightness 1.08; photo 4 focus 0.5,0.45 brightness 1.08.
- Note: the system PIL was broken, so a venv was used to run scripts/edit.py. Only one new Idea existed, so Thursday and Saturday slots were unused.

## 2026-11-17
- No new Ideas. The only Idea in Buffer (6af5ec90da1a7c9c3c8ae258) was already drafted on 2026-11-12 but had not been recorded in processed.json; it is now recorded as drafted with its three post ids. No drafts created.
- Its three drafts are still in draft status (due Tue 2026-11-17 18:00), awaiting owner approval. Their images are on main, not a media branch, so there is nothing to clear in step 9.

## 2026-11-17 (weekly run)
- Idea 6afc3e4625d8078bf6d3547b ("Schüco bifold doors, house extension"), 4 photos, all used (same job as the 12 Nov Idea, re-run with the new editor as the note asks). Building site in the photos (rubble, paint pots, a child's bike inside): worth the owner's eye.
- Slot: Thu 2026-11-19 18:00 Europe/London (GMT). Used Thursday rather than Tuesday because the three older drafts from the 12 Nov run already sit in Tuesday 18:00 with the same photos; two posts of the same job at one time seemed worse. Only one new Idea, so Saturday is unused.
- Captions: "Five panels fold back to open the whole extension to the garden." Schüco bifold doors, house extension, roof lantern, home website. No place given, so no place hashtag.
- Drafts: Instagram 6afc3e9e9d7d4c6b7858a0a0 (4-photo carousel), Facebook 6afc3ea2b9fb95e12d026984, TikTok 6afc3ea66d6484cf6f1784d6.
- Edits (all landscape, so --feed native): photo 1 highlights 0.2, keystone 0.023; photo 2 (exterior, glazed) highlights 0.2, rotate -0.44, keystone 0.051; photo 3 (interior) shadows 0.35, highlights 0.35, rotate 0.63, keystone -0.07; photo 4 (interior, doors open) shadows 0.35, highlights 0.35. Photo 2 shows a faint, unrecognisable reflection of a person in the glass; kept.
- Media branch: media-2026-11-17 (all URLs returned 200 image/jpeg).
- Step 9: no media-<date> branch older than 14 days; nothing deleted. The 12 Nov images are on main (pre-branch layout), so nothing to clear.

## 2026-11-17 (third run)
- Idea 6afc4753d5c4b0408070d6e0 ("art deco bi fold doors cortizo. ral 1013 special colour art deco bottom panels"), 8 photos, 3 used.
- Dropped photos 1-4 (the outside shots of the back of the house): each shows people inside with recognisable faces (two people in the kitchen in 2 and 3, a face through the glass in 1, people and the photographer's reflection in 4), and the note doesn't say they agreed. Dropped photo 6 as a near-duplicate of photo 7. Used interiors 5 (doors folded open), 7 and 8 (doors closed). A person's arm and shoulder show at the right edge of photo 7, no face.
- Slot: Sat 2026-11-21 18:00 Europe/London (GMT). Tuesday 18:00 already holds the 12 Nov drafts and Thursday 18:00 holds this morning's drafts, so Saturday was the free slot.
- Captions: "Art deco bifold doors in a special RAL 1013 colour." Cortizo aluminium bifolds, solid art deco bottom panels, slim glazing bars, kitchen opens to the garden; home website. No place given, so no place hashtag.
- Drafts: Instagram 6afc482bbea63ad8bdd0d30c (3-photo carousel), Facebook 6afc483055207cffaee93940, TikTok 6afc4835b7c36a6dabfb3068.
- Edits (all landscape, so --feed native; interiors looking out): photo 5 shadows 0.35, highlights 0.35, keystone -0.098, clarity 0.4, saturation 1.08; photo 7 shadows 0.35, highlights 0.4, rotate 0.85, keystone -0.039, clarity 0.4, saturation 1.04; photo 8 shadows 0.35, highlights 0.35, rotate 1.57, clarity 0.4, saturation 1.04. TikTok versions show the whole photo on a blurred 9:16 background.
- Media branch: media-2026-11-17 (added files; all 6 URLs returned 200 image/jpeg).
- Step 9: no media-<date> branch older than 14 days; nothing deleted.

## 2026-11-17 (fourth run)
- One new Idea: 6afc4e3d1c282b5aeb935d6c ("art deco bi fold doors cortizo. ral 1013 special volour art deco bottom panels..."), 8 photos. It holds exactly the same 8 photos as Idea 6afc4753d5c4b0408070d6e0, which is already drafted for Sat 2026-11-21 18:00.
- Skipped, no drafts created. The 4 outside shots (1, 2, 3, 8) show people inside with recognisable faces and the note doesn't say they agreed, so step 3b applies. scripts/people.py failed on every photo: it could not download the Mask R-CNN model from download.pytorch.org ("Tunnel connection failed: 403 Forbidden"; the environment's network policy blocks that host). PyTorch itself installed. Without the tool those 4 photos can't be used. The usable photos left (interiors 4, 5, 7; photo 6 shows an arm) are the ones already in Saturday's drafts, so a second post with them would be a duplicate.
- Fix: allow download.pytorch.org in the cloud environment's network settings, then delete this Idea's entry from processed.json (or save the Idea again) so the next run retries it.
- All three slots this week (Tue 17, Thu 19, Sat 21 Nov, 18:00) already hold earlier drafts.
- Step 9: only branch is media-2026-11-17 (not older than 14 days); nothing deleted.

## 2026-11-17 (fifth run)
- Retried Idea 6afc4e3d1c282b5aeb935d6c (art deco Cortizo bifolds, RAL 1013, 8 photos), whose entry had been cleared so it could go through the people tool.
- download.pytorch.org now serves the model files, but the PyTorch wheel host (download-r2.pytorch.org) is still blocked, so torch and torchvision were installed from PyPI instead. scripts/people.py then ran on the 4 outside shots (1, 2, 3, 8).
- Results: photo 1: 1 person removed, 1 blurred. It failed the check: the fill where the woman was removed is smeared, and the blurred man looks ghostly. Photo 2: 2 blurred, the blurred figures stand in the middle of the opening and are the first thing you notice. Photo 3: 3 blurred (reflections in the glass). Photo 8: 4 blurred, with a visible blocky patch on one reflection.
- During the run the owner said that if anything fails with the people photos, stop. Photo 1 failed, so the run stopped: none of the people photos were used and no drafts were created. The interiors left (4, 5, 7) are already in Saturday's art deco drafts. Marked skipped.
- Step 9: only media-2026-11-17 exists (not older than 14 days); nothing deleted.

## 2026-11-17 (sixth run)
- One new Idea: 6afc65f888fced41c344cb52 (art deco Cortizo bifolds, RAL 1013, 8 photos), the third save of the same job. Skipped, no drafts created.
- People tool: torch installed from PyPI (the PyTorch wheel host is still blocked); the model downloaded fine. Photo 1: nobody found. Photos 2, 3, 4: verdict "drop this photo" (people large or central even when blurred), so dropped.
- Photo 1 (outside, doors folded open, nobody in view) has an "AI-generated content" watermark in the bottom-left corner: the people were erased with a phone's AI tool, so what is behind them was invented. Posts must show the job as photographed, so it was dropped.
- Photos 5-8 (interiors) are the same shots already in Saturday's art deco drafts (Sat 2026-11-21 18:00), so a second post would be a duplicate.
- All three slots this week (Tue 17, Thu 19, Sat 21 Nov, 18:00) already hold earlier drafts.
- Step 9: only media-2026-11-17 exists (not older than 14 days); nothing deleted.
- Update, same run: the owner said they had deleted all the earlier drafts (confirmed: the Tue/Thu/Sat post ids now return "not found") and asked for this Idea's photos to be used. Drafted it with the 4 interiors for Tue 2026-11-17 18:00 Europe/London (GMT).
- Photos, in order: 7 (doors folded open), 6 (closed, face check: arm at the edge, no face; nothing changed), 8 (closed, at an angle), 5 (one door open; same arm at the edge, no face). All landscape, so --feed native; TikTok shows each whole on a blurred 9:16 background.
- Edits: 7 shadows 0.35, highlights 0.35, keystone -0.098, clarity 0.4, saturation 1.08; 6 shadows 0.35, highlights 0.4, rotate 0.77, keystone -0.034, clarity 0.4, saturation 1.04; 8 shadows 0.35, highlights 0.35, rotate 1.57, clarity 0.4, saturation 1.04; 5 shadows 0.35, highlights 0.4, rotate 1.36, clarity 0.4, saturation 1.04.
- Captions: "Art deco bifold doors in a special RAL 1013 colour." Cortizo aluminium, solid art deco bottom panels, slim glazing bars, folds back to the garden; home website.
- Drafts: Instagram 6afc7180afa176f59992ea64 (4-photo carousel), Facebook 6afc7186104bf3e624898a49, TikTok 6afc718b7a7b613f1687fb5c. Media added to media-2026-11-17 (all 8 URLs 200 image/jpeg).
- Photos 1-4 held back pending the owner's answer: 1 has the AI-eraser watermark; 2-4 show people too prominently to post without "faces OK".
- Redone, same run: the owner deleted the 4-photo drafts (ids 6afc7180..., 6afc7186..., 6afc718b... now "not found"), replaced photo 1 with a version without the AI label, removed the old photo 4, and updated AGENT.md to use every photo. All 7 photos used, in story order: outside doors open (new photo 1), outside closed, outside one door open, inside folded open, inside closed, inside one door open, inside at an angle. No face blurring (tool removed); people are visible inside behind the glass in the two outside closed/one-open shots.
- Slot: Tue 2026-11-17 18:00 Europe/London (GMT). All landscape, --feed native; TikTok shows each whole on a blurred 9:16 background.
- Edits: 1 contrast 1.07, saturation 1.06, clarity 0.5; 2 highlights 0.2, keystone -0.041, contrast 1.07, saturation 1.06, clarity 0.5; 3 highlights 0.2, rotate 0.68, keystone -0.033, contrast 1.07, saturation 1.06, clarity 0.5; 4 shadows 0.35, highlights 0.35, keystone -0.098, clarity 0.4, saturation 1.08; 5 shadows 0.35, highlights 0.4, rotate 0.85, keystone -0.039; 6 shadows 0.35, highlights 0.4, rotate 1.34; 7 shadows 0.35, highlights 0.35, rotate 1.57.
- Drafts: Instagram 6afc7bc3afa176f59997412b (7-photo carousel), Facebook 6afc7bcb7a7b613f168c39fb, TikTok 6afc7bd37a7b613f168c3fc6. Media on media-2026-11-17 (all 14 URLs 200 image/jpeg).

## 2026-11-23
- No new ideas. The only Idea in Buffer (6afc65f888fced41c344cb52, art deco Cortizo bifolds) was already drafted on 2026-11-17. No drafts created.
- Step 9: media-2026-11-17 is not older than 14 days; nothing deleted.

## 2026-11-23 (second run)
- One new Idea since this morning: 6b04768ace940b72146d6d4a ("Schuco 75FD Slimline bifold door. Manufacturers and installers. White 9006 gloss on colour"), 4 photos, all used.
- Order: outside doors folded open (photo 2), outside closed (1), inside looking out, open (3), inside looking out, closed (4). Building site: rubble and boards in the garden and an unfinished room inside; a faint reflection of the photographer and a figure inside behind the glass in photo 1.
- Slot: Tue 2026-11-24 18:00 Europe/London (GMT).
- Captions: "Five Schüco slimline panels, folded right back." Schüco 75FD slimline, five slim-framed panels, white 9006 gloss, made in West Drayton, new rear extension; home website. No place given, so no place hashtag.
- Drafts: Instagram 6b0476f2e3def5d8b7503991 (4-photo carousel), Facebook 6b0476f8e3def5d8b7503e94, TikTok 6b0476fdff0a846b7fab657d.
- Edits (all landscape, --feed native; TikTok shows each whole on black 9:16): 2 contrast 1.07, saturation 1.06, clarity 0.5; 1 keystone 0.055, contrast 1.07, saturation 1.06, clarity 0.5; 3 shadows 0.35, highlights 0.4, clarity 0.4, saturation 1.04; 4 rotate 0.68, keystone -0.072, shadows 0.35, highlights 0.4, clarity 0.4, saturation 1.08.
- Media branch: media-2026-11-23 (all 8 URLs 200 image/jpeg).
- Step 9: media-2026-11-17 is 6 days old (not older than 14 days); nothing deleted.
- Update, same run: the owner asked for a video version too (2 drafts per channel). The Idea had no video, so a 14-second slideshow was built from the 4 edited photos (ffmpeg: 4 s per photo, slow 6% zoom, 0.6 s crossfades, silent audio track, no metadata): 2026-11-23-schuco-bifold-v1-9x16.mp4 (1080x1920, photos whole on black) and -v1-feed.mp4 (1080x810). Added to media-2026-11-23. raw.githubusercontent serves them as application/octet-stream (not video/mp4), but Buffer accepted both as video/mp4, 14 s.
- Video drafts, same slot Tue 2026-11-24 18:00: Instagram Reel 6b0478b5ff0a846b7fac2aac (9:16), Facebook 6b0478bab61d3bfe62338065 (feed video), TikTok 6b0478bde3def5d8b75116ce (9:16). Captions match the photo posts with an "open, closed, inside and out" hook.

## 2026-11-24
- The owner asked for music on the TikTok video. Royalty-free music sites (pixabay.com, incompetech.com, freemusicarchive.org, bensound.com, archive.org) are blocked by the environment's network policy (proxy CONNECT 403), so an original 14 s chill-house track was synthesised in Python/numpy (120 BPM, Am-F-C-G, kick/hats/clap/bass/pad/pluck, -13 LUFS, peak -1 dB): no licence issues.
- New file on media-2026-11-23: 2026-11-23-schuco-bifold-v2-music-9x16.mp4 (same video as v1 with the track; URL 200).
- New TikTok draft 6b0561b8e860c84f09c8f68c, Tue 2026-11-24 18:00, same caption as the silent video draft. The silent TikTok video draft 6b0478bde3def5d8b75116ce was left in place for the owner to delete.

## 2026-11-29
- One new Idea: 6b0c5f0e9de6499d388ca725 ("Cor Vision slim line sliding door. 20mm sight line. Moving corner post..."), 5 photos, all used.
- Order: outside, corner slid open (photo 1); outside corner, closed (3); front, closed (2); inside looking out to the garden (4); two black aluminium single doors in the stone wall (5, a detail from the same job). Building site: gravel, rubble, Heras fencing, VMZinc wrap still on the fascia; a worker on the roof of the house in photo 1 and the photographer's reflection in the glass in photo 2.
- Slot: Tue 2026-12-01 18:00 Europe/London (GMT).
- Captions: "20mm sight lines and a corner that opens right up." Cor Vision slimline sliders, moving corner post, less frame more glass, RAL 9005 black, made and fitted by us, sample in the West Drayton showroom; home website. No place given, so no place hashtag.
- Drafts: Instagram 6b0c5fb1ccd886702814cfe5 (5-photo carousel), Facebook 6b0c5fb87409e3e862984216, TikTok 6b0c5fbe29c771e720c11aeb.
- Edits (mixed shapes, so --feed auto: landscape photos shown whole on a blurred 4:5 background, the portrait one cropped 4:5 keeping 100% of the structure; TikTok whole on black 9:16): 1 rotate 0.85, keystone 0.087, highlights 0.3, contrast 1.08, saturation 1.06, clarity 0.5; 3 highlights 0.35, contrast 1.08, saturation 1.06, clarity 0.5; 2 highlights 0.3, contrast 1.08, saturation 1.06, clarity 0.5; 4 shadows 0.35, highlights 0.4, clarity 0.4, saturation 1.04; 5 rotate -3.07, keystone -0.11, highlights 0.35, clarity 0.5, saturation 1.04.
- Media branch: media-2026-11-29 (all 10 URLs 200 image/jpeg).
- Step 9: media-2026-11-17 is 12 days old and media-2026-11-23 is 6 days old (neither older than 14 days); nothing deleted.
- Update, same run: the owner asked for a better Instagram caption, better pictures and music, and to keep it a post (not a Reel). New brighter edits from the same photos (contrast 1.05-1.1, saturation 1.06-1.1, warmth 0.015-0.02, brightness 1.03-1.06 on top of the settings above). Instagram and Facebook now use a 4:3 landscape carousel (1080x810), so the 4 landscape photos fill the frame; only the portrait door photo has blurred side bars. TikTok uses the new edits whole on black 9:16. Files *-v2-feed.jpg / *-v2-9x16.jpg on media-2026-11-29 (all 10 URLs 200 image/jpeg). Edited the 3 drafts in place (same ids). New Instagram caption hook: "Less frame, more glass, and a corner that opens right up."
- Music: Buffer can't attach music to an Instagram or TikTok photo post (the platforms only allow it in their own apps), so none was added. Options: switch the Instagram draft to a Buffer reminder and add music in the Instagram app when posting, or add it after posting.

## 2026-11-30
- No new ideas. The 3 Ideas in Buffer (6b0c5f0e9de6499d388ca725 Cor Vision sliders, 6b04768ace940b72146d6d4a Schüco 75FD, 6afc65f888fced41c344cb52 art deco Cortizo) were all handled in earlier runs. No drafts created.
- Step 9: media-2026-11-17 is 13 days old, media-2026-11-23 is 7 days old and media-2026-11-29 is 1 day old (none older than 14 days); nothing deleted.

## 2026-12-07
- No new ideas. The 3 Ideas in Buffer (6b0c5f0e9de6499d388ca725 Cor Vision sliders, 6b04768ace940b72146d6d4a Schüco 75FD, 6afc65f888fced41c344cb52 art deco Cortizo) were all handled in earlier runs. No drafts created.
- Step 9: media-2026-11-17 is 20 days old. Of its 9 recorded posts, 3 are sent (6afc7bc3afa176f59997412b Instagram, 6afc7bcb7a7b613f168c39fb Facebook, 6afc7bd37a7b613f168c3fc6 TikTok) and 6 were deleted by the owner (6afc3e9e…, 6afc3ea2…, 6afc3ea6…, 6afc482b…, 6afc4830…, 6afc4835…: Buffer returns "not found"), so all done and the branch was due for removal. Deleting it failed: `git push origin --delete media-2026-11-17` returned "error: RPC failed; HTTP 403 curl 22 The requested URL returned error: 403" (3 tries), and deleting it through the GitHub API was blocked by the session's permission check. The branch is still there; the next run will try again. media-2026-11-23 (14 days, not more than 14) and media-2026-11-29 (8 days) left alone.

## 2026-12-08 (owner request in chat)
- Source: not a Buffer Idea. The owner shared a Google Drive folder (blocked by the network policy), then a screenshot of it; I picked 10 photos and the owner sent them in chat. Note: "Bespoke Cor Vison plus. White. Bespoke glass to glass corners. Designed, surveyed, manufactured and installed by the team at BDF. Location Kingston. Mention planning your 2027 project." Recorded in processed.json as chat-2026-12-08-kingston.
- Order: lawn view of the whole extension (DSC01417-HDR), drone corner view (DJI_0154), front run of sliders (DSC01452-HDR), corner with deck steps (DSC01456), tall glass corner from the deck (DSC01363), dining room with doors open (DSC01427), sitting room (DSC01378), top of glass corner (DSC01362), corner at floor with drainage grille (DSC01359), handle (DSC01398). A person is seated in the background of photo 4 (behind the glass balustrade, small); a car is partly visible at the left of photo 1 (no readable plate).
- Slot: Tue 2026-12-08 18:00 Europe/London (GMT); slot was empty.
- Captions: "Glass meets glass, with no corner post in sight." Cor Vision Plus sliders in white, Kingston, glass-to-glass corners, designed/surveyed/made/fitted by BDF, planning your 2027 project; home website; #Kingston.
- Drafts: Instagram 6b1832cea0446585642bf29e (10-photo carousel), Facebook 6b1832d855ae989b3c7cb820, TikTok 6b1832e255ae989b3c7cbb4c.
- Edits: photos arrived already professionally edited, so --preset none with light touches only. Mixed shapes, so --feed auto (landscape whole on a blurred 4:5 background; portraits 6, 7, 10 cropped 4:5 keeping 98-100% of the structure); TikTok whole on black 9:16 (7 and 10 cropped 9:16 keeping 98-100%). 1 highlights 0.2, clarity 0.2; 2 clarity 0.25, contrast 1.03, saturation 1.03; 3 highlights 0.15, clarity 0.2; 4 clarity 0.2; 5 highlights 0.15, clarity 0.2; 6 highlights 0.25, clarity 0.15; 7 highlights 0.2, clarity 0.15; 8 and 9 clarity 0.3; 10 clarity 0.25.
- Media branch: media-2026-12-08 (all 20 URLs 200 image/jpeg).
- Update, same run: the owner asked for simpler, cleaner Instagram and TikTok captions. Edited both drafts in place (same ids). New hook: "No corner posts. Just glass and the garden." Facebook unchanged.
## 2026-12-12 (owner request in chat)
- 6 photos sent in chat (not a Buffer Idea): "Schuco 75FD, 9005 RAL, 3 pane bifold, 90mm slimline sight line". The owner asked for the best photos, as little cropping as possible and black (not blurred) backgrounds. 4 of 6 used.
- Order: outside fully open (photo 6), outside closed (1), inside open (5), inside closed (3). Not used: 2 (partly open, the photographer's reflection in the glass, duplicates 1 and 6) and 4 (partly open, fridge covered in family photos fills the left side, duplicates 3 and 5). The photographer's reflection is also faintly visible in 1; the fridge photos are at the edge of 5.
- Slot: Tue 2026-12-15 18:00 Europe/London (GMT).
- Captions: "Three black Schüco panels, folded right back to the garden." Schüco 75FD, RAL 9005, three panels, slim 90mm sight lines, made in West Drayton and fitted by us; home website. No place given.
- Drafts: Instagram 6b1d85aee4127730e174bd60 (4-photo carousel), Facebook 6b1d85b3bc9ba00e327c3446, TikTok 6b1d85b9669944ad5fe8e52c.
- Edits (all landscape, --feed native then padded with thin black bars to exactly 1080x810 so the carousel shapes match and nothing is cropped; TikTok whole on black 9:16): 6 rotate 0.97, keystone -0.068, highlights 0.2, contrast 1.07, saturation 1.06, clarity 0.5; 1 keystone -0.065, highlights 0.2, contrast 1.07, saturation 1.06, clarity 0.5; 5 rotate 1.08, keystone -0.041, shadows 0.3, highlights 0.4, clarity 0.4; 3 shadows 0.3, highlights 0.4, clarity 0.4.
- Media branch: media-2026-12-12 (all 8 URLs 200 image/jpeg).

## 2026-12-14
- No new ideas. The 3 Ideas in Buffer (6b0c5f0e9de6499d388ca725 Cor Vision sliders, 6b04768ace940b72146d6d4a Schüco 75FD, 6afc65f888fced41c344cb52 art deco Cortizo) were all handled in earlier runs. No drafts created.
- Step 9: three media branches are more than 14 days old and all their posts are done:
  - media-2026-11-17 (27 days): checked on 2026-12-07, all sent or deleted by the owner.
  - media-2026-11-23 (21 days): 6b0478b5… Instagram Reel, 6b0478ba… Facebook and 6b0561b8… TikTok sent; 6b0476f2…, 6b0476f8…, 6b0476fd… and 6b0478bd… deleted by the owner ("not found").
  - media-2026-11-29 (15 days): 6b0c5fb1… Instagram, 6b0c5fb8… Facebook, 6b0c5fbe… TikTok all sent.
  Deleting them failed: `git push origin --delete <branch>` returned "send-pack: unexpected disconnect while reading sideband packet / fatal: the remote end hung up unexpectedly" for each, and all three branches are still on GitHub. This is the second week in a row that branch deletion from the scheduled run has been refused; it needs deleting by hand on GitHub or a change to the session's git permissions. media-2026-12-08 (6 days) and media-2026-12-12 (2 days) left alone.

## 2026-12-16 (owner request in chat)
- 6 photos sent in chat (not a Buffer Idea): "Cor vision slimline sliding doors. Art deco look with 20mm interlocks with matching 20mm art deco bars. Designed - Manufactured - installation by Bdf. More than bifold doors." All 6 used. Recorded as chat-2026-12-16-corvision-artdeco.
- Owner asked for no cropping and no black or blurred backgrounds. All photos are 4:3 landscape, so --feed native with --rotate 0 --keystone 0 (straightening trims the edges and changes the size). All six come out at exactly 1080x810, whole, nothing cut off. No 9:16 versions: TikTok gets the same 4:3 photos.
- Order: inside, closed, full art deco grid (photo 6); outside closed (5); outside, one panel open (3); outside, partly open (4); inside, partly open (1); inside, wide open (2). Building site in all: rubble, timber and sand in the garden, tools and bags inside. The photographer's reflection is visible in the glass in the two outside closed/partly-open shots.
- Edits: inside shadows 0.3, highlights 0.35, clarity 0.4, saturation 1.04; outside highlights 0.2-0.25, contrast 1.07, saturation 1.06, clarity 0.5.
- Media branch: media-2026-12-16 (all 6 URLs 200 image/jpeg).
- Not drafted: the Buffer connector's tools failed to load in this session, so no Buffer drafts were created. Planned slot Thu 2026-12-17 18:00 Europe/London. Captions written (hook: "Art deco style, without the heavy frames."), ready to post next session.
- Update, same day: the owner said not every photo has to be used and asked for the best ones with a better edit. 4 of 6 chosen: inside closed (photo 6), inside wide open (2), outside one panel open (3), outside closed (5). Dropped: 1 (inside, partly open) and 4 (outside, partly open), which repeat the others, and 4 has the photographer's reflection in the middle. New edit, still uncropped 4:3 with no backgrounds: inside shadows 0.25, highlights 0.45, contrast 1.08, saturation 1.08, warmth 0.015, brightness 1.03, clarity 0.45; outside highlights 0.3, contrast 1.1, saturation 1.1, warmth 0.02, brightness 1.04, clarity 0.5. Files *-v2-1..4-feed.jpg on media-2026-12-16. Sent to the owner to post by hand (Buffer tools still unavailable).
- Update, same day: the owner sent 4 cleaned-up versions of the same shots (some site mess removed and edges trimmed on their phone; smaller, 857-999 px wide, with different shapes). Trimmed each edge slightly to a common 5:4 (doors and frames untouched, with room around them) so the carousel matches, then a light edit (--preset none, no rotate/keystone; inside shadows 0.15, highlights 0.3, saturation 1.05, warmth 0.01; outside highlights 0.2, contrast 1.03, saturation 1.04), upscaled to 1080x864. A first try with clarity and sharpening looked over-processed on these already-sharpened phone files, so it was dropped. Order: inside closed, inside open, outside one panel open, outside closed. Files *-v3-1..4-feed.jpg on media-2026-12-16. Sent to the owner to post by hand.

## 2026-12-21
- Stopped at step 1: the Buffer connector was connected but its tools failed to load in this scheduled session (retried after waiting), so Ideas could not be read and no drafts were created. Nothing else was changed. Step 9 (media branch clean-up) also needs Buffer to check post status, so it was skipped. Next run will try again.

## 2026-12-22 (owner request in chat)
- 3 photos sent in chat (not a Buffer Idea): "Replacement windows throughout this Victorian property... Sleek black minimalist frame work. All dressed Ral colour 9005. Surveyed - manufactured - installation by the team at BDF. Do you have a project ready to start in 2027? ... More than bifold doors." All 3 used. Recorded as chat-2026-12-22-victorian-windows. No place given.
- Order: whole front of the house (1), ground-floor bay front-on (2), bay corner at an angle (3). The house number plaque by the front door is visible but soft in photo 1 (small, not clearly readable); a Yale alarm box and the gravel drive are in view. Photo 3 is small (793x1472) so slightly soft once enlarged.
- Edits (mixed shapes, --feed auto): 1 highlights 0.2, contrast 1.05, clarity 0.4 (4:5 crop keeps 100%; TikTok whole on black); 2 contrast 1.06, saturation 1.03, clarity 0.45 (landscape whole on a blurred 4:5 background; TikTok whole on black); 3 rotate 0.95, keystone 0.114, auto 0, shadows 0.2, clarity 0.35 (whole on a blurred 4:5 background; 9:16 crop keeps 100%).
- Captions: hook "Every window replaced on this Victorian house." RAL 9005 slim black frames, surveyed/made/fitted by BDF, 2027 projects, "More than bifold doors"; home website. Note: the hashtag pool has no window tags.
- Media branch: media-2026-12-22 (all 6 URLs 200 image/jpeg).
- Not drafted: the Buffer connector's tools failed to load again. Planned slot Thu 2026-12-24 18:00 Europe/London. Edited photos and captions sent to the owner to post by hand.
- Update, same day: the owner asked for black backgrounds (Instagram was adding its own background to the blurred-background versions). Added a `--feed black` option to scripts/edit.py (whole photo on a plain black 4:5 background) and re-made all 3 feed photos with it, same edit settings. Replaced the -feed.jpg files on media-2026-12-22 and sent them to the owner. TikTok versions unchanged.
