Although we have coding guidelines and JavaDocs on the APIs, there are mistakes that are regularly done by new contributors in PRs, which often slip through the reviews.

This page should serve as a quick checklist for reviewers to remember what to look for to make sure that those things are addressed by the contributors.

This should be a living document, so every maintainer/reviewer is free to add stuff to the list, which he regularly notices in reviews.

## Checklist

1. proper bundle name in pom.xml ("openHAB Add-ons :: Bundles :: ... Binding")
1. include new bundles in build (main pom.xml) and karaf feature (in src/main/feature of the bundle)
1. NOTICE: EPLv2 license with NOTICE file
1. NOTICE: all dependencies must be listed in NOTICE file
1. README: Based on [our template](https://github.com/openhab/openhab-core/blob/master/tools/archetype/binding/src/main/resources/archetype-resources/README.md), same sections should be present
1. README: new line after every sentence
1. README: section headers should be capitalized ("Thing Configuration", not "Thing configuration")
1. README: mention all thing type ids, channel ids, configuration parameter keys in the appropriate section
1. i18n: only original language should be provided, translations should be managed in Crowdin.
1. Check copyright year in source file header. It can be auto corrected with `mvn -lp :<binding artifactid> license:format` in the root of the openhab-addons project.
1. Thing/Channel labels should be short (<25 chars, max 2-3 words) and capitalized
1. Thing and Channel's should [have semantic tags](https://next.openhab.org/docs/developer/bindings/thing-xml.html#tagging-conventions-for-commonly-confused-use-cases) where possible
1. conservative use of log levels (mainly debug, unless bugs to report or misconfiguration other than on things)
1. handler.initialize() to return fast and set a valid/correct Thing status
1. use of lambdas for runnables
1. handle REFRESH commands
1. All conversions of byte[] to String or vice versa should have the Charset specified as well. This includes converting a Input/OuputStream to a Reader/Writer.
1. Sockets and Input/OutputStreams should be used in try-with-resources statements if possible.
1. Make sure that `@NonNullByDefault` added to every class with the exception of classes with a DTO suffix or in a dto package.
1. Duplicate code should be refactored where possible.
1. In ThingHandler implementations, all asynchronous futures created during `initialize` should be cleaned up in `dispose`.
1. Thing config parameters: Specify units where applicable (e.g. `unit="s"` for seconds)
1. Thing config parameters: Add min/max value where applicable
1. Thing config parameters: Add `context` tag where applicable (e.g. `<context>network-address</context>`)
1. Channels declaration: Use Units of Measure (e.g. `Number:Temperature`)
1. Non-static fields and variables: Use camel case (i.e. no underscores or prefixes in names)
1. Use primitive over complex types (e.g. `int` vs. `Integer`)
1. Log stack traces only on severe errors (e.g. detection of a bug)
1. Don't log if a Thing goes offline due to an error. The text passed to `updateStatus()` is logged by the framework.
1. When calling `updateStatus()` with the description parameter, use a custom i18n key to allow translations.
1. Use checked exceptions: Extend custom exceptions from `Exception`
1. Don't throw `RuntimeException` on expected errors
1. Don't catch `Exception` unless an external method throws this exception. To handle unexpected expections catch `RuntimeException`. This can be helpful in repeated scheduled jobs to avoid stopping a refresh task due to temporary failure. 
1. Cache result of `getConfigAs()` and `getConfiguration()`
1. When creating a thread, declare it as daemon: `Thread.setDaemon(true)`
1. Name createad threads with `Thread.setName()` or via `Thread`'s constructor
1. Using synchronized on methods in a Handler should be looked at in detail because the parent class uses synchronized already on for example update of status, and this can result in dead locks.
1. Specify representation property in discovery results
1. Cancelling a task (`Future`): There's no need to check if it have been cancelled already
1. Any compiler warning that can't be avoided should be annotated with `@SuppressWarnings`
1. Check checkstyle warnings in `target/code-analysis/report.html`
1. Check formatting issues with `mvn spotless:check -Dspotless.check.skip=false`
1. JavaDoc can be checked with: `mvn javadoc:javadoc`. 
1. Any code that catches an `IOException` should also have a special catch for `InterruptedIOException`
1. Anytime an `InterruptedException` or an `InterruptedIOException` is caught, the code must return from the current method as soon as possible unless code is running in a binding managed thread, in which case use your best judgement.