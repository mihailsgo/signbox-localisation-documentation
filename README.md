# SignBox Localisation Documentation

A practical guide for changing and translating the **texts** of the SignBox
**External Portal** — the signer-facing portal where recipients log in, review
and sign documents.

All texts are configured in the deployment (Ansible) repository
`trustlynx-signbox-delivery`. You edit a file there and re-run the deployment
playbook; the change is rendered onto the server and the affected container is
restarted automatically. See [Applying your changes](docs/applying-changes.md).

> This guide assumes you have access to the `trustlynx-signbox-delivery`
> repository and can run the Ansible playbook against your SignBox host.

## The three text layers

The External Portal is made of two separate applications, which gives you
**three** distinct places where text lives. Knowing which layer a piece of text
belongs to tells you which file to edit.

| # | Layer | What it covers | Where it lives | Format |
|---|-------|----------------|----------------|--------|
| 1 | **Portal UI** | Everything after login: document list, signing screen, buttons, statuses, error messages | `roles/docker_compose_external_portal/files/locales/<lang>/translation.json` | JSON key/value |
| 2 | **Login screen** | The Keycloak authentication page: sign-in methods (Smart-ID, Mobile-ID, ID-card, SMS…), titles, errors, footer links | `roles/docker_compose_ext_portal_keycloak/templates/messages/messages_<lang>.properties.j2` | `key=value` properties |
| 3 | **Terms & Conditions / Privacy** | The full legal pages opened from the login footer | `roles/docker_compose_ext_portal_keycloak/templates/terms.html.j2` and `privacy.html.j2` | Standalone HTML |

All paths are relative to the root of the `trustlynx-signbox-delivery` repository.

## Where do I change…?

| The text you see | Layer | Document |
|------------------|-------|----------|
| A button, status or message **after** signing in | Portal UI | [Portal UI texts](docs/portal-ui-texts.md) |
| Which languages the portal offers / the default language | Portal UI | [Portal UI texts](docs/portal-ui-texts.md) |
| The **login page** ("Verify Identity", method names, login errors) | Login screen | [Login screen texts](docs/login-screen-texts.md) |
| The **"Terms"** / **"Privacy"** links in the login footer | Login screen | [Login screen texts](docs/login-screen-texts.md) |
| The **content** of the Terms of Service / Privacy Policy pages | T&C / Privacy | [Terms & Conditions](docs/terms-and-conditions.md) |

## About the Terms & Conditions (short answer)

The Terms & Conditions text is **not** part of the standard portal translation
files. It is a separate, standalone **HTML page** (`terms.html.j2`) served by the
login (Keycloak) layer, opened from the **"Terms"** link in the login-page
footer. The footer link *label* lives in the login-screen message files, but the
page *content* is the HTML file. Full details and the multi-language caveat are
in [Terms & Conditions](docs/terms-and-conditions.md).

## Documents

1. [Portal UI texts](docs/portal-ui-texts.md) — translate the portal itself and manage languages.
2. [Login screen texts](docs/login-screen-texts.md) — the Keycloak authentication page.
3. [Terms & Conditions and Privacy](docs/terms-and-conditions.md) — the legal pages (read this for the T&C question).
4. [Applying your changes](docs/applying-changes.md) — how edits go live.
