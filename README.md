# Love & Beyond — bilingual starter website

A no-cost, front-end prototype in English and Hindi. It uses plain HTML, CSS and JavaScript, so there is no build step and no paid software dependency.

## What's included

- English / हिंदी language switch (saved in this browser)
- 18+ confirmation screen
- Homepage and five story categories
- Story search, category filters and reading view
- Starter sample stories in English and Hindi
- Admin story-entry screen (local browser storage only)
- Group-room chat preview (messages are not delivered to other people)
- Responsive layout for desktop and mobile

## Run it on your Mac

### Easiest method
1. Download and unzip `love-and-beyond-bilingual.zip`.
2. Open the `love-and-beyond-bilingual` folder.
3. Double-click `index.html`.
4. Choose English or हिंदी from the language menu.

### Optional: run through a local web server
1. Open the **Terminal** app on your Mac.
2. Type `cd ` (include a space after `cd`).
3. Drag the unzipped project folder into the Terminal window and press Enter.
4. Type `python3 -m http.server 8000` and press Enter.
5. Open `http://localhost:8000` in your browser.
6. To stop the server, return to Terminal and press `Control + C`.

## Important limitations — read before publishing

This is a **front-end prototype**, not a production-ready adult community platform.

- The 18+ screen is a self-confirmation only. It is not reliable age verification.
- Admin tools are not protected by real authentication. The admin page is intentionally labelled as a prototype.
- Stories created in the Admin page are stored only in the current browser using `localStorage`; they are not uploaded to a server.
- Group chat is a local preview. It does not send messages to other members.
- Private one-to-one messaging, member accounts, server database, moderation workflows and production security are not yet implemented.
- Do not enter sensitive personal information or use real member data in this prototype.
- Before public launch, review applicable Indian laws, privacy and age-assurance requirements, and the chosen hosting provider's current content policies. The prototype is not legal advice.

## Next development phase

The next phase should add a real backend with secure authentication, database permissions that enforce admin-only publishing, privacy controls, reporting/blocking, and moderated real-time chat. Hosting should be selected only after checking that the provider permits the site's intended content. Do not assume a free hosting plan permits explicit adult content.
