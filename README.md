# Grocery budget

One static page for keeping a grocery trip within budget. Tap **Start listening** once, then say items: "3 yogurts at 1.25", "2.3 pounds of chicken at 4.99 a pound", "4 avocados at 2 for 5 dollars". It does the math and says what is left.

- No build step, no server. Everything is in `index.html`.
- Budget and cart are saved in the browser's local storage only.
- Voice uses the browser's Web Speech API. On iPhone, use Safari with Dictation turned on.
