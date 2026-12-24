# Daily SEO log: pdftowordconverter.in

Numbers come from Google Search Console (Web search, URL-prefix property).
The site moved from a Lovable JavaScript app to the Astro static site on 2026-11-18,
so anything dated before that describes the old site.

## 2026-11-18 (first run, same day as the move)

Search Console performance data ended 2026-11-16, so none of it reflects the new site yet.

| Period | Clicks | Impressions | CTR | Avg position |
| --- | ---: | ---: | ---: | ---: |
| Last 7 days (Nov 10-16) | 0 | 0 | 0% | n/a |
| Previous 7 days (Nov 3-9) | 0 | 3 | 0% | 1.0 |
| Last 28 days (Oct 20-Nov 16) | 0 | 6 | 0% | 1.8 |
| Baseline, 3 months | 2 | 2,440 | 0.1% | 75.2 |

Impressions by period (3-month daily data): Aug 18-31: 1,874. Sep 1-15: 342. Sep 16-30: 102.
Oct 1-15: 117. Oct 16-31: 2. Nov 1-16: 4. The drop came before the move.

Indexing (report last updated 2026-11-13): 55 indexed, 21 not indexed.
- Not found (404): 17, validation started 2026-11-18, 17 pending, 0 failed
- Crawled, currently not indexed: 2
- Page with redirect: 1
- Alternate page with proper canonical tag: 1

Sitemaps: /sitemap-index.xml Success, read 2026-11-18, 58 discovered (the build now lists 62).
/sitemap.xml Success, read 2026-11-18, 71 discovered (now redirects to /sitemap-index.xml).

Live check: all 65 URLs in the 3-month pages report and all 17 reported 404s now return 200 or
redirect to a live page. No new redirects needed.

Changed:
- /add-page-numbers: added FAQ on starting numbering at 100, for "page number 100"
  (position 8.2, 5 impressions over 3 months). Commit 4570395.

Indexing requests:
- Accepted: /add-page-numbers, /crop-pdf
- Quota exceeded on /compress-pdf, so the run stopped there

Still to request: /compress-pdf, /blog/how-to-merge-multiple-pdfs-into-one-file-free-fast,
/blog/how-to-convert-word-to-pdf-free, /exam-form-ready, /pdf-to-word,
/blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-11-21 (blocked: Search Console access lost)

Search Console now says "you don't have access to this property" for https://pdftowordconverter.in/
when signed in as the owner's account. The property list shows only three other properties,
so the pdftowordconverter.in property has been removed from this account or its verification
has lapsed. No performance, indexing, sitemap or 404-validation data could be read, and no
indexing requests were sent.

The live site still serves both google-site-verification meta tags, robots.txt allows everything
and points to /sitemap-index.xml, and all 63 sitemap URLs return 200.

New blog post /blog/convert-bank-statement-pdf-to-excel: 200, title and canonical correct,
all 4 images load. Indexing request still pending.

Changed: nothing on the site (no new Search Console data to act on).

Still to request (unchanged, plus the new post): /blog/convert-bank-statement-pdf-to-excel,
/compress-pdf, /blog/how-to-merge-multiple-pdfs-into-one-file-free-fast,
/blog/how-to-convert-word-to-pdf-free, /exam-form-ready, /pdf-to-word,
/blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-11-22 (blocked again: Search Console access lost)

Search Console still says "you don't have access to this property" for https://pdftowordconverter.in/
when signed in as the owner's account. The property list shows only huntexams.com,
lastbenchcoderz.blogspot.com and www.keertheology.online. No performance, indexing, sitemap or
404-validation data could be read, and no indexing requests were sent.

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page; robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-index.xml lists sitemap-0.xml with 64 URLs; all 64 return 200.
- New post /blog/please-upload-a-valid-pdf-file-error: 200, title and canonical correct, in the
  sitemap, all 3 images load.
- /blog/convert-bank-statement-pdf-to-excel: still 200 with the correct title and canonical.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/please-upload-a-valid-pdf-file-error, /blog/convert-bank-statement-pdf-to-excel,
/compress-pdf, /blog/how-to-merge-multiple-pdfs-into-one-file-free-fast,
/blog/how-to-convert-word-to-pdf-free, /exam-form-ready, /pdf-to-word,
/blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-11-24 (blocked a third time: Search Console access lost)

Search Console still says "you don't have access to this property" when signed in as the owner's
account, for both the URL-prefix property https://pdftowordconverter.in/ and the domain property
pdftowordconverter.in. The page offers "Verify your ownership"; this run did not click it, because
re-verifying is an account change the owner should make. No performance, indexing, sitemap or
404-validation data could be read, and no indexing requests were sent.

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page, so re-verifying with the
  HTML-tag method should work. robots.txt allows everything and points to /sitemap-index.xml.
- /sitemap-index.xml lists 64 URLs; all 64 return 200. An unknown URL returns a real 404.
- /blog/please-upload-a-valid-pdf-file-error: 200, title and canonical correct, 3/3 images load.
- /blog/convert-bank-statement-pdf-to-excel: 200, title and canonical correct, 4/4 images load.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/please-upload-a-valid-pdf-file-error, /blog/convert-bank-statement-pdf-to-excel,
/compress-pdf, /blog/how-to-merge-multiple-pdfs-into-one-file-free-fast,
/blog/how-to-convert-word-to-pdf-free, /exam-form-ready, /pdf-to-word,
/blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-11-27 (blocked a fourth time: Search Console access lost)

Search Console still says "you don't have access to this property" when signed in as the owner's
account, for both the URL-prefix property https://pdftowordconverter.in/ and the domain property
pdftowordconverter.in. No performance, indexing, sitemap or 404-validation data could be read, and
no indexing requests were sent. This run did not click "Verify your ownership".

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page. robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-index.xml lists 65 URLs; all 65 return 200. An unknown URL returns a real 404.
- New post /blog/copy-hindi-text-from-pdf: 200, title and canonical correct, in the sitemap,
  4/4 images load.
- /blog/please-upload-a-valid-pdf-file-error and /blog/convert-bank-statement-pdf-to-excel: still 200.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-02 (blocked: owner's Chrome not reachable)

The Claude in Chrome extension reported no connected browser, so this run could not open Search
Console or check any live page (the shell cannot reach pdftowordconverter.in). No performance,
indexing, sitemap or 404-validation data was read, no live checks ran, and no indexing requests
were sent. The last successful Search Console read was on 2026-11-18; from 2026-11-21 to
2026-11-27 the owner's account had lost access to the property.

Blog posts still waiting for a live check: /blog/self-attest-documents-online (2026-11-28) and
/blog/watermark-id-proof-before-sharing (2026-12-01).

Changed: nothing on the site.

Still to request: /blog/watermark-id-proof-before-sharing, /blog/self-attest-documents-online,
/blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-12 (blocked: Search Console access still lost)

Chrome was reachable this run, but Search Console still says "you don't have access to this
property" when signed in as the owner's account, for both the URL-prefix property
https://pdftowordconverter.in/ and the domain property pdftowordconverter.in. No performance,
indexing, sitemap or 404-validation data could be read, and no indexing requests were sent.
This run did not click "Verify your ownership". The last successful Search Console read was on
2026-11-18. (This log has no entries between 2026-12-02 and today.)

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page. robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-0.xml lists 69 URLs; all 69 return 200. An unknown URL returns a real 404.
- Blog posts that were waiting for a live check all pass (200, correct title and canonical, in the
  sitemap, every article image loads):
  /blog/self-attest-documents-online (3/3), /blog/watermark-id-proof-before-sharing (4/4),
  /blog/convert-pdf-to-editable-ppt (4/4), /blog/rotate-pdf-permanently (3/3).

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/rotate-pdf-permanently, /blog/convert-pdf-to-editable-ppt,
/blog/watermark-id-proof-before-sharing, /blog/self-attest-documents-online,
/blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-16 (blocked: Search Console access still lost)

Chrome was reachable, but Search Console still says "you don't have access to this property" when
signed in as the owner's account, for both the URL-prefix property https://pdftowordconverter.in/
and the domain property pdftowordconverter.in. No performance, indexing, sitemap or
404-validation data could be read, and no indexing requests were sent. This run did not click
"Verify your ownership". The last successful Search Console read was on 2026-11-18 (access has
now been lost for about 4 weeks).

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page. robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-0.xml lists 71 URLs; all 71 return 200. An unknown URL returns a real 404.
- New posts pass (200, correct title and canonical, in the sitemap, every article image loads):
  /blog/crop-aadhaar-card-from-pdf (4/4), /blog/excel-to-pdf-fit-to-page (4/4).

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/excel-to-pdf-fit-to-page, /blog/crop-aadhaar-card-from-pdf,
/blog/rotate-pdf-permanently, /blog/convert-pdf-to-editable-ppt,
/blog/watermark-id-proof-before-sharing, /blog/self-attest-documents-online,
/blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-19 (blocked: Search Console access still lost)

Chrome was reachable, but Search Console still says "you don't have access to this property" when
signed in as the owner's account, for both the URL-prefix property https://pdftowordconverter.in/
and the domain property pdftowordconverter.in. The Search Console home page for that account now
lists no properties at all. No performance, indexing, sitemap or 404-validation data could be read,
and no indexing requests were sent. This run did not click "Verify your ownership". The last
successful Search Console read was on 2026-11-18 (access lost for about 4 weeks).

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page. robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-0.xml lists 71 URLs; all 71 return 200. An unknown URL returns a real 404.
- No new blog post since 2026-12-16, so no new live check was needed.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/excel-to-pdf-fit-to-page, /blog/crop-aadhaar-card-from-pdf,
/blog/rotate-pdf-permanently, /blog/convert-pdf-to-editable-ppt,
/blog/watermark-id-proof-before-sharing, /blog/self-attest-documents-online,
/blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-20 (blocked: Search Console access still lost, then Chrome disconnected)

Chrome was reachable at the start of the run. Opening the Sitemaps page of the URL-prefix property
https://pdftowordconverter.in/ redirected to Search Console's "not-verified" page, so access is still
lost for the owner's account. Chrome then stopped responding and stayed disconnected after two
retries (about 2 minutes), so the domain property, the site-wide live checks and the tab clean-up
could not be done. No performance, indexing, sitemap or 404-validation data could be read, and no
indexing requests were sent. The last successful Search Console read was on 2026-11-18 (access
lost for about 4.5 weeks).

Live checks (from Chrome, before it disconnected):
- New post /blog/photo-with-name-and-date-for-exam-form passes: 200, correct title and canonical,
  in /sitemap-0.xml, 3/3 article images load.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/photo-with-name-and-date-for-exam-form, /blog/excel-to-pdf-fit-to-page,
/blog/crop-aadhaar-card-from-pdf, /blog/rotate-pdf-permanently, /blog/convert-pdf-to-editable-ppt,
/blog/watermark-id-proof-before-sharing, /blog/self-attest-documents-online,
/blog/copy-hindi-text-from-pdf, /blog/please-upload-a-valid-pdf-file-error,
/blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-23 (blocked: Search Console access still lost)

Chrome was reachable, but Search Console still says "you don't have access to this property" when
signed in as the owner's account, for both the URL-prefix property https://pdftowordconverter.in/
and the domain property pdftowordconverter.in. No performance, indexing, sitemap or
404-validation data could be read, and no indexing requests were sent. This run did not click
"Verify your ownership". The last successful Search Console read was on 2026-11-18 (access lost
for about 5 weeks).

Live checks (from Chrome):
- Both google-site-verification meta tags are still on the home page. robots.txt allows everything
  and points to /sitemap-index.xml.
- /sitemap-0.xml lists 73 URLs; all 73 return 200. An unknown URL returns a real 404.
- New post /blog/increase-photo-size-in-kb passes: 200, correct title and canonical, in
  /sitemap-0.xml, 3/3 article images load.

Changed: nothing on the site (no Search Console data to act on).

Still to request: /blog/increase-photo-size-in-kb, /blog/photo-with-name-and-date-for-exam-form,
/blog/excel-to-pdf-fit-to-page, /blog/crop-aadhaar-card-from-pdf, /blog/rotate-pdf-permanently,
/blog/convert-pdf-to-editable-ppt, /blog/watermark-id-proof-before-sharing,
/blog/self-attest-documents-online, /blog/copy-hindi-text-from-pdf,
/blog/please-upload-a-valid-pdf-file-error, /blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export

## 2026-12-24 (blocked: Chrome unreachable)

Chrome on the owner's computer could not be reached (no connected browsers, still none after a retry
about a minute later), so Search Console and the live site could not be checked. No performance,
indexing, sitemap or 404-validation data could be read, and no indexing requests were sent. Search
Console access had also been lost on every run since 2026-11-18 (last check 2026-12-23).

No new blog post since 2026-12-22, and every post in seo/blog-log.md has already passed its live
image check; only the indexing requests are still pending.

Changed: nothing on the site.

Still to request: /blog/increase-photo-size-in-kb, /blog/photo-with-name-and-date-for-exam-form,
/blog/excel-to-pdf-fit-to-page, /blog/crop-aadhaar-card-from-pdf, /blog/rotate-pdf-permanently,
/blog/convert-pdf-to-editable-ppt, /blog/watermark-id-proof-before-sharing,
/blog/self-attest-documents-online, /blog/copy-hindi-text-from-pdf,
/blog/please-upload-a-valid-pdf-file-error, /blog/convert-bank-statement-pdf-to-excel, /compress-pdf,
/blog/how-to-merge-multiple-pdfs-into-one-file-free-fast, /blog/how-to-convert-word-to-pdf-free,
/exam-form-ready, /pdf-to-word, /blog/best-page-size-and-margin-settings-for-pdf-export
