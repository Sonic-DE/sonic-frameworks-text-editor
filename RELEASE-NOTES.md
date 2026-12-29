# Sonic Frameworks Text Editor Release Notes

Sonic Frameworks Text Editor is the full-featured text editing component built into SonicDE's editors and other apps.

## 6.33.0 (2026-12-29)

- Find All and Replace All now tell you when there are too many matches to highlight them all.
- Switching between the search bar and the replace bar while Replace All is still working keeps the
  Cancel button, and a second Replace All can no longer leave the document in an unfinished edit.
- After you undo a replacement that removed lines, a search in the selection only includes those lines
  again.
- The number of matches found now shows correctly in Croatian, Farsi, Frisian, Gujarati, Hindi,
  Kurdish, Macedonian, Maithili, Malayalam and Occitan, where it used to say nothing was found.
- Behind the scenes: the build no longer warns about an outdated remote-storage check, unused
  debugging code was removed, and the editor now logs through SonicDE's own logging.

## 6.31.0 (2026-10-20)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.30.0 (2026-09-12)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.29.0 (2026-08-07)

- Behind the scenes: better support for code editors and restored the project's code formatting rules.
