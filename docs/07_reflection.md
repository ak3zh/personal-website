# Reflection (400-600 words)

## From first prompt to launch

My first prompt was not a request for code. It was a list of facts about my studies, given in reply to questions about the brief. Because of that, the first version already had the right content in three languages, and most later work went into how the site behaves rather than what it says. That order was useful: requirements, the content inventory and the privacy decisions came before the code, so when the design changed three times the facts did not.

The first version was a plain light page. In the second iteration I asked for a look inspired by the Cruip landing page template. Because the template is GPL-3.0, only its look was recreated, in original CSS, with credit. In the third iteration I looked at the site in my own browser and asked for what was missing: smooth transitions between pages, cards in a grid, a soft glow that follows the mouse, an own 404 page and a calmer header. Deployment added server rules for HTTPS and security headers, and `hreflang` links that could only be written once the public address was known. At the end the repository was reorganised into the structure of the course template, and the pages got the markers the checking script needs.

The most instructive problem was the header that jumped on every page change. It had four causes: the page was first drawn in English, the language button and the menu highlight animated into place, a saved dark theme was applied late, and pages with and without a scrollbar had different widths. While fixing it, an earlier change had also hidden the cursor glow, and the existing test still passed because it only checked CSS values. After that I preferred tests that check what the user actually sees: the glow test now compares screen pixels, and the header test fails if anything in the header animates when a page opens.

## What I verified

The automated suite has 27 tests; in the last local run 26 passed, and the public-URL run and the WebKit run are marked as not run instead of passed. Mutation checks, where a copy of the site was broken on purpose, confirmed that the matching tests fail. On the public URL I checked the HTTPS redirect, security headers, the 404 page, all pages in three languages, Kazakh letters, unreachable repository files, no injected content and the checker markers. A colleague completed all four tasks of the user test in Safari without help. The agent code review gave five findings: three accepted, one corrected and one rejected, because a contact form and analytics would collect personal data that the site promises not to collect.

## Remaining limitations

Safari was tested only by hand, not automatically. The automated run against the public address could not get past the host's browser check, so those checks were done in a browser. The Kazakh and Russian texts depend on JavaScript; without it the site is readable in English only. The texts have not been read by a second native speaker, and the review was done by the same assistant that wrote the code, so it was not independent.

## Next improvement

I would generate separate pages for each language at build time, for example `/kk/about.html`. The generator already holds all texts, so this is a small change that would remove the dependence on JavaScript and give each language its own address for search engines. After that I would run the suite in WebKit, the engine of Safari, and ask a second native speaker to read the Kazakh text.
