# Banstrats compatibility replay

[Commitkin](https://www.commitkin.com) runs one historical Banstrats registration test for maintainers reviewing [Banbot’s Cobra change](https://github.com/commitkin/demo-banbot). This is an independent replay of [issue 171](https://github.com/banbox/banbot/issues/171). Do not run the application.

The [original Banstrats source](https://github.com/banbox/banstrats/tree/abca0cc626ca713001f90f3c7cf421446d683e12) is licensed under AGPLv3. On December 20, 2026 we retained all Go files unchanged, both embedded HTML files, the license and module files. We omitted unrelated files and automation, replaced the README and added the Commitkin workflow.

The original go.mod requires Banbot v0.4.0. For both ZIP replacements we fixed banexg at v0.2.57 in place of the July pseudo-version and added Cobra v1.10.2, pflag v1.0.9 and mousetrap v1.1.0 to match the candidate requirements. We added 142 checksums with `go mod download all`. Go 1.26.11 keeps Sonic v1.15.0 on its native decoder.

The root test `go test -run ^TestMainBlankImportRegistersFundingRateSource$ .` checks registration metadata. Compiling the root package also builds adv through the blank import in main.go. No application, market data, trading, credentials or external services are needed.
