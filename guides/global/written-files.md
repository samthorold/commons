# Files a program writes and checks back

Detail for the [Global Guide](../global.md). Read when writing a program that writes files it, or a test, later checks back (recorded fixtures, generated files, snapshots).

- **Files a program writes and checks back are written as the hooks would leave them** (recorded fixtures, generated files: ending in a newline, no trailing whitespace). *Why:* otherwise a hook rewrites the file on commit, and anything that hashes it, compares it byte for byte or checks it is unchanged breaks. Fix the writer; excluding the files from the hooks is the fallback.
- **A file named after request text (a search's words, a URL path) gets a name unique by construction**: a readable slug plus a short hash of the exact text, with path separators escaped. And a check that each kept file answers the request its name says, and that no two names differ only in case. *Why:* macOS's filesystem ignores case, so "UK government" and "UK Government" become one file there: the second overwrites the first, the replay passes locally, and only CI on Linux finds the missing file.
