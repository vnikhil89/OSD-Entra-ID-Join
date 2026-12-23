# Entra ID join with a provisioning package in OCI Object Storage

Every desktop built from the image downloads the current `.ppkg`, joins Microsoft Entra ID and enrolls in Intune. To renew the enrollment token, replace the file in the bucket. A new image is not needed.

Replace every value in `<angle brackets>` with your own.

## 1. Bucket

1. Create a bucket and keep its visibility **Private**.
2. Upload the provisioning package, for example as `OSD.ppkg`.
3. Copy the object's URL: bucket > object > **View object details** > **URL path (URI)**.

       https://objectstorage.<region>.oraclecloud.com/n/<namespace>/b/<bucket>/o/<object>.ppkg

The package contains an enrollment token. Do not use a public bucket or a pre-authenticated request, and never commit a `.ppkg` to this repository.

## 2. Dynamic group

The rule must match the image-build VM **and** the deployed desktops:

    Any {instance.compartment.id = '<desktop compartment OCID>'}

If the image is built in another compartment:

    Any {instance.compartment.id = '<desktop compartment OCID>', instance.compartment.id = '<image-build compartment OCID>'}

## 3. Policy

### Statement for the desktops (required)

    Allow dynamic-group '<domain>'/'<dynamic group>' to read objects in compartment id <bucket compartment OCID> where all {target.bucket.name='<bucket>', target.object.name='<object>'}

- `<domain>` is the identity domain of the dynamic group, usually `Default`.
- `<object>` is the plain object name, such as `OSD.ppkg`. If the object is in a folder, write the `/` here, not the `%2F` shown in the URL.
- `in tenancy` instead of `in compartment id ...` also works, but only in a policy created in the root compartment.

### Statements for people who renew the package (only if they are not OCI administrators)

    Allow group '<domain>'/'<admin group>' to read buckets in compartment id <bucket compartment OCID>
    Allow group '<domain>'/'<admin group>' to manage objects in compartment id <bucket compartment OCID> where target.bucket.name='<bucket>'

### Create the policy

1. In the OCI Console, open **Identity & Security > Policies**.
2. Select the bucket's compartment, or the root compartment.
3. Select **Create Policy**, enter a name and description, and switch to the manual editor.
4. Paste the statement and create the policy.

### Update the policy

Update it when the bucket, object name, bucket compartment, dynamic group or identity domain changes.

| What changed | What to edit |
| --- | --- |
| Bucket name | `target.bucket.name` |
| Object name or folder | `target.object.name` |
| Bucket moved to another compartment | The OCID after `in compartment id` |
| Dynamic group or its domain | `'<domain>'/'<dynamic group>'` |
| Desktops deployed in a new compartment | The dynamic group rule, not the policy |

A new bucket, object name, region or namespace also changes the object URL stored in the image, so it needs a new image. To avoid that, keep the same object name when you renew the package.

In the Console: **Identity & Security > Policies**, select the compartment, open the policy, edit its statements and save.

With the OCI CLI, save the current statements first, because an update **replaces all statements** in the policy:

    oci iam policy get --policy-id <policy OCID> --query "data.statements" > statements.json

Edit `statements.json`, keep every statement you still need, then run:

    oci iam policy update --policy-id <policy OCID> --statements file://statements.json --version-date ""

### Test the policy

Wait a few minutes for the change to apply. Then run the preparation script on the image-build VM, select mode 3, option 1, and paste the object URL. Continue only when it shows:

    OK: '<object>' was downloaded from bucket '<bucket>'. It is not stored in the image.

This tests the build VM. Also deploy one desktop and check its log (step 6).

## 4. Entra ID and Intune

- **Entra admin center > Mobility > Microsoft Intune:** the MDM user scope is All, or a group containing the account that requested the token.
- **Intune:** the Default device platform restriction allows Windows (MDM).
- Keep the `package_<GUID>` user that is created with the token. Deleting it revokes the package.

See [Bulk enrollment for Windows devices](https://learn.microsoft.com/intune/windows-bulk-enroll).

## 5. Build the image

1. Back up the boot volume, and keep a copy of the script outside the VM. The script deletes itself before Sysprep.
2. Run `OSD_Gold_Image_Prep_Script.ps1` as administrator. Select mode 3, then option 1.
3. After Sysprep, wait until the instance is **Stopped**. Do not start it before the image is created.
4. Create the custom image and add the tag `oci:desktops:is_desktop_image` = `True`.

The launcher downloads the script from the URL in its `ScriptUri` parameter. If this repository is copied or renamed, update that URL. Otherwise the launcher can overwrite this version with another one.

## 6. Verify a desktop

Allow about 15 minutes after the first restart, then run as administrator:

    Get-Content C:\ProgramData\OSD\entra_ppkg.log
    dsregcmd /status

Expect `Provisioning package applied` and `AzureAdJoined : YES`. In the Entra admin center, the device's MDM column should show Microsoft Intune.

## 7. Renew the package

The token lasts 180 days at most. Renew it about two weeks early:

1. Create a new package with a new bulk token in Windows Configuration Designer.
2. Upload it under the same object name. This example uses `OSD.ppkg`; use the name you gave the script:

       oci os object put --namespace-name <namespace> --bucket-name <bucket> --name OSD.ppkg --file OSD.ppkg --force --region <region>

3. Deploy one test desktop from the existing image.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Script pauses at "Checking the OCI Object Storage PowerShell module..." | It downloads without showing progress. Wait 5 to 10 minutes, then check access to www.powershellgallery.com on port 443. |
| `NotAuthorizedOrNotFound` | Bucket and object names in the policy, the compartment OCID, the domain, and the dynamic group rule. |
| Package applied, but `AzureAdJoined : NO` | Restart once, then confirm the token has not expired. |
| In Entra ID, but MDM shows None | Restart and wait 15 minutes, then check step 4. |
| No `entra_ppkg.log` | Confirm the desktop was created from the new image. |

If a package leaks, delete its `package_<GUID>` user in Entra ID, then upload a new package. The read permission belongs to the VM, so a user on a desktop could also download the package.
