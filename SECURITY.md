# Security policy

## Reporting a vulnerability

Please do not open a public issue. Report it privately on GitHub: in the repository of the package, **Security →
Report a vulnerability**. Only the maintainer sees the report.

Give the package and version, what an attacker can do, and the smallest input or steps that show it.

## What happens next

- The report is acknowledged within 7 days.
- Once confirmed, a fix is prepared in a private fork and released as a patch of every supported version (see
  [which versions get fixes](SUPPORT.md#which-versions-get-fixes)), with a GitHub security advisory and, when it
  applies, a CVE. You are credited in the advisory unless you ask not to be.
- Please keep the details private until the advisory is published, or for 90 days after your report, whichever
  comes first.

## Worth knowing

- The translator sends the texts of your files to the providers you configure (DeepL, Google, a language model…):
  what they do with them is their policy. Keep secrets out of language files, or use a provider on your own server
  (LibreTranslate, a local model).
- Files are parsed, never executed: PHP language files are read with a parser, XML without loading anything from
  the network (no external entities; XLIFF with a DOCTYPE is refused).
