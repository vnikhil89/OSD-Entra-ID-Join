# OSD Entra ID Join

> **Independent project.** The original project is published by **TestThingsTech**. This copy is not an Oracle product and is not affiliated with, endorsed by, or supported by Oracle. It is provided as-is without warranty.

A PowerShell helper for preparing a Windows gold image for Oracle Cloud Infrastructure (OCI) Secure Desktops.

## Included files

- **OSD_Gold_Image_Prep_Launcher.ps1** downloads the latest full script from this repository, caches it beside the launcher, and starts it. If GitHub is unavailable, it can use the existing cached copy.
- **OSD_Gold_Image_Prep_Script.ps1** is the interactive image preparation script.
- **docs/ENTRA_ID_OBJECT_STORAGE.md** explains Entra ID join with a package in OCI Object Storage.

> **This copy** is based on [TestThingsTech/OSD-Gold-Image-Prep-Script](https://github.com/TestThingsTech/OSD-Gold-Image-Prep-Script). The launcher downloads from this repository. While the repository is private, that download fails and the launcher uses the script beside it, so keep both files in the same folder.

## What the preparation script does

Based on your selections, it can:

- Check Windows Update status and detect pending reboots.
- Enable Remote Desktop and apply image-preparation settings.
- Prepare an image for OCI Secure Desktops without a directory join, with Active Directory domain join, or with Entra ID join using a provisioning package.
- Use instance tags, OCI Vault secret OCIDs, or manually entered credentials for AD join configuration.
- Create Cloudbase-Init configuration and Sysprep unattend files.
- Optionally remove AppX packages and the current local user before Sysprep.
- Run Sysprep with generalize, OOBE, and shutdown options.
- After Sysprep is confirmed, remove the launcher and cached full script from the launch folder.

## Quick start

1. Download **OSD_Gold_Image_Prep_Launcher.ps1**.
2. Place it in the folder where you want the script cache to be stored.
3. Run PowerShell as Administrator and execute:

    .\OSD_Gold_Image_Prep_Launcher.ps1

4. Follow the prompts and carefully review all selections before confirming Sysprep.

> **Important:** Sysprep generalizes the image and shuts down Windows. Test this process on a non-production image first.

## Requirements

- A Windows image intended for OCI Secure Desktops.
- PowerShell with Administrator privileges.
- Internet access to GitHub for launcher updates.
- Cloudbase-Init installed and configured for the OCI Secure Desktops workflow.
- For Entra ID join, a .ppkg provisioning package in a private OCI Object Storage bucket (recommended), or exactly one .ppkg file beside the full preparation script.

## Entra ID join with OCI Object Storage

With mode 3, option 1, each deployed desktop downloads the current .ppkg from Object Storage. To renew the enrollment token, replace the object in the bucket. A new image is not needed.

1. Upload the .ppkg to a **private** bucket.
2. Put the image-build VM and the desktops in a dynamic group, and add this policy:

       Allow dynamic-group <group> to read objects in compartment id <bucket compartment OCID> where all {target.bucket.name='<bucket>', target.object.name='<object>'}

3. Run the script, select mode 3, then option 1, and paste the object URL:

       https://objectstorage.<region>.oraclecloud.com/n/<namespace>/b/<bucket>/o/<object>.ppkg

4. Before the token expires (180 days at most), upload the renewed package under the same object name. This example uses `OSD.ppkg`; use the name you gave the script:

       oci os object put --bucket-name <bucket> --name OSD.ppkg --file OSD.ppkg --force

Full guide, including how to create and update the policy: [docs/ENTRA_ID_OBJECT_STORAGE.md](docs/ENTRA_ID_OBJECT_STORAGE.md)

Each desktop writes its result to `C:\ProgramData\OSD\entra_ppkg.log`.

## Security notes

Do not commit passwords, tokens, Vault secrets, provisioning packages, or other credentials to this repository. Use your organization's approved secret-management method whenever possible.

The script keeps its log, generated scripts and temporary files in `C:\ProgramData\OSD`, which only SYSTEM and Administrators can open. It installs PowerShell 7 only if the installer is signed by Microsoft.

Know these limits before production use:

- **Instance principal:** any user on a desktop can use the VM's OCI permissions. Give the dynamic group only the read access it needs, and treat the `.ppkg` as something desktop users could obtain.
- **Manual AD credentials:** the password is stored as plain text in the image until a desktop joins the domain. Prefer the OCI Vault mode, with a delegated join-only account.
- **Windows Update:** the default answer disables it on deployed desktops. Choose `n`, or rebuild the image regularly with current patches.
- **First RDP sign-in:** until the first user signs in, all authenticated users can use Remote Desktop on that desktop. Limit network access with security lists or NSGs.
- **Launcher:** it runs whatever is on this repository's `main` branch, elevated. Protect that branch, or pin a reviewed version with `-ExpectedSha256`.


## License

MIT. See [LICENSE](LICENSE). Based on the original project by [TestThingsTech](https://github.com/TestThingsTech/OSD-Gold-Image-Prep-Script).
