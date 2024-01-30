## Frequency

Windows Installers of the _OpenStudio CLI For Revit_ are generally released in two cases.

1. OpenStudio releases a new stable version, e.g. `OpenStudio-vX.Y.0`.
   - The installer's _minor_ version should be incremented, e.g. `x.2.z`.
2. Measure fixes and/or improvements.
   - The installer's _patch_ version should be incremented, e.g. `x.y.1`.

## Instructions

1. Commit all changes for the new release, which is important for release notes since it will point to a specific commit.
2. Draft a new release.
3. Create a new tag according to above[^1].
4. Attach the _signed_ MSI file(s).
5. Generate release notes.

[^1]: Tags can also be created via Git commands. https://git-scm.com/book/en/v2/Git-Basics-Tagging