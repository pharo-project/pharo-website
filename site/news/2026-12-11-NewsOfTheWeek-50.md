{
"title": "Pharo News of the Week 50/2026",
"layout": "blogpost",
"publishDate": "2026-12-11"
}

*Friday 4 December to Friday 11 December 2026*

## Highlights

- Bloc [v3.2.0](https://github.com/pharo-graphics/Bloc/releases/tag/v3.2.0) and Toplo [v0.13.0](https://github.com/pharo-graphics/Toplo/releases/tag/v0.13.0) were tagged on 11 December.
- [Pillar v12](https://github.com/pillar-markup/pillar/releases/tag/v12.0.0) is out: markup and tools for documentation, books and slides.
- Disabled breakpoints no longer slow down execution: the fix is merged in Pharo 15, 14 and 13 ([#20453](https://github.com/pharo-project/pharo/pull/20453)).
- Slots survive more operations: redefined and copied classes keep their layout and slots, the refactoring model holds slots, and push down/pull up keeps a slot's kind ([#20440](https://github.com/pharo-project/pharo/pull/20440), [#20438](https://github.com/pharo-project/pharo/pull/20438), [#20375](https://github.com/pharo-project/pharo/pull/20375)).
- Merged PRs: pharo 39 (Pharo 15: 34, Pharo 14: 4, Pharo 13: 1), iceberg 15, NewTools 9, pharo-vm 8, Spec 4, Bloc 4, Toplo 1.

## News

- Announcement: [Pillar v12](https://github.com/pillar-markup/pillar/releases/tag/v12.0.0) (9 Dec), the markup syntax and tools for writing and generating documentation, books and slides
- Blog post: [How busy is my Pharo image?](https://norbert.hartl.name/blog/2026-12-10_how-busy-is-my-pharo-image.html) (10 Dec), by Norbert Hartl

Follow on [Mastodon](https://mastodon.social/@pharoproject)

If you want to add your news to this list, use this form: https://tinyurl.com/4c89buy4

## Pharo 15

34 pull requests merged into Pharo15, the default branch of pharo-project/pharo.

### Calypso and tools

- [#20401](https://github.com/pharo-project/pharo/pull/20401) Calypso: Fix Browse test class on an empty selection
- [#20402](https://github.com/pharo-project/pharo/pull/20402) Calypso: Find class lists the classes of the selected packages
- [#20404](https://github.com/pharo-project/pharo/pull/20404) Calypso: Run *every case* of a parametrized test method when clicking the test icon
- [#20441](https://github.com/pharo-project/pharo/pull/20441) Add "Browse dependants" to the package menu of Calypso
- [#20460](https://github.com/pharo-project/pharo/pull/20460) Fix: "Remove Method and Browse Senders" Command browses methods that aren't Senders

### Refactoring, slots and code critics

- [#20323](https://github.com/pharo-project/pharo/pull/20323) Fix duplicate method execution in variable rename preview
- [#20375](https://github.com/pharo-project/pharo/pull/20375) Keep a slot's kind when pushing it down or pulling it up
- [#20432](https://github.com/pharo-project/pharo/pull/20432) Fix crash when a unary \`@ selector pattern is matched
- [#20433](https://github.com/pharo-project/pharo/pull/20433) Fix #20382: avoid flagging isEmpty not inside #isNotEmpty
- [#20438](https://github.com/pharo-project/pharo/pull/20438) Keep slots in the refactoring model
- [#20440](https://github.com/pharo-project/pharo/pull/20440) Keep the layout and slots of redefined and copied classes

### Kernel, system and debugger

- [#20453](https://github.com/pharo-project/pharo/pull/20453) Disabled breakpoints no longer slow down execution (also backported to Pharo 14, [#20452](https://github.com/pharo-project/pharo/pull/20452), and Pharo 13, [#20454](https://github.com/pharo-project/pharo/pull/20454))
- [#20423](https://github.com/pharo-project/pharo/pull/20423) Remove UITheme focusIndicator cache leaking objects
- [#20426](https://github.com/pharo-project/pharo/pull/20426) Read environment variables with the VM byte-array primitive
- [#20430](https://github.com/pharo-project/pharo/pull/20430) Deprecation log can fill up memory
- [#20431](https://github.com/pharo-project/pharo/pull/20431) Fix removing a trait used in a sum with exclusions
- [#20436](https://github.com/pharo-project/pharo/pull/20436) Fix OSWindow>>title answering the attributes instead of the title
- [#20439](https://github.com/pharo-project/pharo/pull/20439) Deprecate #crTrace, #traceCr and #traceCr:
- [#20443](https://github.com/pharo-project/pharo/pull/20443) Use the internal line ending in core strings
- [#20467](https://github.com/pharo-project/pharo/pull/20467) Stop using deprecated icon names (the same change landed in iceberg, NewTools and Spec)

### Tests

- [#20286](https://github.com/pharo-project/pharo/pull/20286) Wait for the callback in the TKTFutureTest success callback tests
- [#20422](https://github.com/pharo-project/pharo/pull/20422) Fix flaky FLEphemeronTest>>testWeakKeyAssociationMourningBeforeMaterialization
- [#20425](https://github.com/pharo-project/pharo/pull/20425) Test ZnClient content reader without external server
- [#20434](https://github.com/pharo-project/pharo/pull/20434) Add tests for #11419, #17959 and #17960
- [#20437](https://github.com/pharo-project/pharo/pull/20437) Fix flaky ZipArchiveTest>>testArchiveWithThousandFilesShouldWork (also in Pharo 14, [#20461](https://github.com/pharo-project/pharo/pull/20461))
- [#20462](https://github.com/pharo-project/pharo/pull/20462) Make ProcessSpecificTest deterministic with semaphores instead of Delays

### Documentation and cleanups

- Class comments improved for OCNotice, OmStore, FLMapper, ReCriticEngine and ReSystemAnnouncer, the core of Refactoring-Changes, and RBEntity and its subclasses (6 PRs, e.g. [#20419](https://github.com/pharo-project/pharo/pull/20419))
- [#20428](https://github.com/pharo-project/pharo/pull/20428) Some trivial cleanups: temps / optimized consructs
- [#20435](https://github.com/pharo-project/pharo/pull/20435) README: fix the stargazers chart and the build links

### Pharo 14 (4 PRs)

- [#20338](https://github.com/pharo-project/pharo/pull/20338) Backport SUnit-SmokeVerifier
- [#20466](https://github.com/pharo-project/pharo/pull/20466) Backport: Remove ZnClientTest>>testQueryGoogle
- Plus the backports of the disabled-breakpoints fix ([#20452](https://github.com/pharo-project/pharo/pull/20452)) and the ZipArchiveTest fix ([#20461](https://github.com/pharo-project/pharo/pull/20461)) listed above

### Pharo 13 (1 PR)

- The backport of the disabled-breakpoints fix ([#20454](https://github.com/pharo-project/pharo/pull/20454)) listed above

## VM and other repositories

### VM ([pharo-project/pharo-vm](https://github.com/pharo-project/pharo-vm)): 8 PRs on pharo-12, most of them about the permanent space

- [#1169](https://github.com/pharo-project/pharo-vm/pull/1169) Do not write unchanged fields when swizzling perm space objects on load
- [#1221](https://github.com/pharo-project/pharo-vm/pull/1221) Set the FileAttributesPlugin session id when the plugin loads
- [#1230](https://github.com/pharo-project/pharo-vm/pull/1230) Add Tonel method order check script and run it in VM Unit Tests
- [#1235](https://github.com/pharo-project/pharo-vm/pull/1235) Do not pin objects when moving them to perm space
- [#1236](https://github.com/pharo-project/pharo-vm/pull/1236) Check a perm destination once in primitiveStringReplace
- [#1238](https://github.com/pharo-project/pharo-vm/pull/1238) Do not clear the remembered bit of perm objects that do not have it
- [#1239](https://github.com/pharo-project/pharo-vm/pull/1239) Delete the old perm space data file before saving a composed image
- [#1242](https://github.com/pharo-project/pharo-vm/pull/1242) Resorting methods touched from outside
- On the gilun branch: a fix for same-thread GIL callback re-entry.

### Spec ([pharo-spec/Spec](https://github.com/pharo-spec/Spec)): 4 PRs on Pharo15

- [#2021](https://github.com/pharo-spec/Spec/pull/2021) Fix non expanded grid layout in vertical box
- [#2024](https://github.com/pharo-spec/Spec/pull/2024) Run Spec tests in the UI process in headless images
- [#2026](https://github.com/pharo-spec/Spec/pull/2026) Log the processes when a SpBaseTest signals an error
- [#2029](https://github.com/pharo-spec/Spec/pull/2029) Stop using deprecated icon names
- On the dev-3.0 branch: presenter traversal now extends to menus, window parts and layouts.

### NewTools ([pharo-spec/NewTools](https://github.com/pharo-spec/NewTools)): 8 PRs on Pharo15, 1 on Pharo14

- [#1595](https://github.com/pharo-spec/NewTools/pull/1595) StPackageRelationGraph: an extension does not inherit the dependencies of the extended class
- [#1606](https://github.com/pharo-spec/NewTools/pull/1606) Remove stray caption under the logo in the Welcome browser
- [#1607](https://github.com/pharo-spec/NewTools/pull/1607) Scopes Editor: fix the "Class references" menu
- [#1608](https://github.com/pharo-spec/NewTools/pull/1608) Add a browser of the dependants of packages
- [#1612](https://github.com/pharo-spec/NewTools/pull/1612) Method browser: run the whole matrix of a parametrized test
- [#1613](https://github.com/pharo-spec/NewTools/pull/1613) Debugger tests: find the frames by their method, not their position
- [#1615](https://github.com/pharo-spec/NewTools/pull/1615) Fix flacky trascript tests + repackage
- [#1616](https://github.com/pharo-spec/NewTools/pull/1616) Stop using deprecated icon names
- Pharo14: [#1614](https://github.com/pharo-spec/NewTools/pull/1614) Backport: Run the method browser and debugger extension tests on the UI thread
- On the dev-2.0 branch: the configuration is no longer created during startup when there is none yet, which avoided two engine initializations on GTK.

### Iceberg ([pharo-vcs/iceberg](https://github.com/pharo-vcs/iceberg)): 15 PRs on Pharo15

- [#2101](https://github.com/pharo-vcs/iceberg/pull/2101) Tags know the semantic version they name; IceSemanticVersion compares number by number
- [#2128](https://github.com/pharo-vcs/iceberg/pull/2128) Remove the ftp:// check from IceMetacelloPharoPlatform
- [#2129](https://github.com/pharo-vcs/iceberg/pull/2129) Sort tags by version number in the create tag dialog
- [#2131](https://github.com/pharo-vcs/iceberg/pull/2131) Fix branch dialog when a remote has no branches
- [#2133](https://github.com/pharo-vcs/iceberg/pull/2133) Fix the error message of IceTipEntityModel class>>#new (fixes #1818)
- [#2134](https://github.com/pharo-vcs/iceberg/pull/2134) IceLibgitRepository>>#description uses ifNil:ifNotNil: (fixes #1741)
- [#2135](https://github.com/pharo-vcs/iceberg/pull/2135) Reject spaces in GitHub owner and project names when cloning (fixes #2132)
- [#2136](https://github.com/pharo-vcs/iceberg/pull/2136) Remove the dead Hiedra alt history browsers (fixes #2024)
- [#2137](https://github.com/pharo-vcs/iceberg/pull/2137) Discard All works on a repository without commit (fixes #1844)
- [#2138](https://github.com/pharo-vcs/iceberg/pull/2138) Push works on a repository without commit (fixes #2121)
- [#2139](https://github.com/pharo-vcs/iceberg/pull/2139) Do not create empty commits from a selection without change (fixes #2057)
- [#2141](https://github.com/pharo-vcs/iceberg/pull/2141) Fix #1938: readable message when the located folder is not a git repository
- [#2149](https://github.com/pharo-vcs/iceberg/pull/2149) Revert changes on traits (fixes #1320)
- [#2152](https://github.com/pharo-vcs/iceberg/pull/2152) Remove the spurious IceTipEntityModelTest (fixes #2151)
- [#2154](https://github.com/pharo-vcs/iceberg/pull/2154) Stop using deprecated icon names

### libgit2 bindings ([pharo-vcs/libgit2-pharo-bindings](https://github.com/pharo-vcs/libgit2-pharo-bindings)): 3 commits on the experimental-run-in-thread branch, nothing on Pharo15

- String arrays allocated by the image are now freed with the image allocator; on Windows, freeing them with libgit2's allocator corrupted the heap, typically right after a commit.
- A process-local wrapper, to prepare taking data from different threads.

### Bloc ([pharo-graphics/Bloc](https://github.com/pharo-graphics/Bloc)): 4 PRs on dev; tag [v3.2.0](https://github.com/pharo-graphics/Bloc/releases/tag/v3.2.0) on 11 December

- [#928](https://github.com/pharo-graphics/Bloc/pull/928) chore: notEmpty -> isNotEmpty
- [#929](https://github.com/pharo-graphics/Bloc/pull/929) Optimize BlElement taskQueue allocation
- [#931](https://github.com/pharo-graphics/Bloc/pull/931) Make monospace use a monospace font family
- [#932](https://github.com/pharo-graphics/Bloc/pull/932) Move demo and script code out of the Bloc package
- Also on dev: the demos are now instance-side methods under a BlBlocDemo root, and Alexandrie was upgraded.

### Toplo ([pharo-graphics/Toplo](https://github.com/pharo-graphics/Toplo)): 1 PR on dev; tag [v0.13.0](https://github.com/pharo-graphics/Toplo/releases/tag/v0.13.0) on 11 December

- [#428](https://github.com/pharo-graphics/Toplo/pull/428) Fix settling skin phases
- Also on dev: Bloc and Album were upgraded.

### Pharo Launcher ([pharo-project/pharo-launcher](https://github.com/pharo-project/pharo-launcher)): 11 commits on dev

- The command line creates its configuration folder on a first run.
- Template sources are kept when their forced update fails (for example without network).
- Storing the Pharo settings works again: the messages sent by the stored settings factory are no longer deprecated.
- A clearer error when an image has no pharo.version file.
- Interactions is loaded from its v0.1 release; the TelePharo and PharoThings template sources are removed.
- The images list gets 60% of the window height; selecting an image whose initialization script is gone no longer fails.
- Deprecations are no longer logged to the Transcript, so they do not mix with command-line output ([#799](https://github.com/pharo-project/pharo-launcher/pull/799)).

### Other repositories

- [pharo-website](https://github.com/pharo-project/pharo-website): a HAL news item; the contribution pages no longer mention a license agreement.

## Mailing lists

### pharo-dev

- No new threads this week.

### pharo-users

- No new threads this week.
