# File selection and migration policy
7 December 2026. Local Windows folder inventory not yet accessible. This policy applies once actual files are compared with GitHub.

| Material | Treatment |
|---|---|
| Canonical manuscript and full screenplay DOCX/PDF | Push verified originals into 00_ORIGINAL_MANUSCRIPT (screenplay subfolder); mark read-only sources |
| Approved character/locations/props and reference-only candidates | Push to respective asset directories; mark approval status explicitly, preserve reference IDs |
| Original v4/v4.3/v4.5 master ZIPs | Preserve in historical directories or private archive store; do not expand every version into duplicate active assets |
| Episode 01a and 01b | Preserve archive lineage; one active copy of each unique motion clip with original and renamed aliases; keep variant archives offline or LFS/release when appropriate |
| Historical episode prompts, templates and reading edition | Archive, not active production instructions |
| Six-minute short-film documents | Keep existing alternate directory unchanged |
| Current 30–60-minute plan | Active 09_LONG_FORM_MOVIE_ADAPTATION and current master rules |
| Rejected footage | Local reserve or separate archive if useful for diagnosing failures; never mark accepted |
| Temp files, Blender caches, render intermediates, duplicate downloads | Exclude from Git |
| Tokens, credentials, API keys, private account exports | Exclude; review archives before public transfer |

Compare SHA-256 first; names alone are insufficient. Do not delete or move local originals during initial import. GitHub is public at last check, so private visibility is recommended before unpublished media and full source uploads. Ordinary Git file limit is 100 MiB and browser upload limit is 25 MiB; prefer Git LFS or private release assets for large media rather than splitting files arbitrarily. Confirm storage and billing implications first. Do not assume that a README or hash record means a binary exists in GitHub.

## Verification
Record exact destination, source archive/path, hash, approval and status. After upload, verify actual tree and commit; verify LFS object availability or release asset separately. Keep one source of truth for active files; historical originals remain immutable. Current status: local PC unavailable, only two mounted historical archives could be rechecked; no binary transfer performed.
