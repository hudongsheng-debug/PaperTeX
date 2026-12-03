# PaperTeX for iPad Support

Support email: [hudongsheng356@gmail.com](mailto:hudongsheng356@gmail.com)

Email us if you have trouble opening a project, compiling a document, or exporting a PDF, or if you want to report an interface or feature issue. Use “PaperTeX iPad” followed by a brief description of the issue as the subject.

## Getting Started

1. Open PaperTeX, pick a template such as Chinese Thesis or Multi-file Thesis from the template library, and tap Create. For existing work, choose Open Document for a UTF-8-encoded `.tex` file or Open Project for an entire folder.
2. The star in the project tree marks the main file used for compilation. To change it, use Set Main File in the project actions menu. Tap Side by Side in the toolbar to view the source and PDF together.
3. Tap Compile or press **⌘↩**. PaperTeX compiles offline by default with bundled LaTeX packages and fonts. You can compile your latest edits before saving them.
4. After compilation succeeds, tap Export PDF. If you edit the manuscript, compile it again before exporting the updated PDF.

## Journal Templates, Supplementary Files, and Large Projects

- Keep the complete folder or ZIP archive provided by the journal, including any `.cls`, `.sty`, `.bst`, and `.bib` files, images, and subfolders. Choose Import Project ZIP from the template library, or extract the archive first and choose Open Project in the editor.
- For larger local projects, use Open Project to open the folder directly and check that your iPad has enough free disk space for temporary files. ZIP import, whole-project sharing, and backups use different workflows and have different size limits.
- Use **+** above the project tree to add supplementary files. Select a PDF, PNG, or JPEG in the tree to preview it in the workspace. Before removing an item, check whether you are removing a recent entry, a template copy, or an actual project file.

## Troubleshooting Compilation

- **Main file or image missing.** Open the project folder, set the correct entry-point `.tex` file as the main file, and check relative paths, extensions, and capitalization. For files in iCloud Drive, make sure they have been downloaded to your iPad.
- **Package or class file missing.** Include the journal’s class, package, and bibliography style files in the project folder, then compile again. The offline engine includes a selection of TeX resources. Some templates require a different TeX engine, system fonts, or external scripts. Compatibility depends on the template’s requirements.
- **Compilation succeeds but the PDF is out of date.** Check that you are compiling the correct main file. Save your changes, compile again, and then export the PDF.
- **Compilation fails.** Open the compilation log from the toolbar and look for the first error, the filename, and the line number. You can include the relevant lines in your support email after removing sensitive information.

## Optional HTTPS Compilation

In Settings → Compilation, choose HTTPS Service and enter your service’s HTTPS base URL and access token. Your iPad must be able to reach the server and trust its HTTPS certificate. If the server is on your local network, grant local network access when iPadOS prompts you.

If remote compilation fails, check the URL, access token, and connection. For a multi-file project, confirm that the service supports project uploads. To return to offline compilation, select the local compilation option in Settings.

## Sentence-by-Sentence Review and iCloud

- Choose Sentence-by-Sentence Review from the toolbar’s More menu, find the relevant sentence, and add a comment. You can share a review webpage, collect the comment package downloaded by the recipient, and merge it using Import Comments.
- In Settings → iCloud, select an iCloud Drive folder. You can then copy the current project or create a backup as needed. Open Saved Projects to see local projects, synced projects, and backups. If files have yet to appear on another device, check their iCloud Drive sync and download status in the Files app.
- If you cannot connect to a shared project, check your team’s collaboration service address, your network connection, and your invitation permissions. Keep creation tokens, invitation codes, and connection codes out of support emails.

## Reporting an Issue

Include the PaperTeX version, iPadOS version, iPad model, time the issue occurred, steps to reproduce it, and what you expected and observed. For compilation issues, you can also include the first error and a few surrounding lines, the template source, and the main filename. Send a small example that reproduces the issue where possible. Remove unpublished manuscripts, private author information, and access credentials from attachments.

For information about data processing, backups, and deletion, see the [PaperTeX for iPad Privacy Policy](PaperTeX-iPad-Privacy-Policy.md).
