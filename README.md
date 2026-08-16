# Askpile

**Turn your comments into answers.**

Askpile pulls the real comments off a YouTube video, clusters the questions
that keep coming up in different words, and turns them into a set of
reusable FAQ cards — each with a suggested answer, a frequency count, and a
private note field for the creator's own reference.

## What it does

1. Paste a YouTube video link (or paste comments in manually)
2. Askpile fetches the real top comments via the YouTube Data API
3. An LLM clusters differently-worded repeats into single, clean questions
4. Each question becomes a card: how many times it was asked, example
   phrasings from real comments, an editable suggested answer, and a
   private note field
5. Track each question's status (unanswered → drafting → answered), export
   everything to CSV, or auto-draft a pinned comment from your top questions

## Tech stack

Plain HTML, CSS, and JavaScript — no build step, no backend. Calls the
YouTube Data API v3 to fetch comments and the Anthropic API to cluster
them into FAQs.

## Run it

Open `index.html` in a browser, or serve it locally:
```
python3 -m http.server 8000
```
You'll need an Anthropic API key ([console.anthropic.com](https://console.anthropic.com/settings/keys)) and, optionally, a YouTube Data API key ([console.cloud.google.com](https://console.cloud.google.com/apis/library/youtube.googleapis.com)) — both entered directly in the app.

