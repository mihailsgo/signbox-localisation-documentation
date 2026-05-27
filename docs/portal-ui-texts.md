# Portal UI texts

This covers the texts of the portal **applications** themselves — the screens
shown *after* login (buttons, status labels, messages, etc.).

There are **two separate portals**, and their text files have **different
locations and different formats**. Make sure you are editing the right one:

- [Internal portal](#internal-portal) — the client's own staff app (create / manage signing processes).
- [External portal](#external-portal) — the signer-facing app (review / sign documents).

> The login *page* texts and the Terms & Conditions are **not** here — they are
> separate layers that exist for the External portal only. See
> [Login screen texts](login-screen-texts.md) and
> [Terms & Conditions](terms-and-conditions.md).

---

## Internal portal

The staff-facing application (`digitalmindss/internal-app`). Used to create and
manage signing processes.

### Where the texts live

One **flat file per language** (note: *not* in per-language subfolders):

```
roles/docker_compose_internal_portal/files/locales/<lang>.json
```

Shipped languages: `en.json`, `et.json`, `lv.json`, `pl.json`.

### File format — nested JSON

The internal app uses **nested** keys grouped by area. Edit the leaf values; keep
the structure and keys:

```json
{
  "page": {
    "default": { "title": "SignBox Portal" }
  },
  "docProfile": {
    "leping": "Contract",
    "other": "Other"
  }
}
```

To translate, change the value (e.g. `"Contract"` → `"Leping"`), never the key
path (`docProfile.leping`).

### Languages offered and the default

Set in your instance variables file (e.g. `group_vars/signbox_instance.yml`)
under the `internal_portal` block:

```yaml
internal_portal:
  ui_languages:
    - en
    - lv
    - et
    - pl
  ui_default_language: en
```

These feed the internal portal's `env` file as `VITE_SUPPORTED_LANGUAGES` and
`VITE_DEFAULT_LANGUAGE`. (Plain unquoted codes here — contrast with the External
portal below, which needs quotes.)

### Adding a language (internal)

1. Add `roles/docker_compose_internal_portal/files/locales/<lang>.json` (copy
   `en.json` and translate the values, keeping the nested structure).
2. Add the code to `internal_portal.ui_languages`; optionally set
   `ui_default_language`.
3. Deploy — see [Applying your changes](applying-changes.md). The `locales/`
   folder is copied to the host and mounted into the container at
   `/app/internal/locales/`, and the `env` file is regenerated.

---

## External portal

The signer-facing application (`trustlynx/dmss-external-portal`). Used by external
recipients to review and sign documents.

### Where the texts live

One file **per language, inside a per-language folder**:

```
roles/docker_compose_external_portal/files/locales/<lang>/translation.json
```

Shipped languages: `en`, `et`, `lt`, `lv`, `pl`, `ru`.

### File format — flat key/value JSON

The external app uses a **flat** map. Many keys are the English sentence itself
(the app falls back to the key when a translation is missing), so key and value
often match in `en/translation.json`:

```json
{
  "Sign": "Sign",
  "Decline": "Decline",
  "My documents": "My documents",
  "Please choose a signing method": "Please choose a signing method"
}
```

Change **only the value**; never change the key. Example (Latvian):

```diff
-  "Decline": "Decline",
+  "Decline": "Noraidīt",
```

### Languages offered and the default

Set in your instance variables file under the `external_portal` block:

```yaml
external_portal:
  ui_languages:
    - '"en"'
    - '"lv"'
    - '"et"'
    - '"pl"'
  ui_default_language: '"en"'
```

These are injected verbatim into `config.js` / `supportedLngs.js`, which is why
each entry is quoted **inside** the YAML string (`'"en"'` → `"en"` in the
generated JavaScript). **Keep that exact quoting** — this differs from the
internal portal, which uses plain `en`.

### Adding a language (external)

1. Create `roles/docker_compose_external_portal/files/locales/<lang>/translation.json`
   (copy `en/translation.json` and translate the values).
2. Add the code to `external_portal.ui_languages` (with `'"<code>"'` quoting);
   optionally set `ui_default_language`.
3. Deploy — see [Applying your changes](applying-changes.md). The `locales/`
   folder is mounted into the container at
   `/usr/share/nginx/html/public/assets/locales/`, and `config.js` /
   `supportedLngs.js` are regenerated.

---

## Common tip — validate your JSON

For either portal, a single missing comma or quote breaks the whole language
file (that language shows up untranslated or blank). Validate before deploying:

```bash
python -m json.tool <path-to-the-edited-file>.json
```

Only language codes listed in that portal's `ui_languages` appear to users, even
if a translation file exists for other languages.
