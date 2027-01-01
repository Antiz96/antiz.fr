---
title: "FOSS Recap 2026"
date: 2027-01-01T10:30:00+02:00
draft: false
---

Hey everyone! :wave:

As usual, here is a recap of all the noticeable FOSS related stuff I had the chance to work on in 2026. :smile:

See also the awesome 2026 wrap up of my FOSS mate and friend: [kpcyrd](https://vulns.xyz/2026/12/2026-wrapped/).

## Arch Linux

### Packaging

I pushed a total of 2275 packages to Arch Linux repositories.  
Most of them were packages updates but I also added some new packages to the repositories, such as (but not limited to):

- [librewolf](https://archlinux.org/packages/extra/x86_64/librewolf/) - In collaboration with [kpcyrd](https://vulns.xyz/)
- [mangowm](https://archlinux.org/packages/extra/x86_64/mangowm/)
- [chipass](https://archlinux.org/packages/extra/x86_64/chipass/)
- [git-pages](https://archlinux.org/packages/extra/x86_64/git-pages/)
- [git-pages-cli](https://archlinux.org/packages/extra/x86_64/git-pages-cli/)
- [umbriel](https://archlinux.org/packages/extra/x86_64/umbriel/)
- [luciole](https://archlinux.org/packages/extra/x86_64/luciole/)
- [diffoci](https://archlinux.org/packages/extra/x86_64/diffoci/)

### Infrastructure

In 2025, I [joined the Arch Linux DevOps team](https://lists.archlinux.org/archives/list/arch-devops@lists.archlinux.org/thread/NJWIMB5KNBOCTWVCGTQTO7OF6XHRKWHX/) as a "junior" DevOps.  
In early 2026, I have [officially been promoted to "full" DevOps](https://lists.archlinux.org/archives/list/arch-devops@lists.archlinux.org/thread/T4O2XBO3YQMWDD6GUMOCCOPB7MRIGCRX/)! :partying_face:

I also made several contributions to the Arch Linux infrastructure this year, such as (but not limited to):

- [Add IaC to deploy and maintain the new finance.archlinux.org server](https://gitlab.archlinux.org/archlinux/infrastructure/-/merge_requests/1160) - metabase server, used to track Arch Linux finances.
- [Add IaC to deploy and maintain an `arch-img-repro` instance](https://gitlab.archlinux.org/archlinux/infrastructure/-/merge_requests/1245) - The `arch-img-repro` project is a little rebuilder I wrote to verify the reproducibility of Arch Linux images, more details in the [`Reproducible Builds` chapter](#reproducible-builds).
- [Analysed and fixed an issue with our Security Tracker](https://gitlab.archlinux.org/archlinux/infrastructure/-/merge_requests/1313) - See also [this related issue](https://gitlab.archlinux.org/archlinux/infrastructure/-/work_items/898).

### Bumpbuddy

A huge amount of work has been done on the Bumpbuddy side and we were able to reach most of the mid / long term goals we presented last year! :tada:  
This has been made possible thanks the collective work and efforts of multiple people, so I won't limit this section to my own work this time. :hugs:

Here's a quick recap of the noticeable changes added this year:

- [I committed a fair amount of various fixes and improvement](https://gitlab.archlinux.org/archlinux/bumpbuddy/-/commits/master?ref_type=heads&author=Robin+Candau&committed_after=2026-01-01&committed_before=2027-01-01&page_size=50).
- [klausenbusk](https://github.com/klausenbusk) worked on [adding a web dashboard](https://gitlab.archlinux.org/archlinux/bumpbuddy/-/merge_requests/24) and [josie](https://josie.lol/) worked on [making it look awesome and consistent with other Arch Linux resources](https://gitlab.archlinux.org/archlinux/bumpbuddy/-/merge_requests/33). This new dashboard is available at <https://bumpbuddy.archlinux.org/>.
- [anthraxx](https://leventepolyak.net/) worked on [improving classification of new releases reports](https://gitlab.archlinux.org/archlinux/bumpbuddy/-/merge_requests/20).
- [jelle](https://vdwaa.nl/) worked on [integrating Bumpbuddy's data in the Arch Linux website](https://github.com/archlinux/archweb/pull/598), *finally* allowing us to entirely get rid of the "Flag Package Out-of-Date" *manual* button in favor of Bumpbuddy's automated "out-of-date" reports.
- [klausenbusk](https://github.com/klausenbusk) and I worked on [rewriting Bumpbuddy in Python](https://gitlab.archlinux.org/archlinux/bumpbuddy/-/merge_requests/40) for a "cleaner" codebase (makes it easier to work with complex data structure, allows to drop some custom / hacky snippets, and improves overall maintenance).

### Tooling

#### Devtools / `pkgctl`

As a follow-up to the milestones reached at the Bumpbuddy level, I kept working on its integration into our packaging tooling:

- [Add a feature to automatically close Bumpbuddy's 'out-of-date' issue when the matching version of the related package is released](https://gitlab.archlinux.org/archlinux/devtools/-/merge_requests/338).
- [Prevent releasing a package if the `nvchecker` configuration (used by Bumpbuddy) is not present](https://gitlab.archlinux.org/archlinux/devtools/-/merge_requests/358) - This change is still in discussion, not merged yet.

#### archiso

I fixed an accessibility issue in our ISO:

- [Fix the `livecd-sound` accessibility script](https://gitlab.archlinux.org/archlinux/archiso/-/merge_requests/440).

#### pacman-contrib

I submitted a few improvements to some of the pacman-contrib's scripts (not merged yet):

- [checkupdates: Add the --showignored option to include ignored packages](https://gitlab.archlinux.org/pacman/pacman-contrib/-/merge_requests/74).
- [pacscripts: Removing sudo auto-execution](https://gitlab.archlinux.org/pacman/pacman-contrib/-/merge_requests/75).
- [checkupdates: Removing sudo auto-execution](https://gitlab.archlinux.org/pacman/pacman-contrib/-/merge_requests/76).

#### archlinux-contrib

I improved a few of the archlinux-contrib's script and added a new one:

- [rebuild-todo: Drop irrelevant "pkg has already been rebuilt" check](https://github.com/archlinux/contrib/pull/109).
- [greposcope: Store diffoscope files in a mktemp directory](https://github.com/archlinux/contrib/pull/114).
- [Add check-builds: A script for checking the running package builds on the build server](https://github.com/archlinux/contrib/pull/110).

### Testing Team

I onboarded around 50 new [testers](https://wiki.archlinux.org/title/Arch_Testing_Team) this year.

### Staff

Together with [rgacogne](https://github.com/rgacogne), we sponsored [Hyacinthe](https://hcartiaux.github.io/)'s [application to become a Package Maintainer](https://lists.archlinux.org/archives/list/aur-general@lists.archlinux.org/thread/WALS3ROAHSUD7K4LTJDWCGLNWBEKR2QD/), which was accepted.

### Arch Summit Organization

I was part of the organization committee of the 2026 edition of the Arch Summit (a yearly event during which Arch staff meet, socialize and work on multiple subjects), which was held in Hamburg (Germany) with 35 attendees.

## Reproducible Builds

I was able to work on and participate to a bunch of stuff regarding "Reproducible Builds" this year!

On the Arch Linux side, the noticeable achievement are:

- [Mark](https://hegreberg.io/) and I worked on building a bit-for-bit reproducible Arch Linux Docker image. Check my [article on the subject](https://antiz.fr/blog/archlinux-now-has-a-reproducible-docker-image/) for more details.
- I pushed a few fixes to reproducibility checks and documentation of the Arch Linux WSL image. More importantly, we made [the "Reproducibility check" CI stage required to release new images](https://gitlab.archlinux.org/archlinux/archlinux-wsl/-/merge_requests/82) (before that, a failure of this stage would not prevent the image from being released).
- I wrote the [arch-img-repro](https://gitlab.archlinux.org/archlinux/arch-img-repro) project, a simple and straightforward rebuilder for Arch Linux images. Currently, the supported images are the Arch Linux Docker image ([repro tag](https://hub.docker.com/layers/archlinux/archlinux/repro) - `docker.io/archlinux/archlinux:repro`) and WSL image (hopefully, I'll be able to add more images in the future as further progress is made regarding reproducible builds for our different images). This project allows to periodically (re)build the supported Arch Linux images, verify their reproducibility status and share results publicly.
   - We currently have an official instance on the Arch Linux infrastructure at <https://reproducible.archlinux.org/images/>. I'm also running an instance on my own infrastructure at <https://arch-img-repro.antiz.fr/>.
   - Being able to perform such verification builds for images directly via [rebuilderd](https://github.com/kpcyrd/rebuilderd) (and consequently deprecate this custom rebuilder) is a desired outcome! I opened [an upstream issue](https://github.com/kpcyrd/rebuilderd/issues/299) to track interest of adding support to rebuild images in `rebuilderd` in parallel.

In a broader scope:

- I joined the [Reproducible Builds summit 2026 in Gothenburg, Sweden](https://reproducible-builds.org/events/gothenburg2026/)
- I got credited as one of the contributors / authors of the [SOURCE_DATE_EPOCH specification](https://reproducible-builds.org/specs/source-date-epoch/).
- I got some of my Reproducible Builds related work and patches covered in some of the <https://reproducible-builds.org> monthly reports:
   - [March 2026](https://reproducible-builds.org/reports/2026-03/)
   - [April 2026](https://reproducible-builds.org/reports/2026-04/)
   - [August 2026](https://reproducible-builds.org/reports/2026-08/)
   - [October 2026](https://reproducible-builds.org/reports/2026-10/)
   - [December 2026](https://reproducible-builds.org/reports/2026-12/)

## Alpine Linux

### Packaging

I made 129 commits to Alpine Linux [aports](https://gitlab.alpinelinux.org/alpine/aports), most of them being aports (packages) updates.

I also added a total of 12 new aports (packages) to Alpine Linux repositories:

- [oniri](https://pkgs.alpinelinux.org/packages?name=oniri)
- [gitea-runner](https://pkgs.alpinelinux.org/packages?name=gitea-runner)
- [diffoci](https://pkgs.alpinelinux.org/packages?name=diffoci)
- [manora](https://pkgs.alpinelinux.org/packages?name=manora)
- [py3-pylxd](https://pkgs.alpinelinux.org/packages?name=py3-pylxd)
- [chipass](https://pkgs.alpinelinux.org/packages?name=chipass)
- [gitea-cli](https://pkgs.alpinelinux.org/packages?name=gitea-cli)
- [git-pages](https://pkgs.alpinelinux.org/packages?name=git-pages)
- [git-pages-cli](https://pkgs.alpinelinux.org/packages?name=git-pages-cli)
- [luciole](https://pkgs.alpinelinux.org/packages?name=luciole)
- [repro-env](https://pkgs.alpinelinux.org/packages?name=repro-env)
- [lungo](https://pkgs.alpinelinux.org/packages?name=lungo)

### Tooling

I submitted 3 minor fixes and improvements to `abuild` (Alpine Linux build tool):

- [abuild.conf: use consistent styling](https://gitlab.alpinelinux.org/alpine/abuild/-/merge_requests/584).
- [abuild.conf: add `ABUILD_PACKAGE_CACHE`](https://gitlab.alpinelinux.org/alpine/abuild/-/merge_requests/585).
- [abuild.conf: add `tmpdir` to `CLEANUP` to match default](https://gitlab.alpinelinux.org/alpine/abuild/-/merge_requests/586).

## Arch-Update

Arch-Update got 54 new [releases](https://github.com/Antiz96/arch-update/releases) (including a major one), 30+ new [contributors](https://github.com/Antiz96/arch-update/graphs/contributors), as well as a lot of various improvements and new features, including (but not limited to):

- [ALHP](https://somegit.dev/ALHP/ALHP.GO#readme) checks integration.
- Improvements and fixes regarding the Flatpak support / integration.
- Configurable timeout of update checks.
- Various minor security fixes / hardening.
- A column based layout and version difference highlighting during updates listing.
- A new colorblind-friendly variants of the systray icons.
- Support for disabling desktop notifications, AUR support and Flatpak support from the configuration file
- A rewrite of the systray applet from Python :snake: to Rust :crab:.
- Adding the number of pending updates to the systray applet tooltip.
- Configurable pagination support for update lists from the systray applet menu.
- Configurable listing of cached packages to be deleted.
- Configurable SNI status for the systray applet (allowing to honor features such as KDE's "Show When Relevant").
- Configurable highlighting of specific packages from the updates list.
- New translations, including:
   - Belarusian
   - Basque
   - Georgian
   - Japanase
   - Portuguese
   - Norwegian
   - Dutch
   - Italian
   - Bulgarian
   - Catalan
   - Turkish
   - Vietnamese
- New AUR package variants:
   - [arch-update-bin](https://aur.archlinux.org/packages/arch-update-bin) - Arch-Update package including a pre-compiled binary for the systray applet.
   - [arch-update-cli](https://aur.archlinux.org/packages/arch-update-cli) - Arch-Update package not including elements related to graphical usage (such as the systray applet, icons, desktop files, etc...).

A sincere thanks to everyone that gave Arch-Update a star, opened issues, feature requests, pull requests or contributed to this project in any other way! :heart:

## Other

I attended some FOSS related events:

- [FOSDEM](https://archive.fosdem.org/2026/), during which I:
   - Gave a [talk about Arch Linux package sources handling regarding supply chain security](https://archive.fosdem.org/2026/schedule/event/FFWA7E-transparent-sources-for-arch-linux-packages/).
   - Organized an [Arch Linux meetup BOF](https://archive.fosdem.org/2026/schedule/event/LMBYTE-arch-linux-meetup-bof/).
   - Participated to a [Reproducible Build meetup BOF](https://archive.fosdem.org/2026/schedule/event/8ETZS3-reproducible_builds_meetup/).
- Arch Summit.
- [Reproducible Build Summit](https://reproducible-builds.org/events/gothenburg2026/).

I wrote 2 blog posts:

- [FOSS Recap 2025](https://antiz.fr/blog/foss-recap-2025/)
- [Arch Linux Now Has a Bit-for-Bit Reproducible Docker Image](https://antiz.fr/blog/archlinux-now-has-a-reproducible-docker-image/)

I started learning some Rust and wrote (or rewrote) a few projects with it:

- [Oniri](https://github.com/Antiz96/oniri) - A tool that automatically maximizes the only window of a niri workspace (with optional tiling layout mode).
- [Manora](https://github.com/Antiz96/manora) - A simple CLI & TUI tool to display, download and save man pages as PDF files.
- [Lungo](https://github.com/Antiz96/lungo) - A simple systray applet to prevent the system from going idle or suspending on demand (including on laptop lid closure).
- [APS](https://github.com/Antiz96/aps) - A fast and powerful patterns searcher for AUR packages sources.

--

That's it!

2026 was yet again a pretty packed year FOSS wise and I'm very happy and proud about everything I had the chance to work on and achieve this year! :smiley:
Now looking forward for more FOSS related stuff in 2027! :sunglasses:

As always, I'd like to conclude by thanking every awesome people I had the chance to meet, spend some time and work with this year. The above accomplishments probably wouldn't have been a thing without them! :pray:

Happy new year everyone! :hugs:
