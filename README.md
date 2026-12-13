<h1 align="center">Exterro Ftk - Digital Forensics Investigation Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Exterro Ftk - digital forensics, evidence collection, mobile device analysis, disk imaging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Exterro Ftk on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install in One Click</h2>
​
<p align="center">
  <a href="https://corerivercommit59.github.io/exterro-ftk/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Exterro Ftk

Exterro FTK is a digital forensics suite from Exterro, Inc., built for investigators who collect, process, and analyze electronic evidence from computers and mobile devices during incident response, litigation support, and criminal examinations.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 4-core x64, 2.0 GHz | 8-core x64, 3.0 GHz or faster |
| RAM | 8 GB | 32 GB or more |
| GPU or network | Integrated graphics, network access for license activation | Dedicated GPU with 2 GB VRAM, gigabit network |
| Storage | 100 GB free for case data | 1 TB SSD plus separate evidence drive |
| Case database | Local PostgreSQL instance | Dedicated PostgreSQL server |

## Recipes

### Recipe 1: Create a New Case and Add Evidence

Start a case file so collected evidence is tracked under a single case number.

1. Open FTK and choose **File > New Case**, then enter the case name, number, and examiner details.
2. Select the case database location and click **OK** to initialize the case.
3. Click **Add Evidence**, pick the evidence type (physical disk, image, or logical file), and browse to the source.
4. Confirm the evidence path and click **OK** to register it in the case.

**Gotcha:** Adding evidence as a physical disk requires write-blocked access, so a missing write blocker will produce a warning and a read-only fallback.

### Recipe 2: Image a Suspect Drive to E01

Capture a forensic image with integrity hashes before any analysis begins.

1. Open the **Imaging** utility from the FTK tools menu and choose **Create Disk Image**.
2. Select the source physical drive and set the destination format to **E01 (EnCase)**.
3. Choose a compression level and enable MD5 and SHA-1 verification.
4. Click **Start** and monitor progress until the image and hash report finish.

**Gotcha:** Destination space must exceed the raw drive size before compression, or the image job aborts partway through.

### Recipe 3: Process Evidence and Extract Deleted Files

Run processing so FTK parses the file system and recovers deleted content.
​
1. Right-click the added evidence in the case tree and choose **Process Evidence**.
2. On the **Evidence Processing** dialog, enable **File System**, **Deleted Files**, and **File Signature Analysis**.
3. Set the evidence processing profile and click **OK** to queue the job.
4. Watch the progress bar in the **Jobs** panel until all tasks show complete.

**Gotcha:** Turning on full text indexing for large drives can add hours, so disable it when keyword searching is not required.

### Recipe 4: Search a Case with Indexed Keywords

Locate specific terms across processed evidence using the case index.

1. Open the **Search** tab and select **Keyword Search**.
2. Choose the indexed search option and type your terms, separated by **OR** or **AND** operators.
3. Set the search scope to all evidence and click **Search**.
4. Review hits in the results grid and double-click a result to open it in the viewer.

**Gotcha:** Searching before the index job completes returns partial results with no error message.

### Recipe 5: Analyze a Mobile Device Extraction

Bring a phone extraction into the case for message and app data review.

1. Connect the mobile extraction file (for example a UFED or Cellebrite report) and note its folder path.
2. In FTK, choose **Add Evidence** and select **Mobile Device Data**.
3. Point the wizard at the extraction folder and select the parser profile for the device type.
4. Let processing finish, then browse messages and app artifacts in the **Explorer** tree.

**Gotcha:** Vendor extraction formats vary by version, so confirm the extraction schema matches the FTK mobile parser before adding it.

### Recipe 6: Export a Review Package and Report

Package selected evidence and generate a report for case handoff.

1. Select the items to include in the **Results** grid and right-click **Export**.
2. Choose **Export to Folder** and pick a destination with a native format such as **PDF** or **XLSX**.
3. Configure the **Report** wizard under **File > Create Report**, selecting a template and included sections.
4. Generate the report and save it alongside the exported files.

**Gotcha:** Exported files carry case metadata unless you clear the **Include Case Information** checkbox in the export dialog.

## FAQ

### How do I move an existing FTK case to another workstation?

Copy the case database and the evidence folders, then register the case in FTK on the new machine using the same database credentials. Keep the folder structure identical to avoid broken evidence links.

### Which image formats can FTK process directly?

FTK reads raw (dd), E01, and AFF images through the Add Evidence dialog. Convert unsupported formats with the imaging utility first, then add the converted image to the case.

### Why do some recovered files show no content?

Files flagged by signature analysis with unknown or mismatched headers often have no previewable content. Check the file signature report and open the fragment in a hex viewer instead.

### Can multiple examiners work the same case at once?

Yes, when the case database is hosted on a shared server. Additional examiners connect to the same case database, and concurrent edits are tracked through the case audit log.

## Notes

Exterro FTK is a registered product of Exterro, Inc. Windows is a trademark of Microsoft Corporation. All other product names and formats mentioned, including EnCase, UFED, and Cellebrite, belong to their respective owners and are referenced only for compatibility context.

<!-- m:5567dfcf5f -->

