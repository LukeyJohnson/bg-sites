---
id: r-2026-10-14
title: Deep Space Sync for Navisworks 1.2.6.0 beta lists every file on the Sync screen
date: 2026-10-14
category: DS Sync for Navisworks
category_source: manual
sources: release-notes
---
Deep Space Sync for Navisworks 1.2.6.0 beta fixes syncing from Navisworks files that have other models appended to them, such as an NWF with a Rhino, IFC or DWG model. The Sync screen now lists every file in the document and shows which ones still need to be registered in Deep Space.

## What's new

- **Every file is listed.** A file that is not registered in Deep Space now shows as a greyed-out row ending "(not registered: use Configure to add it)" instead of being left off the list.
- **A clearer link count.** The counter now reads, for example, "1 Navisworks link found (0 registered)". An NWF with an appended Rhino (.3dm), IFC, DWG or other model no longer reports "0 Navisworks Links files found".
- **No error when the host file is not registered.** Opening Sync no longer fails with "Object reference not set to an instance of an object". The host file shows as a greyed-out row with the same hint. If you press **Engage** when nothing is registered, the add-in tells you to register files with **Configure**.
- **Ticking the host file syncs the whole document.** When the host file is ticked, **Engage** syncs the whole document under the host file only. Before, ticked links could cause the host file's data to be filed under a link.
- **Models are matched by source file name too.** A model registered as `Proxy_02.3dm` is found even when Navisworks shows it under a different title.
- **Appended files of any format appear in Analytics.** Nested appended files, not only `.nwc` files, are now recorded under their own file name.
- **A log file for troubleshooting.** Sync and extraction messages are now written to `%APPDATA%\DeepSpace\navisworks_addin_log.txt`, so a failed sync is easier to diagnose.

## Install and test

This beta supports Navisworks Manage 2020 to 2025. Close Navisworks before you upgrade.

1. Download the [beta signing pack](https://cdn.deepspacesync.com/beta/navisworks/releases/1.2.6.0/DeepSpaceSync-Navisworks-1.2.6.0-Beta-Signing-Pack.zip), extract it and run `Install-DeepSpaceDevelopmentTrust.cmd` once as your own Windows user. Skip this step if you did it for an earlier beta.
2. Run the [1.2.6.0 beta MSI](https://cdn.deepspacesync.com/beta/navisworks/releases/1.2.6.0/DeepSpaceSync-Navisworks-1.2.6.0-Beta-Installer.msi) as the Windows user who runs Navisworks, not as an administrator.
3. Start Navisworks, open a file that has other models appended, and open **Sync**.

The installer replaces version 1.2.0.0 and earlier betas. Your login and region settings are kept. You can also find the latest beta in [Horizon](https://hub.deepspacesync.com/auth/horizon/manage/discover) under **Discover → DS Pro → Pro Software**. The full [release notes](https://cdn.deepspacesync.com/beta/navisworks/releases/1.2.6.0/DeepSpaceSync-Navisworks-1.2.6.0-Beta-Release-Notes.pdf) are available as a PDF.

This is a development-signed beta, so your browser may warn you when you download the MSI. A linked model must still be registered with **Configure** before it can be synced on its own. When only the host file is registered, ticking the host file syncs every appended model under the host file.
