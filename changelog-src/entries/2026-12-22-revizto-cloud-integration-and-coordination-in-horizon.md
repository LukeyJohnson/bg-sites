---
id: r-2026-12-22-c
title: Revizto cloud integration, and Revizto Coordination in Horizon
date: 2026-12-22
category: DS Pro for Design
category_source: manual
sources: release-notes
---
Deep Space now reads your Revizto issues straight from Revizto's cloud, every night, with no desktop export or spreadsheet upload. The **Revizto Coordination** dashboards that use that data now open in Horizon.

## What's new

- **Revizto Issues integration.** Connect a Deep Space project to a Revizto project under **Manage → Integrations → Project Integrations → Revizto Issues → Configure**. Sign in with Revizto, pick the licence and project, and save. Deep Space syncs that project's issues every night, and the **Sync** button refreshes them whenever you need. The connection is read-only: Deep Space never changes anything in Revizto.
- **Deep Space is a Revizto preconfigured app.** Revizto lists Deep Space in its Developer portal, so your Revizto account admin only has to switch it on once for your whole account.
- **The same data as before.** Each sync stores issues in the same shape as the old desktop export, so existing reports and dashboards keep working. That includes status history, comments, locations, clash group GUIDs and names, and the IDs of the clashing elements.
- **Revizto Coordination in Horizon.** Open it from **DS Pro → Revizto Coordination** on any project where it is enabled. All its pages are there (AI, Overview, Location, Time, Priority, Age, Issues, ROI and Report), and it follows the project picker.
- **Refresh when you want.** Use **Refresh Dataset** on the page to load the latest synced issues into the dashboards.

## Why we built this

- **No more desktop exports.** Issues used to come from a scheduled export on a Windows machine, or a manual spreadsheet upload. The cloud sync runs on Deep Space's own platform.
- **Reliable.** A re-run on the same day replaces that day's data rather than adding a copy, so reports never count an issue twice.
- **One place to work.** Coordination dashboards sit in Horizon beside the rest of DS Pro, under the same sign-in.

## What you need to do

1. Ask your Revizto account admin to switch on Deep Space: in Revizto Workspace go to your account → **Tools: Manage account info → Developer portal → Preconfigured apps → Deep Space**, and switch it on.
2. Contact your Deep Space support team to connect your projects and enable Revizto Coordination in Horizon. If you already use Revizto Coordination in DS Pro, nothing changes in your data.
