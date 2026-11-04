# brotli contribution report

- Upstream: https://github.com/google/brotli (default branch `master`)
- Fork: https://github.com/b84330808/brotli
- Upstream base for all branches: `d89c4b1` ("Synchronize BrotliInputStream operations on a mutex like other wrapper/dec classes.")
- Commit author on every fix: `b84330808 <b84330808@gmail.com>`, no AI / Co-Authored-By trailer.

## Summary

| # | Branch (fork) | SHA | Upstream issue | PR title |
|---|---|---|---|---|
| 1 | `csharp-eof-semantics` | `a950c8584854a3c35ca163d12c04e6256187ef6c` | #1339, #899 | csharp: use .NET end-of-stream semantics in the decoder |
| 2 | `c89-decoder-armv7` | `04a85c9baf061946763b4115ed372375e04dfc16` | #1415 | Keep the decoder C89 compatible, including on ARMv7 |
| 3 | `go-cbrotli-static-link-order` | `7aabfed80cf5c5f8aa213dbb2a00d4ddd332f0e0` | #1189 | cbrotli: list libbrotlicommon last in the cgo pkg-config directive |

Each branch has one commit on top of upstream `d89c4b1`. The three merge
together cleanly. Nothing was posted upstream (no PRs, comments or issues).
No private or security findings: fix 1's hang (#1339) is already public with
the fix described in the issue; fixes 2 and 3 are build/link bugs.

## Policy notes

- `CONTRIBUTING.md`: Google Individual CLA required (user has it signed). All
  submissions reviewed through GitHub pull requests. Follow Google style
  guides; C code must be C89 compatible. Larger contributions: open an issue
  first.
- No `AGENTS.md`, `CLAUDE.md`, PR template (`.github/pull_request_template.md`
  or similar), or AI-contribution policy exists in upstream. AI-assisted PRs
  are not banned; upstream has merged a PR from a branch named
  `agent/fix-base64-position-wrap` (#1516).
- No DCO / `Signed-off-by` requirement.
- `SECURITY.md`: report vulnerabilities via https://g.co/vulnz, not public issues.
- How changes land: Copybara. A maintainer imports the GitHub PR into
  Google's internal repo; after internal review Copybara-Service pushes a
  commit "Merge pull request #N from user:branch" (committer
  `Copybara-Service <copybara-worker@google.com>`, body has
  `PiperOrigin-RevId`). Contributor commits keep their original author.
  Internal-only changes show up as author `Brotli <no-reply@google.com>`.
  Expect the PR to be closed/merged by Copybara rather than the GitHub
  merge button; maintainers sometimes rewrite small fixes internally (e.g.
  `bb819ba` "Fix typo. See .../pull/1533").
- CI (`.github/workflows/build_test.yml`) runs `dotnet build` / `dotnet test`
  for `csharp/` on ubuntu-latest (net9.0).
- No text aimed at AI agents was found in the upstream repo, issues or PRs read.

## Issues triaged and skipped

| Issue | Reason skipped |
|---|---|
| #1606 encoder memory manager OOM | open PR #1607 |
| #1596 MANIFEST.in `_brotli.cc` | open PR #1604 |
| #1546 Java large-window distance LUT | open PR #1581 |
| #1396 Python `output_buffer_limit` | closed PR #1525 exists |
| #1462 CLI `-f` follows symlink | closed PR #1535 exists |
| #1389 encoder DCHECK with large input (q6) | does not reproduce on master with `-DBROTLI_DEBUG=1` (8 MiB lgwin 21 and 32 MiB lgwin 24 inputs); the asserting check was removed/reworked by upstream commits (`42a2ed4` "Remove unnecessary ring buffer boundary checks", `a3abcbe`). Issue is still open but appears fixed. |

---

## Fix 1: C# decoder end-of-stream handling (#1339, #899)

- Branch: `csharp-eof-semantics`
- Commit: `a950c8584854a3c35ca163d12c04e6256187ef6c`
- Files: `csharp/org/brotli/dec/BitReader.cs`, `csharp/org/brotli/dec/BrotliInputStream.cs`,
  new test `csharp/org/brotli/dec/EndOfStreamTest.cs`
- Issues: google/brotli#1339 (open since 2025-09-30, no PR),
  google/brotli#899 (open since 2021-04-27, no PR). Both public reports;
  the hang is a public, already-described issue, not a new private finding.

### Bug

The C# decoder is a Sharpen transpile of an old Java decoder. Java's
`InputStream.read` returns -1 at EOF; .NET's `Stream.Read` returns 0. The Java
decoder has since been fixed, but the C# copy still has the Java convention in
three places:

1. `BitReader.CopyBytes` (used for uncompressed meta-blocks) checked
   `len == -1`; with truncated input it spins forever because the source
   stream keeps returning 0. Any truncated/corrupt stream with an
   uncompressed meta-block hangs `BrotliInputStream.Read`.
2. `BrotliInputStream.Read` returned -1 at EOF, violating the `Stream`
   contract; `Stream.CopyTo` passes the -1 to `Write` and throws
   `ArgumentOutOfRangeException`.
3. `BrotliInputStream.Read` returned -1 (instead of the byte count) when it
   had copied bytes left in the internal buffer by `ReadByte` but the decoder
   produced nothing more, silently dropping those bytes.

Fix: treat `len <= 0` as EOF in `CopyBytes` (same as the existing `Refill`
code and the Java decoder), return `outputUsed + copyLen` from `Read` (0 at
EOF), and map 0 to -1 in `ReadByte`.

### Competing PR search (all states)

Searched `repo:google/brotli is:pr` for: `1339`, `899`, `csharp`, `C# decoder`,
`dotnet`, `.NET`, `BitReader`, `BitReader.cs`, `CopyBytes`, `CopyTo`,
`BrotliInputStream C#`, `csharp EOF`, `EOF C#`, `"end of stream" csharp`,
`infinite loop`, `hang decompression`, `Unexpected end of input`.
PRs touching `csharp/` (fetched `pull/N/head` and diffed): only #1518 (open,
touches `Decode.cs` only, metadata ISUNCOMPRESSED), #1360 (merged 2025, CI).
Checked #1536, #1539, #1497, #1568, #1575, #1567, #1590, #1471: none touch
`BitReader.cs` / `BrotliInputStream.cs`. No competing PR.

### Test commands

Only the .NET 8 SDK is installable in the cloud sandbox (net9.0 SDK download
host blocked), so tests were run on a copy of `csharp/` retargeted to net8.0
(no source changes). With a .NET 9 SDK, run the CI commands directly:

```bash
cd csharp
dotnet build brotlidec.csproj --configuration Release
dotnet test brotlidec.Tests.csproj
```

Sandbox equivalent (scratch copy, `sed -i 's/net9.0/net8.0/' *.csproj`, then the same two commands).

### Fail-before (fix reverted, new test kept)

```
  Failed TestCopyTo [15 ms]
  Error Message:
   System.ArgumentOutOfRangeException : Offset and length were out of bounds for the array or count is greater than the number of elements from index to the end of the source collection. (Parameter 'count')
  Failed TestReadByteThenRead [33 ms]
  Error Message:
     Expected: 19
  But was:  -1
  Failed TestReadReturnsZeroAtEndOfStream [1 ms]
  Error Message:
     Expected: 0
  But was:  -1
  Failed TestTruncatedUncompressedMetaBlock [3 ms]
  Error Message:
   Input is read in a loop after the end of stream
Failed!  - Failed:     4, Passed:    46, Skipped:     0, Total:    50, Duration: 219 ms - brotlidec.Tests.dll (net8.0)
```

The truncated-input test wraps the input in a guard stream that fails the
test after 16 reads past EOF, so the regression test cannot hang CI. With a
plain `MemoryStream` instead of the guard, the unfixed decoder hangs:
`timeout 60 dotnet test --filter Name=TestTruncatedUncompressedMetaBlock`
exits 124 after 60 s.

### Pass-after

```
Passed!  - Failed:     0, Passed:    50, Skipped:     0, Total:    50, Duration: 158 ms - brotlidec.Tests.dll (net8.0)
```

### PR title (Fix 1)

csharp: use .NET end-of-stream semantics in the decoder

### PR body draft

```
The C# decoder still uses the Java end-of-stream convention (-1) in a few
places, but .NET's Stream.Read returns 0 at EOF.

- BitReader.CopyBytes loops forever on truncated input inside an
  uncompressed meta-block, because the "Unexpected end of input" check only
  matches -1. Fixes #1339.
- BrotliInputStream.Read returns -1 at EOF, which breaks Stream.CopyTo
  (ArgumentOutOfRangeException from Write). Fixes #899.
- BrotliInputStream.Read also returns -1 instead of the byte count when it
  copied bytes buffered by ReadByte but nothing more was decoded, dropping
  those bytes.

CopyBytes now treats a non-positive read as EOF (like Refill and the Java
decoder), Read returns the copied byte count (0 at EOF), and ReadByte maps 0
to -1.

Added EndOfStreamTest.cs covering all three cases. The truncated-input test
uses a guard stream so a regression fails instead of hanging CI. All 4 new
tests fail before the change; dotnet test passes 50/50 after.
```

---

## Fix 2: decoder C89 compatibility on ARMv7 (#1415)

- Branch: `c89-decoder-armv7`
- Commit: `04a85c9baf061946763b4115ed372375e04dfc16`
- Files: `c/dec/decode.c`, `c/common/dictionary.c`, `c/common/static_init.h`,
  `c/dec/static_init.h`, `.github/workflows/build_test.yml` (new CI check = regression test)
- Issue: google/brotli#1415 (open since 2026-01-26, 0 comments, no PR).

### Bug

`CONTRIBUTING.md` says C code must be C89 compatible, and upstream merged
#1444 (Ghostscript's robinwatts, "declare vars before code") for the decoder.
Two regressions remain in the decoder/common code:

1. On ARMv7 / ARMv8-32, `BROTLI_HUFFMAN_CODE_FAST_LOAD` is enabled and
   `BROTLI_HC_MARK_TABLE_FOR_FAST_LOAD(table)` expands to
   `uint32_t __fastload_table = (*table)`. `PreloadSymbol` uses it after the
   `if (safe) { return; }` statement, so `-Werror=declaration-after-statement`
   builds (Ghostscript) fail on ARMv7 only. Fixed by moving the sequence
   into an `if (!safe) { ... }` block (same behavior).
2. C++-style `//` comments in live code: `c/dec/decode.c` (lines 496,
   2066-2071, 2074), `c/common/dictionary.c:58`, and after `#endif` in
   `c/common/static_init.h` / `c/dec/static_init.h` (GCC: "extra tokens at
   end of #endif directive" in C89 mode). Converted to `/* */`. Remaining
   `//` matches in `c/common/platform.h` and `c/dec/state.h` are inside block
   comments and are fine.

Out of scope (recorded, not changed): the encoder (`c/enc`) and CLI are not
C89 clean (mixed declarations in the new Base64 code in
`backward_references_inc.h`, `quality.h`, `metablock.c`, `brotli.c`; already
had `for` loop declarations etc. at v1.2.0), so the check covers only
`c/common` + `c/dec`.

### Competing PR search (all states)

Searched `repo:google/brotli is:pr` for: `1415`, `declaration-after-statement`,
`PreloadSymbol`, `ARMv7`, `armv7 compile`, `BROTLI_HC_MARK_TABLE_FOR_FAST_LOAD`,
`fastload`, `C89`, `ghostscript`, `declaration statement`. Results:
- #1444 (merged 2026-04-14) fixed other decoder C89 issues, not this one.
- #1608 (open, 2026-11-02, "Optimize Brotli decompression hot loops") is a
  large perf rewrite of `decode.c` that removes `PreloadSymbol` entirely; it
  does not mention #1415 or C89. If it lands first this hunk becomes moot;
  the `//` comment / `#endif` fixes and the CI check still apply. Expect a
  textual conflict with #1608.
- Others (#1605, #1607, #1472, #1510, #1463, #1398, #1303, #1157) unrelated.

### Test commands

Reproduce the issue exactly (fails before, passes after):

```bash
arm-linux-gnueabihf-gcc -march=armv7-a -mfloat-abi=hard -mfpu=neon -O2 -Ic/include -Werror=declaration-after-statement -c -o /dev/null c/dec/decode.c
```

The new CI step, run locally for both matrix entries it is enabled on
(`cmake:gcc` CC=gcc, and `cmake:qemu-arm-neon-gcc` CC=arm-linux-gnueabihf-gcc
C_FLAGS="-march=armv7-a -mfloat-abi=hard -mfpu=neon"):

```bash
for src in c/common/*.c c/dec/*.c; do
  ${CC} ${C_FLAGS} -std=c89 -pedantic-errors -Werror \
    -Wdeclaration-after-statement -Ic/include -c "${src}" -o /dev/null
done
```

Full suites (no regressions):

```bash
cmake -B out . && cmake --build out -j4 && (cd out && ctest -j4)
```

```bash
cmake -B out-arm . -DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc -DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ -DCMAKE_C_FLAGS="-march=armv7-a -mfloat-abi=hard -mfpu=neon"
```

```bash
cmake --build out-arm -j4 && (cd out-arm && ctest -j4)
```

(ARM ctest runs the CLI through `qemu-arm` via `BROTLI_WRAPPER`; confirmed
`BROTLI_HUFFMAN_CODE_FAST_LOAD` is active for that build.)

### Fail-before (code fix reverted, CI check kept)

```
### CC=gcc C_FLAGS=
c/common/dictionary.c:58:25: error: C++ style comments are not allowed in ISO C90
FAILED: c/common/dictionary.c
c/dec/../common/static_init.h:56:9: error: extra tokens at end of #endif directive [-Wendif-labels]
c/dec/static_init.h:30:9: error: extra tokens at end of #endif directive [-Wendif-labels]
c/dec/decode.c:496:5: error: C++ style comments are not allowed in ISO C90
FAILED: c/dec/decode.c
FAILED: c/dec/prefix.c
FAILED: c/dec/static_init.c
### CC=arm-linux-gnueabihf-gcc C_FLAGS=-march=armv7-a -mfloat-abi=hard -mfpu=neon
c/common/dictionary.c:58:25: error: C++ style comments are not allowed in ISO C90
FAILED: c/common/dictionary.c
c/dec/../common/static_init.h:56:9: error: extra tokens at end of #endif directive [-Wendif-labels]
c/dec/static_init.h:30:9: error: extra tokens at end of #endif directive [-Wendif-labels]
c/dec/huffman.h:81:47: error: ISO C90 forbids mixed declarations and code [-Wdeclaration-after-statement]
c/dec/decode.c:496:5: error: C++ style comments are not allowed in ISO C90
FAILED: c/dec/decode.c
FAILED: c/dec/prefix.c
FAILED: c/dec/static_init.c
c89check exit=1
```

Issue command before: `c/dec/huffman.h:81:47: error: ISO C90 forbids mixed
declarations and code [-Werror=declaration-after-statement]` (in expansion of
`BROTLI_HC_MARK_TABLE_FOR_FAST_LOAD` at `c/dec/decode.c:446`, function
`PreloadSymbol`).

### Pass-after

```
### CC=gcc C_FLAGS=
### CC=arm-linux-gnueabihf-gcc C_FLAGS=-march=armv7-a -mfloat-abi=hard -mfpu=neon
c89check exit=0
issue-1415 flags: OK
armv8-32 c89: OK                     (arm-linux-gnueabihf-gcc -march=armv8-a ... -std=c89 -pedantic-errors)
clang -std=c89 -pedantic-errors -Werror on c/common + c/dec: OK
host ctest:  100% tests passed, 0 tests failed out of 73
ARMv7 ctest (qemu-arm): 100% tests passed, 0 tests failed out of 73
```

### PR title (Fix 2)

Keep the decoder C89 compatible, including on ARMv7

### PR body draft

```
On ARMv7 / ARMv8-32, BROTLI_HUFFMAN_CODE_FAST_LOAD is enabled and
BROTLI_HC_MARK_TABLE_FOR_FAST_LOAD expands to a variable declaration.
PreloadSymbol uses it after an early return, so builds with
-Werror=declaration-after-statement (Ghostscript) fail on ARMv7. This puts
the fast-load sequence in its own block; behavior is unchanged.

It also replaces the remaining // comments in c/common and c/dec (decode.c,
dictionary.c, and after #endif in both static_init.h headers), which GCC
rejects with -std=c89 -pedantic-errors.

To keep this from regressing, CI now compiles c/common and c/dec with
-std=c89 -pedantic-errors -Werror -Wdeclaration-after-statement on the
cmake:gcc and cmake:qemu-arm-neon-gcc jobs (the second one covers the ARM
fast-load path). The encoder is not covered since it is not C89 clean today.

Tested: the check fails before and passes after with gcc and
arm-linux-gnueabihf-gcc; ctest passes (73/73) on x86-64 and on ARMv7 under
qemu-arm.

Fixes #1415
```

---

## Fix 3: Go cbrotli fails to link against static libraries (#1189)

- Branch: `go-cbrotli-static-link-order`
- Commit: `7aabfed80cf5c5f8aa213dbb2a00d4ddd332f0e0`
- Files: `go/cbrotli/cgo.go`, `.github/workflows/build_test.yml` (new CI step = regression test)
- Issue: google/brotli#1189 (open since 2024-08-15, 6 comments, no PR).
  Possibly the same symptom as #1409 (MXE static mingw, same missing
  symbols), but that report doesn't say how it links, so it isn't claimed.

### Bug

`go/cbrotli/cgo.go` has `#cgo pkg-config: libbrotlicommon libbrotlidec libbrotlienc`
(added by #1185, merged 2024-11-20). pkg-config prints
`-lbrotlicommon -lm -lbrotlidec -lbrotlienc`. With static archives the
linker resolves left to right, so `libbrotlidec.a` / `libbrotlienc.a` can't
find `_kBrotliContextLookupTable`, `_kBrotliPrefixCodeRanges`,
`BrotliGetDictionary`, `BrotliSharedDictionary*`, ... (from libbrotlicommon)
or `log2` (from `-lm`). Any cgo build against static-only brotli (Alpine
`brotli-static`, `-DBUILD_SHARED_LIBS=OFF` installs, `-extldflags=-static`)
fails. Fix: `#cgo pkg-config: libbrotlienc libbrotlidec libbrotlicommon`,
which gives `-lbrotlienc -lbrotlidec -lbrotlicommon -lm`.

The Bazel build (`bazel:go` CI job) doesn't use this directive, and nothing in
CI tested cbrotli through pkg-config, so the new CI step in the `cmake:static`
job installs the static libs (reconfiguring `CMAKE_INSTALL_PREFIX` so the
generated `.pc` files point at that prefix) and runs `go test ./...` in
`go/cbrotli`. It assumes `go` is on PATH (true for GitHub ubuntu-latest
images); maintainers may prefer `actions/setup-go`.

The three branches each start from upstream `d89c4b1` and test-merge cleanly
together (fixes 2 and 3 both edit `build_test.yml`, in different hunks).

### Competing PR search (all states)

Searched `repo:google/brotli is:pr` for: `1189`, `cgo`, `static go`,
`pkg-config order`, `libbrotlicommon`, `static linking`, `1409`, `mingw static`.
Only related hits: #1185 (merged, introduced the directive), #1225 (merged,
dictionary API), #915 (closed, docs). No PR changes the order. `git log` on
`go/cbrotli/cgo.go` shows no later change.

### Test commands

Mirror of the `cmake:static` job plus the new step (from repo root):

```bash
cmake -B out . -DBUILD_SHARED_LIBS=OFF -DCMAKE_C_FLAGS=""
```

```bash
cmake --build out
```

```bash
cmake -B out -DCMAKE_INSTALL_PREFIX="${RUNNER_TEMP}/brotli-static"
```

```bash
cmake --install out
```

```bash
export PKG_CONFIG_PATH="${RUNNER_TEMP}/brotli-static/lib/pkgconfig"
```

```bash
cd go/cbrotli && go test ./...
```

(Run with a fresh `GOCACHE`: an old cgo cache can hide a changed prefix.)
Go 1.24.7, pkgconf 1.8.1, gcc 13.3.

### Fail-before (fix reverted, CI step kept)

```
pkg-config --libs for cgo directive: pkg-config: libbrotlicommon libbrotlidec libbrotlienc
-L$RUNNER_TEMP/brotli-static/lib -lbrotlicommon -lm -lbrotlidec -lbrotlienc
# github.com/google/brotli/go/cbrotli.test
/usr/bin/ld: .../brotli-static/lib/libbrotlidec.a(decode.c.o): in function `DecodeLiteralBlockSwitch':
decode.c:(.text+0x968): undefined reference to `_kBrotliPrefixCodeRanges'
/usr/bin/ld: decode.c:(.text+0xa57): undefined reference to `_kBrotliContextLookupTable'
...
undefined refs: 65   (log2 x25, _kBrotliContextLookupTable x13, _kBrotliPrefixCodeRanges x11,
  BrotliTransformDictionaryWord, BrotliDefaultAllocFunc/FreeFunc, BrotliSharedDictionary{Create,Destroy}Instance,
  BrotliSharedDictionaryAttach, BrotliGetTransforms, BrotliGetDictionary)
FAIL	github.com/google/brotli/go/cbrotli [build failed]
exit=1
```

The issue's own repro (example `main.go` with
`go build -ldflags "-extldflags='-static'"`) also fails before
(`undefined reference to BrotliDefaultAllocFunc`, `BrotliGetDictionary`, ...).

### Pass-after

```
pkg-config --libs for cgo directive: pkg-config: libbrotlienc libbrotlidec libbrotlicommon
-L$RUNNER_TEMP/brotli-static/lib -lbrotlienc -lbrotlidec -lbrotlicommon -lm
ok  	github.com/google/brotli/go/cbrotli	0.464s
```

- Issue repro after: `go build -ldflags "-extldflags='-static'"` succeeds;
  binary is "statically linked" and round-trips (`ok: 38 -> 42 bytes`).
- Shared libs still fine: installed `-DBUILD_SHARED_LIBS=ON` build +
  `go test ./...` → `ok github.com/google/brotli/go/cbrotli 0.481s`.
- `gofmt -l go/cbrotli` lists only the untouched `synth_test.go` (already
  unformatted upstream); `cgo.go` is clean.

### PR title (Fix 3)

cbrotli: list libbrotlicommon last in the cgo pkg-config directive

### PR body draft

```
"#cgo pkg-config: libbrotlicommon libbrotlidec libbrotlienc" makes
pkg-config emit "-lbrotlicommon -lm -lbrotlidec -lbrotlienc". With static
libraries the linker resolves archives left to right, so linking cbrotli
fails with undefined references to _kBrotliContextLookupTable,
_kBrotliPrefixCodeRanges, BrotliGetDictionary, log2, etc. This lists the
dependent libraries first, so pkg-config emits
"-lbrotlienc -lbrotlidec -lbrotlicommon -lm".

The pkg-config path wasn't tested in CI (the Bazel build doesn't use it), so
the cmake:static job now installs the static libraries and runs the cbrotli
tests against them. The new step fails without the cgo.go change and passes
with it. Shared-library builds are unaffected.

Fixes #1189
```
