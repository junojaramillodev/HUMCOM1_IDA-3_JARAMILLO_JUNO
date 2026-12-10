# Design Notes: COSMOS
## 1. Target audience
Students aged 12 to 18 and beginners curious about space. Many use phones with limited mobile data and need short, plain explanations.
## 2. Persuasive goal
I want visitors to learn one new thing about space each visit by starting with the Solar System and moving page by page.
Elements: a short line on Home about what you'll get, buttons that tell you what to do, tips near the bottom of pages, and "How to explore" steps.
## 3. Accessibility self-check (POUR)
- Perceivable (all pages): the purple #9B5DE5 text was hard to read on dark blue cards. I changed it to #B388F0.
- Operable (video pages): videos started and looped on their own. I removed autoplay and loop so the visitor controls them.
- Understandable (contact form): fields did not explain what to enter. I added a hint under typed fields and an error style.
- Robust (all pages): a JavaScript login gate redirected every page to Login. I removed it so pages open without JavaScript.
## 4. Design trade-offs
- Videos stream from Wikimedia Commons: this keeps the repository small, but they need an internet connection.
- No login or accounts: visitors reach content faster and share no password, but nothing can be personalised.
## 5. Ethical consideration
The site collects and stores no data, uses no pressure tactics, and credits its sources. The form only opens the visitor's email app.
## 6. Credits
- Facts: NASA Solar System Exploration, https://science.nasa.gov/solar-system/
- Chart data: NASA Planetary Fact Sheet, https://nssdc.gsfc.nasa.gov/planetary/factsheet/
- Photos and videos: NASA, ESA, EHT and simpleshow foundation via Wikimedia Commons (credited under each item)
- Local images: NASA/JPL-Caltech, NASA/ESA/Hubble, NASA/Rocket Lab. Sun and planets illustration: NASA/JPL, PIA11800, https://science.nasa.gov/photojournal/our-solar-system-features-eight-planets/
- Audio: my own script, read by the eSpeak text-to-speech program
- Fonts: Orbitron and Montserrat, Google Fonts