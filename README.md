# SignBox Localisation Documentation

A practical guide for changing and translating the **texts** of SignBox.

All texts are configured in the deployment (Ansible) repository
`trustlynx-signbox-delivery`. You edit a file there and re-run the deployment
playbook; the change is rendered onto the server and the affected container is
restarted automatically. See [Applying your changes](docs/applying-changes.md).

> This guide assumes you have access to the `trustlynx-signbox-delivery`
> repository and can run the Ansible playbook against your SignBox host.

## First: which portal?

SignBox has **two separate portals**, each its own application with its own
texts. Always decide which one you mean first — the files and even the file
*format* differ between them.

| Portal | Who uses it | What it is for | Deployment roles |
|--------|-------------|----------------|------------------|
| **Internal portal** | The client's own staff | Create and manage signing processes: upload documents, choose signers, send for signing | `docker_compose_internal_portal`, `docker_compose_int_portal_keycloak` |
| **External portal** | External recipients / signers | Log in, review and sign the documents sent to them | `docker_compose_external_portal`, `docker_compose_ext_portal_keycloak` |

The **Terms & Conditions** the client asked about belong to the **External
portal** only (see below).

## Text layers per portal

Each portal is made of an **application** (the screens after login) and a
**Keycloak** login layer. That gives up to three text layers — but they are
**not the same** across the two portals:

| Layer | Internal portal | External portal |
|-------|-----------------|-----------------|
| **App UI** | `roles/docker_compose_internal_portal/files/locales/<lang>.json` — **nested** JSON | `roles/docker_compose_external_portal/files/locales/<lang>/translation.json` — **flat** key/value JSON |
| **Login screen** | Plain Keycloak — **no** customizable login texts in this repo | `roles/docker_compose_ext_portal_keycloak/templates/messages/messages_<lang>.properties.j2` |
| **Terms & Conditions / Privacy** | **None** in this repo | `roles/docker_compose_ext_portal_keycloak/templates/terms.html.j2` / `privacy.html.j2` |

All paths are relative to the root of the `trustlynx-signbox-delivery` repository.

> **Why the App UI rows differ:** the two portals are different applications.
> The internal app expects one flat `<lang>.json` per language with **nested**
> keys; the external app expects a `<lang>/translation.json` per language with a
> **flat** key/value map. Don't copy a file from one portal to the other.

## Where do I change…?

| The text you see | Portal | Layer | Document |
|------------------|--------|-------|----------|
| A button / status / message in the **staff** app (creating processes) | Internal | App UI | [Portal UI texts](docs/portal-ui-texts.md#internal-portal) |
| A button / status / message a **signer** sees after logging in | External | App UI | [Portal UI texts](docs/portal-ui-texts.md#external-portal) |
| Which languages a portal offers / its default language | Either | App UI | [Portal UI texts](docs/portal-ui-texts.md) |
| The signer **login page** ("Verify Identity", method names, login errors) | External | Login screen | [Login screen texts](docs/login-screen-texts.md) |
| The **"Terms" / "Privacy"** links in the signer login footer | External | Login screen | [Login screen texts](docs/login-screen-texts.md) |
| The **content** of the Terms of Service / Privacy Policy pages | External | T&C / Privacy | [Terms & Conditions](docs/terms-and-conditions.md) |

## About the Terms & Conditions (short answer)

The Terms & Conditions text is **not** part of the standard portal translation
files, and it exists for the **External portal only**. It is a separate,
standalone **HTML page** (`terms.html.j2`) served by the External portal's login
(Keycloak) layer, opened from the **"Terms"** link in the login-page footer. The
footer link *label* lives in the login-screen message files, but the page
*content* is the HTML file. Full details and the multi-language caveat are in
[Terms & Conditions](docs/terms-and-conditions.md).

## Documents

1. [Portal UI texts](docs/portal-ui-texts.md) — both portals' app texts and languages (separate sections per portal).
2. [Login screen texts](docs/login-screen-texts.md) — the External portal's Keycloak login page.
3. [Terms & Conditions and Privacy](docs/terms-and-conditions.md) — the External portal's legal pages (read this for the T&C question).
4. [Applying your changes](docs/applying-changes.md) — how edits go live.
