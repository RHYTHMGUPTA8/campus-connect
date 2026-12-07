# CampusConnect

Single-file campus event platform (HTML + CSS + JavaScript, no build step).

Run: open `index.html` in a browser (needs internet once for Google Fonts; falls back to system fonts offline).

Demo logins (use the Login button): Student, Organizer, Administrator.
Data is stored in the browser (localStorage) and re-seeded daily.

The assistant chatbot logic lives in the `bot()` function - replace it with a Gemini API call later.
