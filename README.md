# Member Entry: Login and Sign-Up Page

A single-file, responsive authentication page with two stacked cards, **Sign In** and **Create Account**, that shuffle like a deck of cards when you switch between them. Built with plain HTML, CSS and JavaScript, so there is nothing to install.

**Author:** Mthetheleli Siduduzo Ndlovu
Final-year Bachelor of Information and Communication Technology (Internet of Things), Durban University of Technology, Durban, South Africa

---

## Features

- **Two-card interface:** switch between Sign In and Create Account with the nav pills, the in-form links, or by clicking the card behind.
- **Card shuffle animation:** the front card arcs out and the back card moves forward. It is disabled automatically for users who prefer reduced motion.
- **Client-side validation:** inline error messages for empty fields, invalid emails, passwords under 8 characters and mismatched passwords.
- **Show/Hide password** toggle on every password field.
- **Forgot password** helper that checks the email field before showing a confirmation message.
- **Social login buttons** for Google, GitHub, Facebook and LinkedIn, each with its logo.
- **Responsive layout** that adapts to phones (below 480px) and keeps the deck height in step with the card content.
- **Accessibility:** labelled inputs, live-region error messages, `aria-invalid` states, visible keyboard focus, and the hidden card made `inert` so it can't be tabbed into.

## Getting started

1. Save `login.html` anywhere on your computer.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari). No build step or server is required.

> The page loads the **Space Grotesk** and **DM Sans** fonts from Google Fonts, so you need an internet connection to see them. Without one, it falls back to system fonts.

## Project structure

```
login.html   # Markup, styles and script in a single file
README.md    # This file
```

Inside `login.html`:

| Section | What it does |
| --- | --- |
| `<style>` | Design tokens in `:root`, card, form, button and responsive styles |
| `<svg>` sprite | Icons for Google, GitHub, Facebook and LinkedIn, reused with `<use>` |
| `#signinCard` / `#signupCard` | The two authentication cards |
| `<script>` | Card shuffle, password toggles, validation and form handling |

## Customising

### Colours

All colours are CSS variables at the top of the `<style>` block:

| Variable | Value | Used for |
| --- | --- | --- |
| `--desk` / `--desk-mid` | `#061621` / `#0E3B4C` | Page background |
| `--card-front` | `#E4F5F1` | Sign In card |
| `--card-back` | `#FFF3DC` | Create Account card |
| `--accent` | `#0B7F86` | Teal buttons, links and focus rings |
| `--amber` | `#D9831F` | Create Account accents |
| `--ink` | `#08222B` | Main text |

Change a value there and the whole page updates.

### Personal details

Search `login.html` for these and edit them:

- `M.S. Ndlovu`, the brand name in both card headers
- `Mthetheleli Siduduzo Ndlovu`, the profile chip and the sign-up name placeholder
- `Final-year BICT, Internet of Things` and `Durban University of Technology, Durban`, the profile chip text
- `you@example.com`, the email placeholder (swap in your own address if you like)
- The `.foot` paragraph, the copyright line

## Current limitations

This is a front-end design. It does not talk to a server yet.

- Sign In and Create Account only **simulate** success after a short delay and show a confirmation message.
- Forgot password only **displays** a message. No email is sent.
- The Google, GitHub, Facebook and LinkedIn buttons are **visual only**.
- Nothing is stored. "Remember me" has no effect yet.

## Next steps

To turn it into a working login system, you could:

1. Send the form data to a backend (for example PHP and MySQL, or Node.js) from the `submit` handlers in the `<script>`.
2. Hash passwords on the server (for example with `password_hash()` in PHP) and never store them in plain text.
3. Connect the social buttons to each provider's OAuth flow, or use a service such as Firebase Authentication.
4. Add a real password-reset flow that emails a time-limited token.

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari. It uses `inert`, `color-mix()` and CSS `:focus-visible`, so very old browsers may not render it correctly.

## Credits

- Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) and [DM Sans](https://fonts.google.com/specimen/DM+Sans) via Google Fonts
- Brand logos belong to their respective owners and are used here only as sign-in button icons
