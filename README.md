# Annapoorna

**Live demo:** https://anirudhkaplish.github.io/Annapoorna/

Annapoorna is a food waste management website. It is designed to connect hotels, restaurants and event organisers that have surplus food with NGOs that can hand it out.

[Re-Dish](https://github.com/AnirudhKaplish/Re-Dish) is its Next.js rebuild.

> **Note:** this is a front-end prototype with no backend. The sign-up, sign-in and contact forms are layouts only, and nothing you enter is saved.

## Roles

Choose a role on the Profile page:

| Role | Page | What is there |
|---|---|---|
| **Donor** | `donor.html` | Sign-up and sign-in forms |
| **NGO** | `ngo.html` | Sign-up and sign-in forms |
| **Admin** | `admin.html` | Sign-up form |

## Pages

| Page | What it does |
|---|---|
| `index.html` | Sends you to the home page |
| `home.html` | Introduces the idea, with links to learn more or donate |
| `donate.html` | Builds a list of food to donate: name, veg or non-veg, raw, cooked or packet food, and quantity |
| `about.html` | The mission, the team and a map |
| `contact.html` | Contact form, FAQs and a chatbot |
| `profile.html` | Role selection |

The chatbot matches what you type against the prompts in `constants.js` and reads its reply aloud with the browser's speech synthesis.

## Tech stack

Plain HTML, CSS and JavaScript, with no framework and no build step. GitHub Actions publishes it to GitHub Pages.

## Run it locally

```bash
git clone https://github.com/AnirudhKaplish/Annapoorna.git
cd Annapoorna
```

Then open `index.html` in a browser.

## License

[MIT](LICENSE)
