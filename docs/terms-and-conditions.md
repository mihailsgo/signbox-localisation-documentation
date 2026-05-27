# Terms & Conditions and Privacy

This document answers the common client question directly:

> *"How do we change the Terms & Conditions text in the External Portal — is it
> part of the standard translation?"*

**Short answer: no, it is not part of the standard translation.** The Terms &
Conditions (and the Privacy Policy) are **standalone HTML pages**, separate from
both the portal `translation.json` files and the Keycloak message files. You edit
the HTML directly.

> **Scope: External portal only.** These pages belong to the External portal's
> login (Keycloak) layer. The Internal portal uses a plain Keycloak with no custom
> theme in this repository, so it has no Terms/Privacy pages to edit here.

## Where it lives

```
roles/docker_compose_ext_portal_keycloak/templates/terms.html.j2      ← Terms of Service page
roles/docker_compose_ext_portal_keycloak/templates/privacy.html.j2    ← Privacy Policy page
```

Both are served by the **login (Keycloak)** layer, not by the portal application.

## How it is wired up

There are two separate pieces — don't confuse them:

1. **The footer link label** — the word **"Terms"** (and **"Privacy"**) shown in
   the login-page footer comes from the Keycloak message files:

   ```properties
   footer.terms=Terms
   footer.privacy=Privacy
   ```

   See [Login screen texts](login-screen-texts.md). Change this to rename the
   link (e.g. `footer.terms=Terms of Use`).

2. **The page content** — when the user clicks that link, the standalone
   `terms.html` (or `privacy.html`) page opens. **This is the file you edit to
   change the actual legal text.**

So: the *link* is a translatable label in the message files; the *document* is a
fixed HTML page.

## What's in the file today

`terms.html.j2` currently contains **placeholder** content — a generic TrustLynx
"Terms of Service" sample with sections like *Acceptance of Terms*, *User
Responsibilities*, *Privacy Policy*, *Modifications* and *Contact Us*, and a
`support@trustlynx.com` contact address. (The page title even reads
`Terms of Service1`, which is clearly placeholder text.) `privacy.html.j2` is a
similar placeholder Privacy Policy.

**Treat the current text as a template to be replaced with the client's own,
legally-approved wording.**

## How to change the Terms & Conditions

1. Open `roles/docker_compose_ext_portal_keycloak/templates/terms.html.j2`.
2. Replace the content inside `<body>` with your approved text. It is ordinary
   HTML — keep the `<!DOCTYPE html> … </html>` structure and the existing
   `<style>` block (or adjust the styling to taste), and edit the page `<title>`,
   the `<h1>` heading, and the paragraphs.
3. Do the same in `privacy.html.j2` for the Privacy Policy.
4. Deploy — see [Applying your changes](applying-changes.md). On deploy these are
   rendered to the host (`terms.html`, `privacy.html`) and the Keycloak container
   is restarted.

Minimal skeleton to start from:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Terms of Service</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        h1 { text-align: center; }
        .content { max-width: 800px; margin: auto; line-height: 1.6; }
    </style>
</head>
<body>
<h1>Terms of Service</h1>
<div class="content">
    <p>Your approved terms text goes here…</p>
</div>
</body>
</html>
```

## Important: language handling (caveat)

Unlike the portal UI texts and the login messages — which have **one file per
language** — there is currently **only a single `terms.html` and a single
`privacy.html`**. The same page is shown to every user regardless of the language
they picked on the login screen.

If the client needs the Terms & Conditions in more than one language, options are:

- **Single combined page** — put all required languages one after another in the
  one `terms.html` (e.g. English section, then Latvian section). Simplest, works
  with the current setup.
- **Per-language pages** — requires a deployment change (additional templates and
  wiring so the correct page opens per locale). This is **not** supported
  out-of-the-box today; raise it with TrustLynx if you need it.

Flag the language requirement early, because it affects how you author the
content.

## Quick recap

| You want to change… | Edit | File |
|---------------------|------|------|
| The **wording** of the Terms of Service page | the HTML page | `…/ext_portal_keycloak/templates/terms.html.j2` |
| The **wording** of the Privacy Policy page | the HTML page | `…/ext_portal_keycloak/templates/privacy.html.j2` |
| The **"Terms" / "Privacy" link text** in the footer | the message file label | `messages_<lang>.properties.j2` (`footer.terms`, `footer.privacy`) |
