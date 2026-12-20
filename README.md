# kov-build

Build-only repo for world-of-void.

No game source lives here. The workflow in `.github/workflows/` checks out the
private game repository with a stored token, builds the Windows package with the
official NVGT toolkit, and uploads the package as a run artifact.
