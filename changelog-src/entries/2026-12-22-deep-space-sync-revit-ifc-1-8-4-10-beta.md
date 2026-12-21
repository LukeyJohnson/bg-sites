---
id: r-2026-12-22
title: Deep Space Sync 1.8.4.10 beta adds Revit 2026 and 2027
date: 2026-12-22
category: DS Sync for Revit
category_source: manual
sources: release-notes
---
Deep Space Sync now includes add-ins for Revit 2026 and 2027 in one beta installer covering Revit 2018 through 2027. The standalone IFC Sync app is included in the same MSI.

## What's new

- Revit 2026 uses a .NET 8-compatible build. Revit 2027 uses .NET 10 and registers the add-in in Autodesk's new machine-wide location.
- Every included Revit version uses the same Sync Options. Use the parameter whitelist to select which parameters to upload and Skip Empty to omit blank values.
- The new targets use the current Revit APIs for element IDs, Assembly Code and grid intersections. Scheduled cloud model sync in Revit 2027 discovers the available regions through Revit.

## Install and test

Close Revit before upgrading. On an approved Windows test machine, install the [beta signing pack](https://cdn.deepspacesync.com/beta/releases/1.8.4.10/DeepSpaceSync-Revit-IFC-Beta-Signing-Pack.zip) and run the [1.8.4.10 beta MSI](https://cdn.deepspacesync.com/beta/releases/1.8.4.10/DeepSpaceSync-Revit-IFC-1.8.4.10-Beta-Installer.msi). You can also find the latest beta in [Horizon](https://hub.deepspacesync.com/auth/horizon/manage/discover) under **Discover → DS Pro → Pro Software**.

This is a development-signed beta. Confirm the Deep Space ribbon loads in your Revit version, then try a baseline sync and a sync with the whitelist and Skip Empty enabled on a test model. The sync service still uses 32-bit IDs for some fields, so larger Revit IDs cannot be sent through those fields.
