{
"title": "Pharo News of the Week 48/2026",
"layout": "blogpost",
"publishDate": "2026-11-27"
}

*20 November – 27 November 2026*

## Highlights

- Morphic modularisation in Pharo 15: Morphic is split into core, widgets, windows and desktop packages (Morphic-Base renamed to Morphic-Widgets), with one Morphic UI manager, halos as a root event handler, and Morphic and MorphicCore tested in isolation.
- VM releases: pharo-vm v12.0.7-beta and v10.3.13 were tagged; they include the fix for incomplete encoding of constants on ARM64 (#1158) and DSAPrims primitives that kept running after a failure.
- Soil v6 is out, with Windows support and a new "Residents" mechanism; three Soil blog posts went out alongside it.
- Pharo Communication Kit: posters, flyers, cheat sheets and logos are now available on pharo.org.
- Merged PRs: pharo 36 (Pharo 15: 34, Pharo 14: 1, Pharo 13: 1), pharo-vm 13, NewTools 9, iceberg 4, Spec 3, pharo-launcher 1.

## News

- Announcement: [Soil v6: Resident eval](https://pharo.org/news/2026-11-21-Soil-v6.html) (21 Nov), new major version of the Soil object database
- Blog post: [Soil: indexes on disk, B-tree and skip list](https://norbert.hartl.name/blog/2026-11-17_soil-indexes-on-disk-btree-and-skiplist.html) (20 Nov)
- Blog post: [Soil: indexes under MVCC](https://norbert.hartl.name/blog/2026-11-18_soil-indexes-under-mvcc.html) (23 Nov)
- Blog post: [Soil: Resident Eval - making persistence undead](https://norbert.hartl.name/blog/2026-11-19_soil-residents.html) (25 Nov)
- Announcement: [Pharo Communication Kit: posters, flyers, cheat sheets and logos](https://pharo.org/news/2026-11-23-PharoCommKit.html) (24 Nov)
- Announcement: [simdutf.st](https://github.com/massimo-nocentini/simdutf.st) (26 Nov), transcoding between UTF-8, UTF-16LE/BE, Latin-1 and UTF-32, validation and base64

Follow on [Mastodon](https://mastodon.social/@pharoproject)

## Pharo 15

34 merged PRs on the Pharo15 branch.

### Morphic modularisation

- [#20288](https://github.com/pharo-project/pharo/pull/20288) Morphic ISO: move the desktop out of Morphic-Core into Morphic-Desktop
- [#20290](https://github.com/pharo-project/pharo/pull/20290) Worlds: creation, embedding, task list, Growl
- [#20291](https://github.com/pharo-project/pharo/pull/20291) Separate core and widgets, rename Morphic-Base to Morphic-Widgets
- [#20273](https://github.com/pharo-project/pharo/pull/20273) Halos as a root event handler
- [#20297](https://github.com/pharo-project/pharo/pull/20297) Embed any world in Athens
- [#20298](https://github.com/pharo-project/pharo/pull/20298) Use the theme only in the widgets
- [#20299](https://github.com/pharo-project/pharo/pull/20299) Move window-only code out of the Morphic core
- [#20300](https://github.com/pharo-project/pharo/pull/20300) One Morphic UI manager
- [#20301](https://github.com/pharo-project/pharo/pull/20301) Test MorphicCore in isolation
- [#20308](https://github.com/pharo-project/pharo/pull/20308) Test Morphic in isolation
- [#20275](https://github.com/pharo-project/pharo/pull/20275) Keep a text area in a scroll pane transparent when the theme changes

### Refactoring

- [#20242](https://github.com/pharo-project/pharo/pull/20242) fix(refactoring): nest reference changes inside the rename class change
- [#20271](https://github.com/pharo-project/pharo/pull/20271) refactor(refactoring): rename `perform:onlyWithChange:` to `addChange:containing:`
- [#20310](https://github.com/pharo-project/pharo/pull/20310) Speed up RBBrowserEnvironmentTest
- [#20314](https://github.com/pharo-project/pharo/pull/20314) perf(refactoring): parse only sibling methods that mention pulled-up selectors
- [#20316](https://github.com/pharo-project/pharo/pull/20316) Refactoring: resolve the copied class in the given model
- [#20317](https://github.com/pharo-project/pharo/pull/20317) Refactoring: duplicate a trait as a trait

### Class definitions and parser

- [#20287](https://github.com/pharo-project/pharo/pull/20287) Fixing scripting class definition (not the metaclass for now)
- [#20289](https://github.com/pharo-project/pharo/pull/20289) removing an experience
- [#20303](https://github.com/pharo-project/pharo/pull/20303) Run ClassParser's tests in isolation
- [#20281](https://github.com/pharo-project/pharo/pull/20281) Revisit class template without repeating it.

### Code critics (Renraku)

- [#20274](https://github.com/pharo-project/pharo/pull/20274) Add rule against theme access in Spec presenters
- [#20191](https://github.com/pharo-project/pharo/pull/20191) Add sample instance rule
- [#20296](https://github.com/pharo-project/pharo/pull/20296) Renraku split

### Metacello

- [#20283](https://github.com/pharo-project/pharo/pull/20283) Fix #20282: Update MetacelloBaselineConstructor class comment example
- [#20293](https://github.com/pharo-project/pharo/pull/20293) Keep the Metacello registry in release images
- [#20318](https://github.com/pharo-project/pharo/pull/20318) Basic cleaning of trivial tests to get warming.

### Bootstrap and Hermes

- [#20250](https://github.com/pharo-project/pharo/pull/20250) Synchronize Hermes with its repository (pharo-project/hermes)
- [#20235](https://github.com/pharo-project/pharo/pull/20235) Clean PharoBootstrap

### Deprecations and cleanups

- [#20265](https://github.com/pharo-project/pharo/pull/20265) Deprecate System-Object Events
- [#20285](https://github.com/pharo-project/pharo/pull/20285) Converting some `notNil` into `isNotNil`
- [#20259](https://github.com/pharo-project/pharo/pull/20259) Deprecations follow PHEP-0004

### Flaky tests

- [#20276](https://github.com/pharo-project/pharo/pull/20276) [Flacky test] Remove the link at the end of `ReflectiveMethodTest>>#testDestroyTwin`
- [#20277](https://github.com/pharo-project/pharo/pull/20277) [Flacky test] Recompile class in `OCTargetCompilerTest>>#testModifiedReturnFromClass`

### Older branches

- Pharo 14: [#20294](https://github.com/pharo-project/pharo/pull/20294) [P14] Raise the Zinc maximum line length to 32 KB
- Pharo 13: [#20295](https://github.com/pharo-project/pharo/pull/20295) [P13] Raise the Zinc maximum line length to 32 KB

## VM and other repositories

### VM (pharo-project/pharo-vm): 13 merged PRs, tags v12.0.7-beta, v10.3.13

- pharo-12: [#1128](https://github.com/pharo-project/pharo-vm/pull/1128) [P12] DSAPrims primitives keep running after primitiveFailFor
- pharo-12: [#1158](https://github.com/pharo-project/pharo-vm/pull/1158) Fix #1148 - Incomplete encoding of constants in ARM64
- pharo-12: [#1160](https://github.com/pharo-project/pharo-vm/pull/1160) Changing the test image to P14
- pharo-12: [#1141](https://github.com/pharo-project/pharo-vm/pull/1141) Avoid segfault when started with non-path argv[0]
- pharo-12: [#1147](https://github.com/pharo-project/pharo-vm/pull/1147) Pin permanent space objects in place
- pharo-12: [#1136](https://github.com/pharo-project/pharo-vm/pull/1136) Add missing newline after `--maxSlotsForNewSpaceAlloc` in `--help`
- pharo-12: [#1135](https://github.com/pharo-project/pharo-vm/pull/1135) Remove unused file-scope localHostName in SocketPluginImpl.c
- pharo-12: [#1165](https://github.com/pharo-project/pharo-vm/pull/1165) Preparing for v12.0.7-beta
- pharo-12: [#1166](https://github.com/pharo-project/pharo-vm/pull/1166) Updating the cmake process to use P14 and pharo-12 VMs
- pharo-10: [#1129](https://github.com/pharo-project/pharo-vm/pull/1129) [P10] DSAPrims primitives keep running after primitiveFailFor
- pharo-10: [#1159](https://github.com/pharo-project/pharo-vm/pull/1159) [P10] - Fix #1148 Incomplete encoding of constants in ARM64
- pharo-10: [#1161](https://github.com/pharo-project/pharo-vm/pull/1161) [P10] - Updating test image to P14
- pharo-10: [#1164](https://github.com/pharo-project/pharo-vm/pull/1164) Preparing v10.3.13

### NewTools (pharo-spec/NewTools): 9 merged PRs

- [#1582](https://github.com/pharo-spec/NewTools/pull/1582) Create the model in StFinderPresenter when none is given
- [#1581](https://github.com/pharo-spec/NewTools/pull/1581) Add metacello inspector panes
- [#1572](https://github.com/pharo-spec/NewTools/pull/1572) test(refactoring): check the rename class change structure, not a count
- [#1590](https://github.com/pharo-spec/NewTools/pull/1590) Stop calling deprecated compile methods
- [#1591](https://github.com/pharo-spec/NewTools/pull/1591) Find TextMorph's package by class in StPackageRelationGraphTest
- [#1587](https://github.com/pharo-spec/NewTools/pull/1587) Fix color picker Select/Cancel buttons missing from layout
- [#1592](https://github.com/pharo-spec/NewTools/pull/1592) Provide UITheme's file dialogs from NewTools-FileBrowser (reverted the same evening by #1593)
- [#1593](https://github.com/pharo-spec/NewTools/pull/1593) Revert "Provide UITheme's file dialogs from NewTools-FileBrowser"
- [#1594](https://github.com/pharo-spec/NewTools/pull/1594) Let Morphic's theme open the registered font chooser (also moves the settings browser's range-setting presenter and open-settings shortcut into NewTools-SettingsBrowser)

### Iceberg (pharo-vcs/iceberg): 4 merged PRs, mostly CI and tests

- [#2088](https://github.com/pharo-vcs/iceberg/pull/2088) Step toward testing improvements
- [#2090](https://github.com/pharo-vcs/iceberg/pull/2090) Do not reset the keymaps after loading Iceberg
- [#2092](https://github.com/pharo-vcs/iceberg/pull/2092) Isolate IceGitWithoutUserNameTest from the global git config
- [#2091](https://github.com/pharo-vcs/iceberg/pull/2091) Fix multiple problems in the CI

### Spec (pharo-spec/Spec): 3 merged PRs

- [#1998](https://github.com/pharo-spec/Spec/pull/1998) Fixes #1985: SpEasyColumnViewPresenter answers its columns
- [#2001](https://github.com/pharo-spec/Spec/pull/2001) Add layout diagnostics to the SpSearchInputFieldPresenter resize tests in SpHorizontalBoxLayoutTest
- [#2002](https://github.com/pharo-spec/Spec/pull/2002) Fix some deprecation

### Pharo Launcher (pharo-project/pharo-launcher)

- [#797](https://github.com/pharo-project/pharo-launcher/pull/797) Adding back P13 as old-stable
- The macOS DMG is now built with dmgbuild instead of scripting Finder, the signed Morphic app's DMG root is published, the Windows launcher is packaged with the standard VM, and the image filter placeholder stays visible after a theme change.

### Website (pharo-project/pharo-website)

- News pages for Soil v6 and the Pharo Communication Kit.

hermes, PharoBootstrap, pharo-zeroconf, pharo-setup-gha, PharoTalks, Topic-Rules, pharo-icon-packs: no commits this week.

## Mailing lists

### pharo-dev

- [Fwd: what to do with AI found/fixed bugs](https://lists.pharo.org/hyperkitty/list/pharo-dev@lists.pharo.org/thread/6LQZ6NWP53UNZ5OHVWV3LZTVNVSTGAFW/) (20 Nov): how to submit bugs and fixes for the JIT, a Linux port and 200 packages found with AI tools; replies are open to AI-assisted PRs if a human reviews them and the messages stay short and accurate.
- [Re: Fwd: what to do with AI found/fixed bugs](https://lists.pharo.org/hyperkitty/list/pharo-dev@lists.pharo.org/thread/PA76XQBBHBBLGITMCDCWMTF5VUKKWQY3/) (20 Nov): keeping AI-written commit and PR messages terse, using simplified technical English as a model.
- [[ANN] Soil v6: Resident eval](https://lists.pharo.org/hyperkitty/list/pharo-dev@lists.pharo.org/thread/ZWGS7TEFJLIFPGI3CWY5KUKLKW75FU2D/) (20 Nov, also on pharo-users): Soil 6 needs no migration from v5 and adds Windows support, backup, read-only and recovery work, and Residents.

### pharo-users

- [#childrenMatching: vs #allChildrenMatching:](https://lists.pharo.org/hyperkitty/list/pharo-users@lists.pharo.org/thread/NB3EEHSH6YEVAJQAEYJFAELMA4MKJ4V5/) (20 Nov): in FileSystem, `childrenMatching:` treats ';'-separated patterns as alternatives but `allChildrenMatching:` does not; the thread asks if this is intended and proposes multipattern support. No reply yet.
