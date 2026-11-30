---
id: 6
date: 2026-11-29
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-opus-5-5
stage: debugging
---
# Exchange 6. Language links, debugging a failing test, release

## Prompt summary

Finish review finding R-04 (`hreflang` links), debug the test that failed after it, upload the pages and create the first release.

## Exact prompt

Sent with the plan from the end of exchange 5 attached (add `hreflang` and upload again, tag v1.0, update the documents, build the submission files):

> сделай

## Complete response

**Assistant's work in this exchange (tool actions, in order):**

1. Added `hreflang` links to `build.js`: for every content page, `kk`, `ru`, `en` and `x-default` with absolute `https://ak3zh.freedev.app/…` addresses; none on the error page. A `canonical` link was tried and removed, because a canonical pointing to the plain address would contradict the language alternates.
2. **Debugging:** the test suite then failed T-13 ("no external resources"), because the new absolute links looked like external resources. The links are not loaded by the browser, so the check was changed to ignore `rel="alternate"` links, and a new test T-26 was added that checks the four links on every page and none on the error page.
3. Mutation check for T-26: one link was deleted from a copy of a page; T-26 failed as expected; the page was restored. Final local run: 25 passed, 0 failed, 3 not run.
4. Uploaded the five changed pages to InfinityFree. The first attempt ("Upload and extract") left the File Manager page frozen and nothing was replaced; the File Manager was reopened from the InfinityFree client area and the files were uploaded with "Upload files". The public pages were then checked: four `hreflang` links each.
5. Checked that repository files are not reachable on the host (404), that folders give 403 without a file list, and that all security headers are sent; opened the Smart Campus demo, its code and my GitHub profile from the public site.
6. Updated the requirements, design, testing, security, code review and AI log documents and `README.md` (results T-32 to T-38, finding R-04 closed, AC-23, iteration 4 done) and uploaded them to GitHub in six commits (plus one for `docs/04` afterwards); checked that all 45 files on GitHub match the local copy.
7. Created the GitHub release `v1.0` on commit `b009bce`, then committed one more correction of `docs/03_design.md`.
8. Prepared `01_Report.pdf`, this file, `04_Demo.txt` and `05_presentation.pptx`.

The assistant's closing message reported these results and listed what is still left for me: the manual tests T-28 to T-31 in docs/04_testing.md.

**Note on completeness.** The visible text of the assistant's closing message in this exchange was not kept word for word (the conversation was compacted afterwards). It reported the results above and listed what was still left for me: the manual tests in `docs/04_testing.md`. The tool actions above are complete and in order.

## Output used

The final site, the release and the submission files.

## Problems found

The T-13 failure (fixed as described) and the frozen File Manager upload (repeated another way).

## Changes made

`build.js` writes four `hreflang` links per page; T-13 ignores `rel="alternate"` links; new test T-26; pages uploaded to the host; documents updated; first release `v1.0` on `b009bce` (replaced on 30 November 2026, see `ai/exchange-07.md`).

## Verification sources

Test run 25 passed, 0 failed; mutation check (one link deleted, T-26 failed); T-38 on the public site.

## My evaluation

The failing test was useful: it showed that the security check really looks at every link, and the fix kept the check strict for everything the browser actually loads.
