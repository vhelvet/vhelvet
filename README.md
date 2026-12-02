<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Angel Vhea Melindo — Software Developer · Full-Stack Web · Applied Machine Learning" src="assets/banner-light.svg" width="100%">
</picture>

<br>

I'm a software developer in the Philippines with a background in Computer Science. I build web applications end to end:
REST APIs in Django, FastAPI, Flask and Express, Vue front ends and browser extensions that use them, and the data and machine-learning pieces in
between. Recent work includes **aiPHeed**, a food-insecurity forecasting system for CALABARZON, and **VeriFeed**, which checks
Facebook videos for deepfakes from inside the feed.

I like work where correctness can be checked: clear API contracts, permissions enforced on the server, tests that
cover the rules, and READMEs that let someone else run the project. I'm looking for an entry-level role in software
engineering, full-stack development or QA automation.

<br>

## Featured work

### [aiPHeed: Food-Insecurity Risk Forecasting](https://github.com/gwenndestura/aiPHeed)
Forecasts, one to four quarters ahead, the chance that household food insecurity will be high in each of the five
CALABARZON provinces, and explains why. A LightGBM model with SHAP explanations is served by a FastAPI backend to a
React + TypeScript map dashboard with province and municipal detail, charts, news evidence and PDF reports. In
chronological back-tests it was right about 80% of the time one to three quarters ahead, against 62.5% for reusing
the latest survey. Team project; I'm the main contributor (most of the commits), working mainly on the forecasting
model, its evaluation and the backend API.

`Python` `LightGBM` `SHAP` `scikit-learn` `pandas` `FastAPI` `SQLAlchemy` `React` `TypeScript` `Leaflet`

### [VeriFeed: Deepfake Detection for Facebook Videos](https://github.com/vhelvet/verifeed)
Chrome extension, Flask detection API, Vue website and Django REST API, all in one repository, for spotting
face-swap deepfakes in the Facebook feed. The extension captures frames from
videos as they appear while you scroll. The API crops faces and classifies the sequence with a ResNeXt-50 + bidirectional
LSTM model, and the verdict comes back to the post with a plain-language explanation. The API uses API-key → JWT
authentication, rate limiting and input validation. Team capstone; I worked on the extension's UI and content-script
logic and on the website's [REST API](https://github.com/vhelvet/verifeed/tree/main/backend/web-api).
[Demo video](https://github.com/vhelvet/verifeed/blob/main/frontend/public/VeriFeed%20Demo.mp4)

`Python` `PyTorch` `OpenCV` `Flask` `JWT` `JavaScript` `Chrome Extension MV3` `Vue 3` `Django REST Framework`

### [Bean There](https://github.com/vhelvet/bean-there)
Full-stack café discovery app for Dasmariñas, Cavite: a Vue 3 web app on a Django REST API. The API handles accounts with Philippine phone validation and
password reset, café search with an “open at 9 PM” filter that handles cafés closing at midnight, star reviews that keep
each café's average rating up to date, and favorites. Reviews can only be changed by their author, and cafés only by staff.
Covered by 14 automated API tests.

`Vue 3` `Vite` `Pinia` `Tailwind CSS` `Python` `Django REST Framework` `MySQL`

### [Automata Theory Simulator](https://github.com/carloooseee/automata-theory)
Interactive Vue web app for an automata theory course that simulates DFAs, PDAs and context-free grammars on input
strings and draws each machine as it runs. Class project with four teammates. I built the DFA simulator's run controls:
next-step, step and auto-play modes, empty-string input, and a live display of the computation state.

`Vue 3` `Vite` `JavaScript`

### Mobilizer *(private repository; walkthrough available on request)*
Full-stack records system for a church network: members and discipleship progress, training batches and attendance,
event registrations, tuition payments and monthly reports. Every write goes through server-side validation and
permission checks inside a single SQLite transaction, and other open sessions update live over server-sent events.
Sign-in supports passkeys (WebAuthn), TOTP two-step verification, recovery codes and an audit log. Built with an AI
pair programmer and covered by 34 API tests plus Playwright browser tests.

`Node.js` `Express` `SQLite` `React` `WebAuthn` `Playwright`

<br>

## Tools I work with

- **Languages** — Python · JavaScript · SQL · HTML/CSS
- **Backend** — Django · Django REST Framework · FastAPI · Flask · Node.js / Express · SQLAlchemy · JWT & token auth
- **Frontend** — Vue 3 · React · TypeScript · Vite · Pinia · Tailwind CSS · Chrome Extension MV3
- **Data & ML** — LightGBM · SHAP · scikit-learn · pandas · PyTorch · OpenCV
- **Databases** — MySQL · SQLite
- **Testing & tooling** — Django/DRF test client · Node test runner · Playwright · Git · GitHub Actions

<br>

## Focus areas

- **API design and security:** authentication flows, server-side permission rules, rate limiting, keeping secrets out of code
- **Test automation:** API tests that pin down business rules, browser tests for user flows, CI on every push
- **Applied ML in products:** honest model evaluation, then serving the model through an API and a UI that explains its output

<br>

## Contact

[LinkedIn](https://www.linkedin.com/in/angelvheamelindo/) · [GitHub](https://github.com/vhelvet)
