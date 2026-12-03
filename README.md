<h1 align="center">Jetbrains Upsource 2026 - Code Review and Repository Analytics on Windows 10/11</h1>

<p align="center"><i>Jetbrains Upsource 2026 is a code review and repository analytics platform from JetBrains, built for engineering teams that want structured review boards on top of their existing Git and Mercurial repositories. It suits teams auditing pull requests, tracking project activity, and searching code across branches from a single Windows desktop install.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Upsource 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://daniela-dogan.github.io/jetbrains-upsource-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jetbrains Upsource 2026

Jetbrains Upsource 2026 is a code review and repository analytics platform from JetBrains, the company behind IntelliJ IDEA and ReSharper. Unlike hosting services that bundle review into a remote workflow, Upsource runs as a service you host yourself and connects directly to the repositories your team already uses, whether those are Git or Mercurial.

It was built for engineering teams that need to see review work organized by branch instead of scattered across email threads and chat. On Windows 10 and 11 it runs alongside your IDE, your Git client, and your issue tracker, indexing repository history so that reviews, code search, and activity dashboards all reference the same data. Because it reads repositories rather than owning them, it fits into an existing workflow instead of replacing it.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core 2.4 GHz | Six-core or better, 3.0 GHz+ |
| RAM | 8 GB | 16 GB or more |
| Network | Local network access to repositories | Gigabit LAN with dedicated server host |
| Storage | 20 GB free disk space | SSD with 100 GB+ for repository cache and indexes |
| Repository support | Git 2.x or Mercurial 5.x endpoint | Both Git and Mercurial with branch-level review sync enabled |

## What It Does

* Connects to existing Git and Mercurial repositories and imports their branches, commits, and file history into a review workspace.
* Builds branch-level review boards that group pull requests and changesets by branch so reviewers see the full context of a feature.
* Indexes source code so that search understands symbols, usages, and references rather than matching raw text strings.
* Runs per-project activity dashboards that chart commits, reviews, and contributor involvement over time.
* Tracks review state from opened through approved, flagging changesets that have not yet been reviewed.
* Links review discussions to specific lines and revisions so comments stay attached to the code they describe.
* Provides a web interface accessible from other machines on the network, letting reviewers work from any browser.

## Why It's Useful

When a team works on a long-lived feature branch, review comments tend to spread across wherever the changes were discussed. Upsource keeps every changeset on that branch in a single board, so a reviewer can walk through the whole feature in order instead of hunting through a pull request list. That matters most when a branch touches dozens of files over several weeks.

Searching a large repository for where a function is defined or called is slow if you only have a text editor. Upsource indexes the code so a search for a symbol returns the files that actually reference it, which shortens the trip from question to answer. For teams auditing pull requests, that search works hand in hand with the review board: find the usages, then inspect the review that changed them.

The activity dashboards answer a quieter question that comes up in planning: what did this project actually see over the last month. Commit volume, review turnaround, and which contributors were active all appear in one place. That is easier than assembling the same picture by hand from Git logs and spreadsheets.

## Getting Started

1. Download the Windows installer from the product page and run it, choosing a data directory on a drive with plenty of free space.
2. Open Upsource from the Start menu, then in the setup wizard create an administrator account and note the port it assigns.
3. Connect your first repository under Administration > Repositories by entering the Git or Mercurial URL and credentials for the endpoint you want to index.
4. Open the project created for that repository and pick a branch in the branch selector to load its review board.
5. Open a changeset on the board and leave one review comment to confirm that indexing and review state are working.
6. Invite a teammate from Administration > Users, then check that they can sign in from another machine on the network.

## Common Tasks

**Review a feature branch.** Select the branch from the branch selector, open its review board, and work through the changesets in order. Each changeset opens with its diff, discussion thread, and review status side by side.

**Find where a symbol is used.** Type the symbol into the search bar and filter results to definitions or usages. The results list jumps to the matching revision so you can inspect the surrounding code.

**Check project activity for the month.** Open the project's activity dashboard and set the date range to the past 30 days. Commit counts, review counts, and contributor activity appear as charts you can compare across projects.

**Search a Git and Mercurial setup at once.** With both repository types connected, use the global search and filter by project. Upsource returns matches from both sources in one result list.

## FAQ

### Does Upsource need to be installed on every developer's machine?
No. Upsource runs as a service on one Windows host, and developers reach it through a browser on the local network. Only the host machine needs the installer.

### Can Upsource review code in a repository that is already hosted elsewhere?
Yes. Upsource indexes repositories from an existing Git or Mercurial endpoint rather than requiring code to move into its own storage. Reviews and analytics are layered on top of those existing repositories.

### How fresh is the code that Upsource shows after a commit?
The service polls the connected repository on its sync interval, so new commits and branches appear after the next index pass. You can trigger a manual reindex from the repository administration page if you need results immediately.

### Can I limit which projects a teammate can see?
Yes. Access is managed per project from the administration area, so you can grant a user membership in one project without exposing the others on the same Upsource instance.

## Notes

Jetbrains Upsource 2026 is a product of JetBrains s.r.o. Git and Mercurial are maintained by their respective projects and are referenced here only to describe repository compatibility. All trademarks belong to their owners.