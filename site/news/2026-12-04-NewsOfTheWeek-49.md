{
"title": "Pharo News of the Week 49/2026",
"layout": "blogpost",
"publishDate": "2026-12-04"
}

*Friday 27 November to Friday 4 December 2026*

## Highlights

- VM v12.0.8-beta was tagged on 1 December, with a series of permspace and garbage-collector fixes and Win32 fixes in vmGetEnv.
- Pharo Launcher (dev) gained a bisection window to find the first bad Pharo build from the UI, can create images from the CI builds of open Pharo pull requests, and got a full documentation refresh.
- Pharo 15 fixed several class-definition bugs (class-side slots, keeping slot and class-variable kinds on rename, rebinding undeclared references), cleaned up Metacello, added ISO test stages for many packages, and made the world renderer start fresh on every image start (also in Pharo 14).
- Merged PRs: pharo 62 (Pharo 15: 51, Pharo 14: 8, Pharo 13: 3), pharo-vm 12, Spec 11, NewTools 12, iceberg 30 (Pharo 15: 28, Pharo 14: 2).

## News

- Blog series: [Agentic Pharo - Three projects that let an AI agent work in live Pharo images](https://evref-bl.github.io/series/agentic-pharo/) (27 Nov)
- Announcement: [PharoSmoothScrolling](https://github.com/DanielCech/PharoSmoothScrolling) (28 Nov), smooth, native-feeling scrolling for the Apple Magic Mouse and trackpads
- Blog post: [Pharo graphical stack](https://pharo-open-documentation.github.io/pharo-wiki/General/GraphicalStack/) (1 Dec)
- Announcement: [pharo-dev-spaces](https://github.com/mumez/pharo-dev-spaces) (2 Dec), a lightweight, isolated Pharo image manager for AI coding agents
- Announcement: [simdcsv.st](https://github.com/massimo-nocentini/simdcsv.st) (3 Dec), reading and writing CSV for Pharo 12 to 15 with simdcsv

Follow on [Mastodon](https://mastodon.social/@pharoproject)

## Pharo 15

51 pull requests merged into Pharo15, the default branch of pharo-project/pharo.

### UI, Morphic and Commander

- [#20326](https://github.com/pharo-project/pharo/pull/20326) Restart the SDL event loop when the image starts
- [#20408](https://github.com/pharo-project/pharo/pull/20408) Never reuse a world renderer from a previous session
- [#20407](https://github.com/pharo-project/pharo/pull/20407) Fix the world menu, theme text color and table filters
- [#20325](https://github.com/pharo-project/pharo/pull/20325) Fix progress bar not updating when only the progress changes (Pharo15)
- [#20384](https://github.com/pharo-project/pharo/pull/20384) Fix the descriptions of window edge and minimize shortcuts
- [#20331](https://github.com/pharo-project/pharo/pull/20331) Fix the message of the override confirmation
- [#20395](https://github.com/pharo-project/pharo/pull/20395) Add `CmUICommand>>#dynamicIcon`

### Classes, slots and Reflectivity

- [#20340](https://github.com/pharo-project/pharo/pull/20340) Initialize the class-side slots of a new class
- [#20358](https://github.com/pharo-project/pharo/pull/20358) Keep the class-side slots when adding a class instance variable
- [#20353](https://github.com/pharo-project/pharo/pull/20353) Keep a slot's kind when renaming it
- [#20361](https://github.com/pharo-project/pharo/pull/20361) Keep a class variable's kind when renaming it
- [#20362](https://github.com/pharo-project/pharo/pull/20362) Keep the values of the other slots when removing a slot
- [#20357](https://github.com/pharo-project/pharo/pull/20357) Rebind undeclared references when a class takes their name
- [#20355](https://github.com/pharo-project/pharo/pull/20355) Look up the references to a removed class once
- [#20333](https://github.com/pharo-project/pharo/pull/20333) Extract Interpreter into System-Interpreter, loaded after the bootstrap
- [#20368](https://github.com/pharo-project/pharo/pull/20368) Uninstall an object-specific link from all its nodes

### Refactoring and code critics

- [#20307](https://github.com/pharo-project/pharo/pull/20307) Fix repeated transformation in `ReInteractionDriver>>changes`
- [#20343](https://github.com/pharo-project/pharo/pull/20343) Report what holds when a negated refactoring condition fails
- [#20349](https://github.com/pharo-project/pharo/pull/20349) Leave out the rules a package manifest rejects
- [#20413](https://github.com/pharo-project/pharo/pull/20413) Improve the class comment of ReCritiqueEvent

### Metacello and Monticello

- [#20341](https://github.com/pharo-project/pharo/pull/20341) Make `Metacello>>locked` answer the locked projects
- [#20346](https://github.com/pharo-project/pharo/pull/20346) Deprecate Metacello's downgrade options
- [#20350](https://github.com/pharo-project/pharo/pull/20350) Fix the examples of the Metacello class comment
- [#20354](https://github.com/pharo-project/pharo/pull/20354) Remove gitorious and `ClapMetacello>>metacelloScript`
- [#20398](https://github.com/pharo-project/pharo/pull/20398) Remove `BaselineOfBasicTools>>specRefactoring:`
- [#20397](https://github.com/pharo-project/pharo/pull/20397) Update the load infos of Rita
- [#20332](https://github.com/pharo-project/pharo/pull/20332) `MCClassDefinition>>hash` agrees with `=`
- [#20365](https://github.com/pharo-project/pharo/pull/20365) Accept every fraction of a second in MCStWriterTest stamps
- [#20416](https://github.com/pharo-project/pharo/pull/20416) Improve the class comment of MCAncestry

### Network (Zinc)

- [#20344](https://github.com/pharo-project/pharo/pull/20344) Answer 400 to a Content-Length or chunk size that is not a number
- [#20359](https://github.com/pharo-project/pharo/pull/20359) Answer 400 to a request line with a port outside 1 to 65535
- [#20374](https://github.com/pharo-project/pharo/pull/20374) Remove `ZnClientTest>>testQueryGoogle`

### System

- [#20345](https://github.com/pharo-project/pharo/pull/20345) Run the deferred startup actions when a snapshot fails
- [#20339](https://github.com/pharo-project/pharo/pull/20339) Seed Random from the microsecond clock
- [#20394](https://github.com/pharo-project/pharo/pull/20394) Log errors with an encoder that writes what UTF-8 cannot encode

### Tests and CI

- [#20376](https://github.com/pharo-project/pharo/pull/20376) Add Metacello ISO tests
- [#20385](https://github.com/pharo-project/pharo/pull/20385) ISO test stage for Hermes
- [#20386](https://github.com/pharo-project/pharo/pull/20386) ISO test stage for Network
- [#20388](https://github.com/pharo-project/pharo/pull/20388) ISO test stage for Compression
- [#20389](https://github.com/pharo-project/pharo/pull/20389) Add an ISO test stage for Random
- [#20390](https://github.com/pharo-project/pharo/pull/20390) ISO test stages for ZincHTTP and ZincHTTPGraphics
- [#20393](https://github.com/pharo-project/pharo/pull/20393) Do not run Iceberg tests in the CI test stage
- [#20377](https://github.com/pharo-project/pharo/pull/20377) Test referencedClasses on classes the test controls

### Cleanups

- [#20399](https://github.com/pharo-project/pharo/pull/20399) Remov BackCompatible (that was a bad idea of mine)
- [#20381](https://github.com/pharo-project/pharo/pull/20381) Remove methods equivalent to their superclass and make test more robust
- [#20396](https://github.com/pharo-project/pharo/pull/20396) Remove method duplicated in the superclass
- [#20383](https://github.com/pharo-project/pharo/pull/20383) chore: notEmpty -> isNotEmpty
- [#20380](https://github.com/pharo-project/pharo/pull/20380) Removing translated

### Contributing

- [#20327](https://github.com/pharo-project/pharo/pull/20327) Update contribution guide for Pharo 15
- [#20372](https://github.com/pharo-project/pharo/pull/20372) Add a pull request template
- [#20373](https://github.com/pharo-project/pharo/pull/20373) Add AGENTS.md for coding agents

### Pharo 14 (8 PRs)

- [#20322](https://github.com/pharo-project/pharo/pull/20322) perf(refactoring): parse only sibling methods that mention pulled-up selectors
- [#20342](https://github.com/pharo-project/pharo/pull/20342) Make `Metacello>>locked` answer the locked projects
- [#20348](https://github.com/pharo-project/pharo/pull/20348) Answer 400 to a Content-Length or chunk size that is not a number
- [#20351](https://github.com/pharo-project/pharo/pull/20351) `MCClassDefinition>>hash` agrees with `=`
- [#20360](https://github.com/pharo-project/pharo/pull/20360) Answer 400 to a request line with a port outside 1 to 65535
- [#20369](https://github.com/pharo-project/pharo/pull/20369) Uninstall an object-specific link from all its nodes
- [#20370](https://github.com/pharo-project/pharo/pull/20370) Fix flaky extension tests
- [#20410](https://github.com/pharo-project/pharo/pull/20410) Never reuse a world renderer from a previous session

### Pharo 13 (3 PRs)

- [#20347](https://github.com/pharo-project/pharo/pull/20347) Destroy the Zinc server socket when binding it fails
- [#20352](https://github.com/pharo-project/pharo/pull/20352) `MCClassDefinition>>hash` agrees with `=`
- [#20367](https://github.com/pharo-project/pharo/pull/20367) Accept every fraction of a second in MCStWriterTest stamps

## VM and other repositories

### VM (pharo-project/pharo-vm): 12 PRs on pharo-12; tag [v12.0.8-beta](https://github.com/pharo-project/pharo-vm/releases/tag/v12.0.8-beta) on 1 December

- [#1146](https://github.com/pharo-project/pharo-vm/pull/1146) Follow forwarders in perm objects when rebuilding perm remembered sets
- [#1149](https://github.com/pharo-project/pharo-vm/pull/1149) Follow permspace forwarders in the large-object branch of `markLoopFrom:`
- [#1150](https://github.com/pharo-project/pharo-vm/pull/1150) Apply the write barrier to permspace destinations in primitiveStringReplace
- [#1155](https://github.com/pharo-project/pharo-vm/pull/1155) Fix three small permspace defects: profileSemaphore follow, permspace clone remembered set, sanity check flags
- [#1156](https://github.com/pharo-project/pharo-vm/pull/1156) Do not follow the selector of a freed method in followForwardedMethods
- [#1157](https://github.com/pharo-project/pharo-vm/pull/1157) Do not fill the perm remembered sets while moving all old objects
- [#1167](https://github.com/pharo-project/pharo-vm/pull/1167) Create the mourn queue on demand when queueing a mourner
- [#1168](https://github.com/pharo-project/pharo-vm/pull/1168) Mark obj stack pages allocated between marking and sweeping
- [#1227](https://github.com/pharo-project/pharo-vm/pull/1227) Reordering methods to follow Tonel order
- [#1229](https://github.com/pharo-project/pharo-vm/pull/1229) Fix NULL checks, int-to-pointer returns, and Win32 empty env var handling in vmGetEnv
- [#1228](https://github.com/pharo-project/pharo-vm/pull/1228) Preparing for version v12.0.8-beta
- [#1234](https://github.com/pharo-project/pharo-vm/pull/1234) Keep the simulated fake addresses canonical on x86-64
- The gilun branch ported the GIL worker to the pharo-12 source layout (Slang generation, native GIL tests, Windows build).

### Spec (pharo-spec/Spec): 11 PRs on Pharo15

- [#2004](https://github.com/pharo-spec/Spec/pull/2004) Add SpAction `dynamicIconName:`
- [#2007](https://github.com/pharo-spec/Spec/pull/2007) Show dialog messages with a wrapping label
- [#2011](https://github.com/pharo-spec/Spec/pull/2011) Fix typo 'begining' in spec2.md
- [#2013](https://github.com/pharo-spec/Spec/pull/2013) No translated
- [#2014](https://github.com/pharo-spec/Spec/pull/2014) Remove dead code
- [#2015](https://github.com/pharo-spec/Spec/pull/2015) chore: notEmpty -> isNotEmpty
- [#2017](https://github.com/pharo-spec/Spec/pull/2017) Replace deprecated calls in Spec examples and tests
- [#2018](https://github.com/pharo-spec/Spec/pull/2018) Give a command group an id made from its name
- [#2019](https://github.com/pharo-spec/Spec/pull/2019) Show the icon of any UI command in action menus
- [#2012](https://github.com/pharo-spec/Spec/pull/2012) Lay out the window through the test backend
- [#2023](https://github.com/pharo-spec/Spec/pull/2023) Remove Spec2-Pillar package

### NewTools (pharo-spec/NewTools): 12 PRs on Pharo15

- [#1596](https://github.com/pharo-spec/NewTools/pull/1596) Use updateWindowTitle
- [#1598](https://github.com/pharo-spec/NewTools/pull/1598) Let the dependency analyser not depend on classes outside itself
- [#1599](https://github.com/pharo-spec/NewTools/pull/1599) Remove methods equivalent to their superclass
- [#1600](https://github.com/pharo-spec/NewTools/pull/1600) Run the method browser and debugger extension tests on the UI thread
- [#1601](https://github.com/pharo-spec/NewTools/pull/1601) Remove getLabel and setLabel: in DebugPointSelectDialogPresenter
- [#1597](https://github.com/pharo-spec/NewTools/pull/1597) StBrowserSearchPresenter: a dialog can remember its last search
- [#1564](https://github.com/pharo-spec/NewTools/pull/1564) Fixing Presenter new -> instantiate: Presenter / CriticBrowser refresh
- [#1583](https://github.com/pharo-spec/NewTools/pull/1583) Fixes #1578 and #1577: the path bar and the file table show a new folder once
- [#1585](https://github.com/pharo-spec/NewTools/pull/1585) Inspector: print each Raw value once instead of on every redraw
- [#1603](https://github.com/pharo-spec/NewTools/pull/1603) Revert #1564 (critic browser refresh)
- [#1602](https://github.com/pharo-spec/NewTools/pull/1602) chore: notEmpty -> isNotEmpty
- [#1605](https://github.com/pharo-spec/NewTools/pull/1605) Make StFileBrowserSharedStateTestCase inherit from SpBaseTest

### Iceberg (pharo-vcs/iceberg): 28 PRs on Pharo15, 2 on Pharo14

- [#2084](https://github.com/pharo-vcs/iceberg/pull/2084) Do not remove the children of a removed package a second time
- [#2093](https://github.com/pharo-vcs/iceberg/pull/2093) Load the short tests by default and use the same CI on Windows
- [#2094](https://github.com/pharo-vcs/iceberg/pull/2094) Use updateWindowTitle
- [#2095](https://github.com/pharo-vcs/iceberg/pull/2095) Use isNotEmpty on selections
- [#2097](https://github.com/pharo-vcs/iceberg/pull/2097) Use Spec wrapping labels for dialogs
- [#2100](https://github.com/pharo-vcs/iceberg/pull/2100) `IceGitHubAPI>>canPushTo:project:` tells whether the user may push to a GitHub repository
- [#2099](https://github.com/pharo-vcs/iceberg/pull/2099) Run the tests skipped for open files on Windows again
- [#2102](https://github.com/pharo-vcs/iceberg/pull/2102) Keep a clone's uncommitted changes when Metacello loads from it
- [#2103](https://github.com/pharo-vcs/iceberg/pull/2103) Accept linked worktrees and submodules as Git roots
- [#2104](https://github.com/pharo-vcs/iceberg/pull/2104) Fetch when a load names a ref the clone lacks
- [#2105](https://github.com/pharo-vcs/iceberg/pull/2105) Recalculate one dirty package from its own diff
- [#2106](https://github.com/pharo-vcs/iceberg/pull/2106) Recognize a clone whatever way its remote URL is written
- [#2107](https://github.com/pharo-vcs/iceberg/pull/2107) Remove the dead `MetacelloScriptApiExecutor>>execute:` extension
- [#2109](https://github.com/pharo-vcs/iceberg/pull/2109) Default the shared repositories location to home/iceberg
- [#2110](https://github.com/pharo-vcs/iceberg/pull/2110) Fetch when Metacello gets a fresh baseline
- [#2111](https://github.com/pharo-vcs/iceberg/pull/2111) Read IceTreeConstructionTest's package snapshot without a working copy
- [#2113](https://github.com/pharo-vcs/iceberg/pull/2113) Remove Iceberg-Plugin-Pharo package
- [#2114](https://github.com/pharo-vcs/iceberg/pull/2114) Add a pull request template
- [#2115](https://github.com/pharo-vcs/iceberg/pull/2115) Add AGENTS.md for coding agents
- [#2117](https://github.com/pharo-vcs/iceberg/pull/2117) Make IceTipSpCommand inherit from SpCommand
- [#2118](https://github.com/pharo-vcs/iceberg/pull/2118) Select or unselect all changes in the commit browser
- [#2119](https://github.com/pharo-vcs/iceberg/pull/2119) Do not open the window in IceTipHistoryBrowserTest
- [#2120](https://github.com/pharo-vcs/iceberg/pull/2120) Set the test git identity through libgit in IceGitTestFactory
- [#2098](https://github.com/pharo-vcs/iceberg/pull/2098) Give the Edit Project tree the space under the warning
- [#2122](https://github.com/pharo-vcs/iceberg/pull/2122) Remove methods equivalent to their superclass
- [#2123](https://github.com/pharo-vcs/iceberg/pull/2123) Fetch once when a commit is unknown
- [#2125](https://github.com/pharo-vcs/iceberg/pull/2125) Fix credentials dialogs opening without credentials
- [#2126](https://github.com/pharo-vcs/iceberg/pull/2126) chore: No translated
- Pharo14: [#2108](https://github.com/pharo-vcs/iceberg/pull/2108) Keep a clone's uncommitted changes when Metacello loads from it
- Pharo14: [#2112](https://github.com/pharo-vcs/iceberg/pull/2112) Test on Pharo 14, with the CI fixes of Pharo15
- Also committed directly on Pharo15: Make hasOutgoingCommits fast (#2077), Set git identity in test repositories (#2096).

### Pharo Launcher ([pharo-project/pharo-launcher](https://github.com/pharo-project/pharo-launcher)): 67 commits on dev

- New bisection window (toolbar button and image menu command) to find the first bad Pharo build, with undo and skip; the bisect command line was reworked on the same session object and fixed for a given Pharo version.
- A new template group lists the open Pharo pull requests, so an image can be created from the CI build of a PR.
- Template sources: unreadable or unknown entries are now ignored instead of hiding all categories; update prompts no longer pile up.
- Fixes: the macOS x64 app shipped an arm64 VM; create button stuck after a name-already-exists alert; environment variables with non-Latin-1 characters prevented launching (OSSubprocess patch).
- Documentation and screenshots updated to the current UI, now versioned per release with mike; new macOS install instructions.

### Other pharo-project repositories

- [pharo-website](https://github.com/pharo-project/pharo-website): news of week 48, an Agentic Pharo news item, and the updated launcher documentation link.
- [PharoTalks](https://github.com/pharo-project/PharoTalks): old talks added, plus talk update scripts.

## Mailing lists

### pharo-dev

- [News on PCRE2, OpenTelemetry, and Pharo for coding agents](https://lists.pharo.org/hyperkitty/list/pharo-dev@lists.pharo.org/thread/TDU4DO5KMLQ4W47IOR77R6RZX2GKYSSN/) (27 Nov): announcement of the pharo-agent plugin (MCP for Pharo + PLexus), OpenTelemetry-based agent observability, PCRE2 v2 regexes, OpenTelemetry for Pharo v1.4.0 and Pharo-Image-FS on Linux.
- [Fwd: what to do with AI found/fixed bugs](https://lists.pharo.org/hyperkitty/list/pharo-dev@lists.pharo.org/thread/6LQZ6NWP53UNZ5OHVWV3LZTVNVSTGAFW/) (started 20 Nov, replies up to 29 Nov): how bugs found and fixed with AI help, from testing about 200 Smalltalk packages, should be submitted given concerns about heavily AI-influenced PRs.

### pharo-users

- No new threads this week.
