# Askpile

**Turn your comments into answers.**

Askpile pulls the real comments off a YouTube video, clusters the questions
that keep coming up in different words, and turns them into a set of
reusable FAQ cards — each with a suggested answer, a frequency count, and a
private note field for the creator's own reference. Built for the Social
Media Automation Hackathon.

## The problem

Creators answer the same handful of questions over and over across
hundreds of comments, phrased a dozen different ways ("is this good for
beginners?" / "would this work for a total newbie?"). There's no easy way
to see which questions are actually worth answering once, publicly, in a
pinned comment — so the same reply gets retyped forever, and the audience's
most common questions never get a clean, findable answer.

## What it does

1. Paste a YouTube video link (or paste comments manually)
2. Askpile fetches the real top comments via the YouTube Data API
3. An LLM clusters differently-worded repeats into single, clean questions
4. Each question becomes a card: how many times it was asked, example
   phrasings pulled from real comments, an editable suggested answer, and a
   private note field for the creator
5. Track progress per question (unanswered → drafting → answered), export
   everything to CSV, or auto-draft a pinned comment from your top questions

## Features

- **Real YouTube comment fetching** — via the official YouTube Data API v3, handles `youtube.com/watch`, `youtu.be/`, and `/shorts/` links
- **AI question clustering** — groups differently-worded duplicates into one clean FAQ using the Anthropic API
- **Frequency badges** — surfaces which questions are actually worth answering first
- **Editable suggested answers** — AI drafts a reply, fully editable inline
- **Private note field per question** — separate from the public answer, for the creator's own reference
- **Status tracking** — cycle each question through unanswered → drafting → answered
- **Auto-drafted pinned comment** — combines your top questions and answers into one ready-to-post comment
- **Search, sort, and CSV export**
- **Manual-paste fallback** — works without a YouTube API key or video link, using pasted comment text directly

## Tech stack

Plain HTML, CSS, and vanilla JavaScript — no build step, no framework, no
backend. Two external APIs are called directly from the browser:

- **YouTube Data API v3** (`commentThreads.list`) — fetches real comments
- **Anthropic API** (`/v1/messages`) — clusters comments into FAQs and drafts answers

## How to run it

This is a single static HTML file. No installation or build step required.

1. Clone or download this repo
2. Open `index.html` in any modern browser — either by double-clicking it,
   or by serving it locally for the most reliable behavior:
   ```
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000` in your browser
3. You'll need two free API keys, entered directly in the app's UI (never
   stored, never sent anywhere except the API they belong to):
   - **Anthropic API key** — from [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys), powers the FAQ clustering
   - **YouTube Data API key** — from [console.cloud.google.com](https://console.cloud.google.com/apis/library/youtube.googleapis.com), needed only if you want to fetch real comments (skip this and use the "Paste comments manually" tab if you'd rather not set one up)

## Known limitations

- Comment fetching is capped at ~100 top comments per video (YouTube API
  pagination isn't implemented, to keep the scope tight for the time limit)
- FAQ clustering is capped at ~90 comments per analysis run for response
  reliability
- No backend means both API keys live in the browser tab only — fine for a
  demo or personal use, not intended for production/shared deployment as-is

## Team

| Name | Role |
|---|---|
| _add your name_ | _what you built_ |
| _add your name_ | _what you built_ |

## Judging criteria alignment

- **Functionality** — every feature above is a real, working call to a
  real API, not mocked data
- **Real-world usefulness** — directly saves creators from retyping the
  same answers, and turns a comment section into a structured resource
- **Creativity** — reframes comment moderation as an FAQ-building workflow,
  rather than the more common sentiment/spam filtering approach
- **Technical execution** — no framework overhead for a single-page tool;
  API keys are handled client-side only, with clear fallbacks if either
  external API is unavailable
