# Applying your changes

Editing the files described in this guide changes the **source**. To make the
changes appear in the live External Portal, you re-run the Ansible deployment
playbook, which renders the files onto the server and restarts the affected
container.

## The workflow

1. **Edit** the relevant file(s) in `trustlynx-signbox-delivery`:
   - Internal portal UI → `roles/docker_compose_internal_portal/files/locales/<lang>.json`
     (and `internal_portal.ui_languages` in your variables file).
   - External portal UI → `roles/docker_compose_external_portal/files/locales/<lang>/translation.json`
     (and `external_portal.ui_languages` in your variables file).
   - External login screen → `roles/docker_compose_ext_portal_keycloak/templates/messages/messages_<lang>.properties.j2`.
   - External Terms / Privacy → `roles/docker_compose_ext_portal_keycloak/templates/terms.html.j2` / `privacy.html.j2`.
2. **Commit** the change in the deployment repository (recommended — keep the repo
   as the source of truth).
3. **Run the playbook** against your instance:

   ```bash
   ansible-playbook playbooks/signbox.yml --limit signbox_instance
   ```

   Replace `signbox_instance` with your inventory group/host as defined in
   `hosts`. The playbook is **idempotent** — re-running it only changes what you
   actually edited.

## What happens on deploy

The `playbooks/signbox.yml` playbook runs the `docker_compose_signbox` role,
which loops over `docker_compose_services_to_apply` and applies each service
role. For text changes the relevant roles are:

- `docker_compose_internal_portal` — copies the internal `locales/` folder to the
  host, regenerates the `env` file, and **restarts the `signbox-internal-portal`
  container**.
- `docker_compose_external_portal` — copies the external `locales/` folder to the
  host, regenerates `config.js` / `supportedLngs.js`, and **restarts the
  `signbox-external-portal` container**.
- `docker_compose_ext_portal_keycloak` — renders all `messages_*.properties`,
  `terms.html`, `privacy.html` and `theme.properties` into the Keycloak theme,
  and **restarts the (External portal) Keycloak container**.

Restarts happen through Ansible **handlers**, so a container is only restarted
when one of its files actually changed.

## Deploying only the portal text changes (optional)

A full `signbox.yml` run touches every service (idempotently). If you want to
limit a run to just the text-related services, temporarily reduce
`docker_compose_services_to_apply` in your variables file to the two relevant
roles before running:

```yaml
docker_compose_services_to_apply:
  - docker_compose_internal_portal      # only if you changed internal portal texts
  - docker_compose_ext_portal_keycloak  # external login texts / Terms / Privacy
  - docker_compose_external_portal       # external portal UI texts
```

Restore the full list afterwards so future full deployments still cover every
service.

## Important: don't hand-edit files on the server

It is possible to edit the rendered files directly on the host (for example
`<base_path>/signbox-external-portal/locales/lv/translation.json`). **Avoid
this** — the next playbook run re-renders these files from the repository and
**overwrites** any direct edits. Always change the source in
`trustlynx-signbox-delivery` and deploy.

## Verifying the result

1. Open the External Portal login page and confirm the login-screen texts, the
   footer **Terms** / **Privacy** links, and the linked pages.
2. Authenticate and check the portal UI texts in each language via the language
   switcher.
3. If a whole language looks broken (untranslated or blank), the most common
   cause is invalid JSON in that language's `translation.json` (a missing comma
   or quote). Validate the file and re-deploy.
