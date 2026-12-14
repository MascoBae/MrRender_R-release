# Mr Render Studio for Revit

[Download the latest release](https://github.com/MascoBae/MrRender_R-release/releases/latest) · [All releases](https://github.com/MascoBae/MrRender_R-release/releases)

Windows x64 · Autodesk Revit 2026.5 or a later update in the Revit 2026 series

This repository distributes the installer for Mr Render Studio. In **Assets**, choose the ZIP beginning with **Mr-Render-Studio-Revit-2026.5-** and the matching **.zip.sha256** file. GitHub’s automatic source archives contain the release repository's documentation only.

## Install or update

1. This preview is unsigned. Review the publisher and installer script before running it. Compare the SHA-256 of your download with the matching checksum. In PowerShell, use `Get-FileHash -Algorithm SHA256 -LiteralPath '<path to the ZIP>'`.
2. Extract the entire ZIP. Open PowerShell in the extracted folder containing `Install.ps1` and run `.\Install.ps1` as the current Windows user.
3. Save your work and restart Revit. Open a project with a 3D view and choose **Mr Render Studio → Live Render → Mr Render Studio**.
4. On the same ribbon, **Check for Updates** checks for a newer compatible installer. Automatic checks run at startup and every six hours when Revit is idle. You can turn them off in the update window.

The update check reads public release metadata from GitHub. It sends no model content or credentials. Updates require a manual download and installation. The optional AI rendering feature can send reviewed image content and prompts to a provider and can incur charges.

To remove the registration, run `.\Install.ps1 -Unregister` from the extracted folder and restart Revit. Existing texture files are preserved.
