---
title: "Moonleaf — Web Novel Library & Reader"
code: "ML-01"
stack: ["Flutter", "Dart", "Android WebView", "EPUB 3", "Python", "Kokoro TTS", "GitHub Actions"]
summary: "A free Android app that **downloads web novels and builds them into EPUB 3 books on the phone**, then reads them in a built-in reader modeled on KOReader. Paste a novel's page or any chapter link and it finds the book and fetches it from chapter 1, from **ten sources** including Royal Road, Scribble Hub, FanFiction.net and AO3. Sites behind a Cloudflare human check load in a **hidden WebView**, which surfaces the check only when it won't pass on its own and then downloads at a gentle one page every 1.5 seconds. The library follows Mihon's layout with Plan to read, Reading and Completed shelves, and the reader covers paginated or scrolling view, seven page themes including E-ink, highlights with notes, full-text search and reading statistics. **Read Aloud** speaks a book with an offline AI voice, following each sentence with the screen on or off; a held word shows its definition offline; and signed updates install from inside the app. A companion Python service renders **full-cast audiobooks** on a self-hosted GPU, with a local model working out who is speaking, as EPUBs the app plays in sync with the text. **No account, ads or tracking**: the library and progress stay on the device, and every app change merged publishes a signed, checksummed APK through GitHub Actions."
github: "https://github.com/noddle-Cake/Moonleaf"
demo: "https://moonleaf.cjservin.com"
tagline: "Turns web novels into **EPUBs on your phone** and reads them in a **KOReader-style reader**, with **no account and no tracking**."
highlight:
  value: "EPUB"
  label: "built on the phone from ten novel sites"
featured: true
order: 6
---
