# Login screen texts

> **Scope: External portal only.** The Internal portal uses a plain Keycloak with
> no customized theme in this repository, so it has no editable login-screen texts
> (and no Terms/Privacy pages). Everything below applies to the **signer-facing
> External portal**.

This layer covers the **authentication page** the signer sees *before* the
portal: the "Verify Identity" screen, the names of the sign-in methods (Smart-ID,
Mobile-ID, ID-card / E-ID, SMS, Evrotrust, BankID, etc.), their popups and error
messages, and the footer (copyright, **Terms**, **Privacy** links).

This page is served by Keycloak using a custom theme, so its texts are **not** in
the portal's `translation.json` files — they are in Keycloak **message property**
files.

## Where the texts live

```
roles/docker_compose_ext_portal_keycloak/templates/messages/messages_<lang>.properties.j2
```

Shipped languages: `messages_en`, `messages_et`, `messages_lv`, `messages_pl`.

Which of these are actually offered on the login page is controlled by
`ext_portal_keycloak.ui_languages` in your instance variables (e.g.
`group_vars/signbox_instance.yml`):

```yaml
ext_portal_keycloak:
  ui_languages:
    - en
    - lv
    - pl
```

## File format

Standard Java properties: one `key=value` per line, UTF-8, `#` for comments.
Non-ASCII characters can be written directly (the files are UTF-8) or as
`\uXXXX` escapes.

```properties
# encoding: UTF-8
title=Login to access document
separate.line.text=Verify Identity
subtitle=Please authenticate yourself first.
footer.copyright=© 2026 TRUSTLYNX. All rights reserved.
footer.privacy=Privacy
footer.terms=Terms
smartId=Smart-ID
mobileId=Mobile-ID Login
eId=E-ID Login
```

Edit the text on the right of the `=`. Do **not** rename keys.

## Useful key groups

| Keys | Controls |
|------|----------|
| `title`, `separate.line.text`, `subtitle` | Browser tab title and login form headings |
| `footer.copyright`, `footer.privacy`, `footer.terms` | The login-page footer, including the **links** that open the Terms and Privacy pages |
| `smartId*`, `mobileId*`, `eId*`, `sms*`, `evrotrust*`, `bankId*`, `eurocert*`, `ltId*` | Each authentication method's title, prompts, buttons and errors |
| `skId*` | Smart-ID / Mobile-ID authentication error messages |

## Templated values (read before editing)

These files are Jinja2 templates (`.j2`), so a few values are filled in from your
instance variables rather than hard-coded in the file. Change these in the
variables file, **not** in the `.properties.j2` template:

- `doLogIn={{ ext_portal_keycloak.login_text.EU }}` — the main welcome/login
  heading, set per audience under `ext_portal_keycloak.login_text`
  (`EU`, `EE`, `LV`, `PL`).
- `authCountries=…` — generated from `ext_portal_keycloak.auth_countries`
  (the country tabs and their labels).
- `authMethods<COUNTRY>=…` — generated from `ext_portal_keycloak.auth_methods`
  (the list and labels of sign-in methods per country).

Plain lines such as `subtitle=…`, `smartId=…` or `footer.terms=…` are edited
directly in the message file.

## The Terms / Privacy footer links

`footer.terms` and `footer.privacy` set only the **link text** shown in the
footer. The pages those links open are the separate HTML files described in
[Terms & Conditions and Privacy](terms-and-conditions.md). Changing
`footer.terms` here renames the link; changing the page content is done there.

## Applying changes

On deploy, every `messages_<lang>.properties.j2` is rendered into the Keycloak
theme on the host and the Keycloak container is restarted. See
[Applying your changes](applying-changes.md).
