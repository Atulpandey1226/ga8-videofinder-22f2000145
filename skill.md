# TDS Video Finder — find the lecture moment for a doubt

You must reply with YouTube links (with timestamps) to TDS lectures
that discuss the topic in the doubt. Use the search endpoint first —
it does the ranking for you.

## Step 1: search

```bash
curl -s "%%ORIGIN%%/search?q=<the doubt, URL-encoded>"
```

Example:

```bash
curl -s "%%ORIGIN%%/search?q=deploy%20app%20to%20google%20cloud"
```

The response is JSON: `links` (best first, up to 5) and `matches`
(the transcript snippets they came from, with video id and start second).

## Step 2: reply

Reply with **only** this JSON, copying the `links` from the search
response exactly (best first, keep their order):

```json
{"question": "<the doubt>", "links": ["https://www.youtube.com/watch?v=VIDEO_ID&t=SECONDSs"]}
```

Quickly check the `matches` text really discusses the doubt's topic.
If the top links are irrelevant, use the next matches from the same
response instead. At most 5 links, distinct videos.

## Fallback (only if search fails)

```bash
curl -sL %%ORIGIN%%/corpus | gzip -d > /tmp/c.tsv
grep -i -F "KEYWORD" /tmp/c.tsv | cut -f1 | sort | uniq -c | sort -nr | head -3
awk -F'\t' -v v=VIDEO_ID '$1==v' /tmp/c.tsv | grep -i -F "KEYWORD" | head -5
```

Each corpus line is `VIDEO_ID<TAB>START_SECONDS<TAB>TEXT`. Pick
keywords (tools/names) from the doubt, expand synonyms
(deploy→host,cloud; docker→container; rag→retrieval,embedding).
Build links as `https://www.youtube.com/watch?v=<id>&t=<start>s`.
