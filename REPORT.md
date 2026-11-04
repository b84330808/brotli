# brotli contribution report

- Upstream: https://github.com/google/brotli (default branch `master`)
- Fork: https://github.com/b84330808/brotli
- Upstream base for all branches: `d89c4b1` ("Synchronize BrotliInputStream operations on a mutex like other wrapper/dec classes.")
- Commit author on every fix: `b84330808 <b84330808@gmail.com>`, no AI / Co-Authored-By trailer.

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

### PR title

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
