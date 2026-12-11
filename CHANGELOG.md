# Changelog


## v1.8.1

### plugins

* 🐛 **Stop publishing `maven-core` as a Maven plugin dependency**
  The Maven plugin declared `maven-core` as a runtime dependency, even though Maven provides its core classes to plugins itself.
  This exposed its transitive dependencies in the published POM, including a Guava version with a known vulnerability.
  The plugin now only depends on `maven-plugin-api`.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.8.0...v1.8.1


## v1.8.0

### spring-test

* ✨ **New module to approve Spring test application contexts**
  Add `spring-test` module that prints all distinct Spring test application contexts of a project, so new contexts slowing down the test suite show up as a failed approval.
  Use `approve(springTestContexts("com.example")).printedAs(contextConfigurations()).byFile()` to approve them.
  The contexts are determined statically from Spring's context cache key, without starting any context.
  Usages of `@DirtiesContext` are listed with the context they cause to be restarted.
  ([#405](https://github.com/mkutz/ApproveJ/issues/405))

### core, image, json-jackson, json-jackson3, yaml-jackson & yaml-jackson3

* ✨ **Complete JSpecify nullability annotations**
  All classes of the library modules are now `@NullMarked`, so the whole public API declares its nullability.
  Kotlin and null-checking tools see precise types instead of platform types.

### bom

* 🐛 **Only manage published artifacts**
  The BOM no longer lists the IntelliJ plugin and the Spring Boot example, which are not published to Maven Central.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.7.0...v1.8.0


## v1.7.0

### core

* ⚠️ **Remove deprecated `defaultFileReviewerScript` property**
  The configuration property deprecated since 1.1 has been removed.
  Use `defaultFileReviewer = script` with `reviewerScript` instead.

### database-spring-boot

* ✨ **New module for Spring Boot database testing**
  Add `database-spring-boot` module providing a Spring Boot auto-configuration that wraps the Spring-managed `DataSource` with a `RecordingDataSource` automatically.
  Add the dependency and the injected `DataSource` records SQL out of the box — no `BeanPostProcessor` boilerplate.
  Recording can be disabled with `approvej.database.recording.enabled=false`.
  ([#256](https://github.com/mkutz/ApproveJ/issues/256))


## v1.6.2

### plugins

* 🐛 **Run Gradle tasks against all test task classpaths**
  The Gradle plugin hardcoded the `test` source set when building the inventory CLI classpath.
  Projects whose approval tests live in another source set (e.g. a custom `integrationTest` `JvmTestSuite`) failed with `ClassNotFoundException`, and `approvejCleanup` could delete valid approved files it was unable to resolve.
  The `approvej*` tasks now run against the combined classpath of all `Test` tasks, so they work regardless of which source set holds the approval tests, with no extra configuration.
  They also fail fast with an actionable message when the inventory CLI is missing from the classpath instead of surfacing a raw `ClassNotFoundException`.
  ([#325](https://github.com/mkutz/ApproveJ/issues/325))

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.6.1...v1.6.2


## v1.6.1

### core

* 🐛 **Fix test method detection in Kotlin lambdas on separate threads**
  `StackTraceTestFinderUtil` failed to find the test method when `approve().byFile()` was called
  from a Kotlin lambda running on a separate thread (e.g. Awaitility's `untilAsserted`).
  The utility now falls back to `Class.getEnclosingMethod()` to resolve the test method
  from anonymous inner classes.
  Also fixed the lambda name regex to support multi-digit indices.
  ([#98](https://github.com/mkutz/ApproveJ/issues/98))

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.6.0...v1.6.1


## v1.6.0

### core

* ✨ **AI-assisted file reviewer**
  A new `ai` reviewer that calls an AI CLI tool (e.g., Claude, Gemini, Codex) to review differences between received and approved files.
  Configure with `defaultFileReviewer = ai` and `reviewerAiCommand = claude -p --allowedTools Read`.
  Supports text diffs and image comparisons.
  ([#275](https://github.com/mkutz/ApproveJ/issues/275))

* ✨ **Auto-update inline values**
  `byValue()` can now automatically rewrite the string literal in the test source file when a mismatch is detected.
  Configure `defaultInlineValueReviewer = automatic` in `approvej.properties` to enable.
  You can also use `script` or `ai` to review changes via a diff tool or AI before applying them.
  Supports Java, Kotlin, Groovy, and Scala source files.
  ([#283](https://github.com/mkutz/ApproveJ/issues/283))

* 🛠️ **Explicit reviewer configuration**
  Reviewer configuration is now explicit: set `defaultFileReviewer` (or `defaultInlineValueReviewer`) to `none`, `automatic`, `script`, or `ai`.
  The `script` reviewer reads its command from the new `reviewerScript` property.
  The `ai` reviewer reads its command from the new `reviewerAiCommand` property.
  The old `defaultFileReviewerScript` property still works but is deprecated and logs a warning.

* 🛠️ **Rename `FileReviewer` to `Reviewer`**
  All reviewer classes have been renamed to remove the "File" prefix, since reviewers are now used for both file-based and inline value approvals.
  `FileReviewer` → `Reviewer`, `NoneFileReviewer` → `NoneReviewer`, `AutomaticFileReviewer` → `AutomaticReviewer`, `ScriptFileReviewer` → `ScriptReviewer`, `AiFileReviewer` → `AiReviewer`, `FileReviewResult` → `ReviewResultRecord`, `FileReviewerProvider` → `ReviewerProvider`.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.5.2...v1.6.0


## v1.5.2

### core

* 🐛 **Use canonical class names for nested classes in inventory**
  `ApprovedFileInventory` now uses canonical names (dots) instead of JVM binary names (`$`) for nested
  classes, making inventory entries easier to resolve in tools like the IntelliJ plugin.
  ([#257](https://github.com/mkutz/ApproveJ/issues/257))


## v1.5.1

### image

* 🛠️ **Default image file extension to png**
  `ImageFileApprover` now defaults to `.png` when the path provider uses the default `.txt` extension,
  preventing image data from being written to text files.

* 🐛 **Register image approvals in inventory**
  `ImageApprovalBuilder.byFile()` now registers approved image files in the inventory,
  matching the behavior of `ApprovalBuilder.byFile()`.

### IntelliJ plugin

* ✨ **Image diff viewer**
  A custom three-panel diff tool (Received | Pixel Difference | Approved) highlights pixel-level
  changes between image approvals. Matching pixels are shown as dimmed grayscale; differing pixels
  are highlighted in magenta.

* 🎨 **Navigate to approved file after approve/reject**
  Clicking "Approve" or "Reject" in the diff viewer now opens the approved file in the editor
  instead of leaving the stale diff view open.


## v1.5.0

### database-jdbc

* ✨ **New module for database testing**
  Add `database-jdbc` module providing two complementary approaches to database approval testing:
  - **Approve SQL** queries using `RecordingDataSource` and `SqlPrintFormat`.
  - **Approve database state** by snapshotting query results with `DatabaseSnapshot` and printing them as Markdown tables.
  ([#207](https://github.com/mkutz/ApproveJ/issues/207))

### image

* ✨ **New module for visual regression testing**
  Add `image` module providing a fluent API (`ImageApprovalBuilder.approveImage()`) for image approval testing:
  - Supports testing screenshots from browser automation tools (Playwright, Selenium) via `byte[]` or `BufferedImage`.
  - Includes multiple comparators: **Perceptual hashing (pHash)** (robust to font rendering and minor changes) and **Pixel-wise comparison**.
  - Provides region-based image scrubbing to mask dynamic content like timestamps or dynamic ads.
  ([#152](https://github.com/mkutz/ApproveJ/issues/152))

### core

* ⚠️ **Remove deprecated `ScriptReviewer.script()`**
  The static factory method deprecated since 1.1 has been removed.
  Use `Reviewers.script()` instead.

* 🛠️ **Fix potential null dereference in `FileApprover`**
  `handleOldApprovedFiles()` could pass a null filename to `Pattern.compile()` when the filename pattern didn't match.

### http

* 🛠️ **Improve thread safety of `HttpStubServer`**
  `receivedRequests` now uses `CopyOnWriteArrayList` and `nextResponse` uses `AtomicReference` for safe cross-thread access between the HTTP handler and test threads.

### manual

* 📖 **Document SonarQube S2699 workaround**
  Added a SonarQube/SonarCloud section to the configuration chapter explaining how to configure `customAssertionMethods` so that `byFile()` and `byValue()` are recognized as assertions.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.4.7...v1.5.0


## v1.4.7

### core

* 🐛 **Fix `byFile()` for inner and nested test classes**
  `approve().byFile()` failed when called from a JUnit 5 `@Nested` inner class (Java or Kotlin)
  because the source file lookup used the inner class name instead of the top-level class name.
  The approved file name now includes enclosing class names separated by dots
  (e.g. `OuterTest.InnerTest-methodName-approved.txt`).
  ([#253](https://github.com/mkutz/ApproveJ/issues/253))

### IntelliJ plugin

* ✨ **Diff view navigation and actions**
  The diff viewer now shows a notification panel with "Navigate to Test", "Approve", and "Reject"
  actions. Content titles clearly label which side is "Received" and which is "Approved".
  ([#250](https://github.com/mkutz/ApproveJ/issues/250))

* ✨ **One-click reject**
  A new "Reject" action deletes the received file without copying its content to the approved file.
  Available in the diff viewer and in the received file editor banner.

* 🎨 **Simplified gutter icon for pending approvals**
  When a received file exists, clicking the gutter icon now directly opens the diff view instead
  of showing a popup menu.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.4.6...v1.4.7


## v1.4.6

### core

* 🐛 **Preserve inventory entries for unexecuted approvals**
  When a test with multiple `approve().byFile()` calls failed before reaching all approvals,
  the inventory entries for unexecuted approvals were dropped.
  This caused IntelliJ plugin gutter icons to disappear for those approvals.
  ([#230](https://github.com/mkutz/ApproveJ/issues/230))
  Thanks to [@DeepsanBhandari](https://github.com/DeepsanBhandari) for the contribution!

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.4.5...v1.4.6


## v1.4.5

### core

* 🐛 **Capture ISO instants without fractions of a second**
  `Scrubbers.isoInstants()` now also matches instants without fractional seconds (e.g., `2019-02-25T12:34:56Z`).
  Thanks to [@helgewessels](https://github.com/helgewessels) for the contribution!

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.4.4...v1.4.5


## v1.4.4

### core

* 🐛 **Fix CRLF/LF mismatch in file comparison**
  Normalize `\r\n` to `\n` when reading approved files and when receiving printed values, so approvals work correctly on Windows.
  ([#238](https://github.com/mkutz/ApproveJ/issues/238))

* 🐛 **Fix inventory using OS-specific path separators**
  Normalize backslashes to forward slashes when writing inventory entries, so the inventory file is portable across platforms.
  ([#239](https://github.com/mkutz/ApproveJ/issues/239))

* 🐛 **Use `\n` instead of `%n` in printers and `ApprovalError`**
  Java's `%n` produces `\r\n` on Windows, making printer output platform-dependent.
  All built-in printers now produce deterministic `\n` line endings.

### json-jackson, json-jackson3, yaml-jackson & yaml-jackson3

* 🐛 **Normalize CRLF in Jackson printer output**
  Jackson's `DefaultPrettyPrinter` uses `System.lineSeparator()`, producing `\r\n` on Windows.
  All Jackson-based print formats now normalize output to `\n`.

### CI

* ✅ **Add Windows CI job**
  The PR build workflow now includes a `windows-latest` job to catch platform-specific regressions.
  ([#236](https://github.com/mkutz/ApproveJ/issues/236))

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.4.3...v1.4.4


## v1.4.3

### core

* 🐛 **Fix Windows file path handling in `StackTraceTestFinderUtil`**
  Use `URL.toURI()` instead of `URL.getPath()` to avoid `InvalidPathException` on Windows.
  Normalize backslashes before regex matching so file lookup works on both platforms.
  ([#234](https://github.com/mkutz/ApproveJ/issues/234))


## v1.4.2

IntelliJ plugin only, see [plugin changelog](plugins/approvej-intellij-plugin/CHANGELOG.md).


## v1.4.1

IntelliJ plugin only, see [plugin changelog](plugins/approvej-intellij-plugin/CHANGELOG.md).


## v1.4

### core

* 🛡️ **Dangling approval detection**
  ApproveJ now detects `approve()` calls that are missing a terminal method (`byFile`, `byValue`, `by`).
  Annotate your test class with `@ApprovalTest` to enable a JUnit `AfterEachCallback` that fails
  the test when a dangling approval is found. A shutdown hook provides a fallback warning when
  the extension is not active.


### manual

* 📖 **Restructured and polished documentation**
  The manual has been reorganized for usability: chapters follow a clearer progression,
  custom extensions moved to the Extensions chapter, and typos and grammar have been fixed throughout.

* 📖 **New IntelliJ Plugin chapter**
  A dedicated chapter documents installation, diff viewer, one-click approval, navigation,
  and dangling approval inspection with screenshots.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.3.2...v1.4


## v1.3.2

### plugins

Note that the Gradle plugin is still pending release on the Gradle Plugin portal.

* 👀 review all unapproved files
  The new task/goal allows to trigger a review on all remaining unapproved received files via `gradle approvejReviewUnapproved` or `mvn approvej:review-unapproved` without needing to re-run all other tests.
  This uses the currently configured `defaultFileReviewerScript` or `defaultFileReviewer`.
  See [manual](https://approvej.org/#cleanup_review_unapproved)

* 🙈 auto-approve all received files
  The new task/goal in the build tool plugins allows to automatically approve all remaining received files in a project via `gradle approvejApproveAll` or `mvn approvej:approve-all`.
  Just like the automatic file reviewer, you should only use this if you still review the changes before committing them to version control!
  See [manual](https://approvej.org/#cleanup_approve_all)

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.3.1...v1.3.2


## v1.3.1

### core

* 🐞 this release fixes a nasty bug, which caused ApproveJ to misplace approved files in a wrong folders like `bin` instead of next to test source as intended (see #200)
  This probably happened for quite some time and was only now discovered via the new inventory mechanism released in v1.3.


## v1.3

### core

* 📋 new inventory mechanism
  ApproveJ now keeps all created approved files in an inventory file (`.approvej/inventory.properties` in your project).
  This file allows to implement a cleanup mechanism (see below)


### approvej-gradle-plugin & approvej-maven-plugin

* ⚙️ [cleanup mechanism](https://approvej.org/#cleanup)
  You can now get a list of all approved files that no longer have a corresponding test by executing `./gradlew approvejFindLeftovers` /`mvn approvej:find-leftovers`
  Running `./gradlew approvejCleanup`/`mvn approvej:cleanup` automatically deletes those files for you.

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.2.2...v1.3


## v1.2.2

ab5140c Defer staging repository discovery to projectsEvaluated
da4fdcc Discover staging repositories dynamically for JReleaser
fc12451 Document dependency sorting convention
5a22ed4 Bump org.junit.platform:junit-platform-launcher from 6.0.2 to 6.0.3
e750fed Bump junit from 6.0.2 to 6.0.3


## v1.2.1

### core

* 🔍 getter-only property discovery in `MultiLineStringPrintFormat`
  `get*` and `is*` methods without backing fields are now discovered and included as properties, consistent with the Jackson-based formats.
  Field-backed properties appear in declaration order, followed by getter-only properties alphabetically; sorted mode interleaves all by name.
  ⚠️ Note that this is a potential breaking change as your approved files will now contain additional lines


### json-jackson & json-jackson3

* 🪲 the order of method-only properties is now deterministic
  Before, the properties defined by getters (`get*` or `is*`) were printed in arbitrary order.
  Now these properties are printed in alphabetic order after the field-backed properties, which are still in order of declaration.
  Resolves #173
  ⚠️ Note that this is a potential breaking change the order of properties in you existing approved files might be different


### yaml-jackson & yaml-jackson3

* 🎯 deterministic property ordering is now applied to YAML output, matching the behavior of the JSON modules.
  ⚠️ Note that this is a potential breaking change the order of properties in you existing approved files might be different


### manual

* 📖 added cheat sheet (HTML and printable PDF), cross-references between chapters, and CI/CD guidance
* 📖 documented getter-only property discovery

**Full Changelog**: https://github.com/mkutz/ApproveJ/compare/v1.2...v1.2.1


## v1.2

### json-jackson & yaml-jackson

* ⚠️ potentially breaking change: both modules now require you to define the Jackson dependency yourself.
  If you're using ApproveJ in a Spring Boot service or a similar setting, you probably already have that.


### 🆕 json-jackson3 & yaml-jackson3

Technically new modules, that allow to use Jackson 3 (instead of Jackson 2 as used by json-jackson and yaml-jackson).
The APIs are identical, though.


### 🆕 http

The mew module can be used to test the integration with external service.

* 🥸 the [`HttpStubServer`](https://approvej.org/javadoc/http/org/approvej/http/HttpStubServer.html) can be used to simulate the service and store the received requests for approval.
  If you already use WireMock, you can simply use the [`http-wiremock`](https://approvej.org/#_wiremock_adapter) dependency to get some adapter logic.

* 🖨️ received HTTP requests can be printed as http request files (as [defined by JetBrains](https://www.jetbrains.com/help/idea/exploring-http-syntax.html)) using the new [ReceivedHttpRequestPrintFormat](https://approvej.org/javadoc/http/org/approvej/http/ReceivedHttpRequestPrintFormat.html)

* 🧽 [scrubbers](https://approvej.org/#_http_scrubbers) for headers are included

Check the [manual](https://approvej.org/#_http) for more details.
