Although we have coding guidelines and JavaDocs on the APIs, there are mistakes that are regularly done by new contributors in PRs, which often slip through the reviews.

This page should serve as a quick checklist for reviewers to remember what to look for to make sure that those things are addressed by the contributors.

This should be a living document, so every maintainer/reviewer is free to add stuff to the list, which he regularly notices in reviews.

## Checklist

1. proper bundle name in pom.xml ("openHAB Add-ons :: Bundles :: BTicino ... Binding")
1. include new bundles in build (main pom.xml) and karaf feature (in src/main/feature of the bundle)
1. NOTICE: EPLv2 license with NOTICE file
1. NOTICE: all dependencies must be listed in NOTICE file
1. README: Based on [our template](https://github.com/openhab/openhab-core/blob/master/tools/archetype/binding/src/main/resources/archetype-resources/README.md), same sections should be present
1. README: new line after every sentence
1. README: section headers should be capitalized ("Thing Configuration", not "Thing configuration")
1. README: mention all thing type ids, channel ids, configuration parameter keys in the appropriate section
1. Thing/Channel labels should be short (<25 chars, max 2-3 words) and capitalized
1. conservative use of log levels (mainly debug, unless bugs to report or misconfiguration other than on things)
1. handler.initialize() to return fast and set a valid/correct Thing status
1. use of lambdas for runnables
1. handle REFRESH commands
1. All conversions of byte[] to String or vice versa should have the Charset specified as well. This includes converting a Input/OuputStream to a Reader/Writer.
1. Sockets and Input/OutputStreams should be used in try-with-resources statements if possible.
1. Make sure that `@NonNullByDefault` added to every class with the exception of classes with a DTO suffix or in a dto package.
1. Duplicate code should be refactored where possible.
1. In ThingHandler implementations, all asynchronous futures created during `initialize` should be cleaned up in `dispose`.