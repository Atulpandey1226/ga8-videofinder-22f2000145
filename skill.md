# TDS Video Finder — find the lecture moment for a doubt

DATA URL (call it $DATA): https://cdn.jsdelivr.net/gh/Atulpandey1226/ga8-videofinder-22f2000145@master/

You must find YouTube links (with timestamps) in TDS lecture videos that discuss the topic in the doubt. Work only with bash + curl. Finish with ONLY a JSON reply.

## Step 1: download the transcript corpus (once)

```bash
mkdir -p /tmp/vf
curl -sL https://cdn.jsdelivr.net/gh/Atulpandey1226/ga8-videofinder-22f2000145@master/corpus.tsv.gz | gzip -d > /tmp/vf/c.tsv
wc -l /tmp/vf/c.tsv
```

Each line is: `VIDEO_ID<TAB>START_SECONDS<TAB>TRANSCRIPT_TEXT` (30-second windows).

## Step 2: pick keywords from the doubt

Take 2–5 content words (tools, names, actions) from the doubt. Expand with synonyms when useful:
deploy→deploy,host,cloud; docker→docker,container; git→git,github; rag→retrieval,embedding,index; api→api,endpoint,request; error→error,fails,fix; install→install,setup; "google cloud"→"google cloud",gcp,"cloud run"; excel→excel,sheet,cell; sql→sql,query,table; scrape→scraping,crawl,scrape; llm→llm,"large language model",prompt; secret→secret,key,token,environment.

## Step 3: rank videos by keyword hits

For each keyword K run:

```bash
grep -i -F "$K" /tmp/vf/c.tsv | cut -f1 | sort | uniq -c | sort -nr | head -3
```

The best video is the one with the highest hit count (ideally top for several keywords). Note the top 2–3 candidate video IDs.

## Step 4: get timestamps for a chosen video

```bash
awk -F'\t' -v v=VIDEO_ID '$1==v' /tmp/vf/c.tsv | grep -i -F "$K" | head -5
```

Column 2 is the start second. Print the full matching lines and check the text really discusses the doubt's topic. If a window is only partly on-topic, also look at the neighbouring lines (start ±30, ±60) for the same video and use the start of the on-topic discussion.

## Step 5: reply

Output ONLY this JSON (no other text), best match first, at most 5 links, distinct videos:

```json
{"question": "<the doubt>", "links": ["https://www.youtube.com/watch?v=VIDEO_ID&t=SECONDSs", "https://www.youtube.com/watch?v=OTHER_ID&t=SECONDSs"]}
```

Rules:
- SECONDS is the integer start second from column 2 of the matching corpus line.
- Keep the format exactly `https://www.youtube.com/watch?v=<id>&t=<seconds>s`.
- If a keyword gives no hits, try a shorter stem (first 5 letters) or a synonym from Step 2.
- Prefer the video where the topic is discussed most (highest counts in Step 3), not just mentioned once.
