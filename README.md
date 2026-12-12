STARTLING ODYSSEY II
English Retranslation | 2026
PC Engine Super CD-ROM2

Translation: TruMisery + AI Assist


ABOUT THE GAME
--------------

Three villagers tell the same story. A chimera has appeared in a forest
where no monster that powerful has ever been seen. Captain Robin and his
men set out to investigate. What begins as a routine patrol draws Robin
and his companions into a war that threatens their world.

Startling Odyssey II is a fantasy role-playing game from Ray Force,
originally released in Japan in 1994. Explore towns and dungeons, fight
turn-based battles, and follow the story through animated cutscenes and
voiced dialogue.


ABOUT THE TRANSLATION
---------------------

Sixteen years after my original English translation, I'm happy to share
a complete retranslation of Startling Odyssey II, this time with English
subtitles for the cutscenes and the voice-only scenes during gameplay.

For the 2010 release, the only tools I used were a hex editor and
translation software. I edited every line by hand in the hex editor.
I didn't know how to expand the space available for text or relocate
pointers, so every line had to fit where the Japanese text had been.
That meant a lot of abbreviations, filler, and lines cut short.

I'd like to thank two people who tried to help along the way. NightWolve
provided a program that let me extract the game's text and send it to
prospective translators. None of them finished the translation. After
the 2010 release, EsperKnight added an early version of a new font. It
was still rough and only covered dialogue. Neither the extractor nor
that font was used to produce any released version.

This time around, we made room for more natural dialogue and longer
item names, updated the fonts, and reworked menus and shop displays.
We also went back through the voiced scenes to adjust subtitle timing,
line breaks, and placement. I'm glad I can finally share a version that
looks and reads the way I wanted it to back in 2010.


PATCH REQUIREMENTS
------------------

This patch is designed for a clean copy of the Japanese Redump version
of Startling Odyssey II (RFCD4003). If you played the 2010 translation,
start with the original Japanese disc image.

Redump reference: http://redump.org/disc/37011/


HOW TO PATCH
-------------

Track 02 is the only required patch. The translation works without
patching Track 52.

Track 52 is a backup data track used if Track 02 has read errors.
Its patch is included as an option for anyone who wants the backup
track translated too. You may patch both tracks, but Track 52 is
not required for the translation to work.

Leave all audio tracks and the original CUE file unchanged.

Use an xdelta-compatible patcher, such as Delta Patcher:
https://github.com/marco-calautti/DeltaPatcher

1. Make a working copy of the complete Japanese Redump disc image.
   Keep all 52 BIN files and the CUE file together in that folder.
   Keep your original Japanese files as a backup.

2. Open Delta Patcher in patch-application mode. For "Original file",
   select this file from your working copy:

   Startling Odyssey II - Maryuu Sensou (Japan) (Track 02).bin

3. For "XDelta patch", select the required Track 02 patch:

   Startling Odyssey 2 [PCE][T-ENG][TruMisery] v1.0 [track 02].xdelta

4. Leave checksum validation enabled and apply the patch. Wait for
   the patcher to report success before continuing.

5. If your patcher creates a separate output file, use that file to
   replace Track 02 in your working copy. The patched BIN must have
   the exact filename shown in step 2 so the CUE can find it.

6. OPTIONAL - Patch Track 52 if you also want the backup data track
   translated. Otherwise, leave Track 52 unchanged and go to step 7.

   For "Original file", select the clean Japanese Track 52 from your
   working copy:

   Startling Odyssey II - Maryuu Sensou (Japan) (Track 52).bin

   For "XDelta patch", select the optional Track 52 patch:

   Startling Odyssey 2 [PCE][T-ENG][TruMisery] v1.0 [track52].xdelta

   Apply it with checksum validation enabled. If a separate output
   file is created, use it to replace Track 52 in your working copy,
   keeping the exact BIN filename shown above. Each patch must be
   applied to its matching track.

7. Load the CUE file in your emulator or disc-image loader:

   Startling Odyssey II - Maryuu Sensou (Japan).cue

   Keep the CUE and all BIN files together. When burning a disc, use
   the CUE as the disc layout rather than burning Track 02 by itself.


TRACK 02 FILE VERIFICATION
--------------------------

These values identify the original and translated Track 02 files.
Both files are 51,327,696 bytes. File size alone does not verify them;
compare the SHA-256 checksum if you need to confirm an exact match.

Original Japanese Redump Track 02 - SHA-256:
3D691FB8ECA8AAAA6BB24196886EAD93EB6FEB2CC97EC78A9D096941985A6F8A

English v1.0 Track 02 - SHA-256:
65DFF78240F3EB757A87752FF28E409E29D3DE3D6CEFAEAD099CCCB0468EE913


PATCHING TROUBLESHOOTING
------------------------

- Checksum error: confirm that you selected a clean Japanese Redump
  BIN and the patch for that same track (02 or 52). Do not apply
  either patch to the 2010 translation or an already patched file.
  Keep checksum validation enabled.

- Missing tracks or audio: keep all BIN files beside the CUE, retain
  their original filenames, and launch the CUE rather than a BIN.

- Game still appears untranslated: check that you launched the CUE
  from your patched working folder, and verify the English Track 02
  checksum above.

TESTING
-------

I played through the entire game in GearGrafx. I also played portions
of the game on a Core GrafX with an HD System3 Pro and on an NTSC
TurboDuo using a burned CD.

Based on those tests, I expect the game to play through on both systems,
though I haven't completed a full playthrough on original hardware.
