# Portal UI texts

This layer covers everything the signer sees **after** logging in: the document
list, the signing screen, buttons, status labels, comments, and the in-app error
messages.

## Where the texts live

Each supported language has its own translation file:

```
roles/docker_compose_external_portal/files/locales/<lang>/translation.json
```

Shipped languages:

| Folder | Language |
|--------|----------|
| `en` | English |
| `et` | Estonian |
| `lt` | Lithuanian |
| `lv` | Latvian |
| `pl` | Polish |
| `ru` | Russian |

> **Note on the codebase:** the portal application's own source repository ships
> an almost-empty `en.json`. The *real* texts used in production come from these
> deployment files, which are mounted into the running container. Always edit the
> files under `trustlynx-signbox-delivery` — that is the source of truth for a
> deployed instance.

## File format

A flat JSON object of `"key": "value"` pairs. Many keys are the English sentence
itself (the app falls back to the key when a translation is missing), so the key
and value often look the same in `en/translation.json`.

```json
{
  "Sign": "Sign",
  "Decline": "Decline",
  "My documents": "My documents",
  "Document is successfully signed": "Document is successfully signed",
  "Please choose a signing method": "Please choose a signing method"
}
```

## Editing an existing text

1. Open the file for the language you want to change, e.g.
   `roles/docker_compose_external_portal/files/locales/lv/translation.json`.
2. Find the key and change **only the value** (the text on the right). **Never
   change the key** — the application looks text up by key, so renaming a key
   makes the text disappear.
3. Keep it valid JSON: wrap the value in double quotes, keep the comma between
   entries, and escape special characters (`"` as `\"`, a backslash as `\\`,
   non-ASCII may be written directly as UTF-8 or as `\uXXXX`).
4. Repeat for every language file that should carry the new wording.

**Example** — change the decline button text in Latvian:

```diff
-  "Decline": "Decline",
+  "Decline": "Noraidīt",
```

> **Tip:** validate the file before deploying — a single missing comma breaks the
> whole language. Paste it into any JSON validator, or run
> `python -m json.tool roles/docker_compose_external_portal/files/locales/lv/translation.json`.

## Which languages the portal offers, and the default

Two settings control the language selector and the default language. They live in
your instance variables file (e.g. `group_vars/signbox_instance.yml`) under the
`external_portal` block:

```yaml
external_portal:
  ui_languages:
    - '"en"'
    - '"lv"'
    - '"et"'
    - '"pl"'
  ui_default_language: '"en"'
```

- `ui_languages` — the list of languages offered in the portal's language switch.
  These values are injected verbatim into `config.js` / `supportedLngs.js`, which
  is why each entry is quoted **inside** the YAML string (`'"en"'` becomes `"en"`
  in the generated JavaScript). Keep that exact quoting.
- `ui_default_language` — the language shown before the user picks one. Use the
  same quoting style (`'"en"'`).

Only language codes listed in `ui_languages` appear to users, even if a
`translation.json` file exists for other languages.

## Adding a new language

1. **Create the translation file.** Make a new folder under
   `roles/docker_compose_external_portal/files/locales/<lang>/` (use the
   two-letter code) and add a `translation.json`. The easiest start is to copy
   `en/translation.json` and translate the values.
2. **Enable it.** Add the code to `external_portal.ui_languages` (with the
   `'"<code>"'` quoting). Optionally set it as `ui_default_language`.
3. **Deploy.** See [Applying your changes](applying-changes.md). On deploy, the
   whole `locales/` folder is copied to the server and re-mounted into the portal
   container, and `config.js` / `supportedLngs.js` are regenerated from
   `ui_languages`.

## How it reaches the running portal (for reference)

On deploy, the `docker_compose_external_portal` role:

- copies `files/locales/` to `<base_path>/locales/` on the host, which is mounted
  into the container at `/usr/share/nginx/html/public/assets/locales/`; and
- renders `config.js` and `supportedLngs.js` from `ui_languages` /
  `ui_default_language`, then restarts the `signbox-external-portal` container.

You do not need to touch the container directly — editing the files above and
re-running the playbook is enough.
