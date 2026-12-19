# Documarium Cookie Banner, Tag Manager template

This Google Tag Manager tag template loads a Documarium cookie banner on your site.

When it fires, it:

1. Sets Google Consent Mode defaults to `denied` for `ad_storage`, `ad_user_data`,
   `ad_personalization`, `analytics_storage`, `functionality_storage` and
   `personalization_storage`, and to `granted` for `security_storage`, with
   `wait_for_update: 500`.
2. Sets `window.__dmLoadedByGtm`, so the banner knows Tag Manager loaded it.
3. Loads `https://consent.documarium.com/s/<banner key>.js`.

If the banner key is not 12 lowercase letters and digits, the tag fails and sets nothing.

## Setup

1. Add the template to your container from the Community Template Gallery.
2. Create a tag from it and paste your banner key (12 lowercase letters and digits). You find
   the key on your banner's Install card in Documarium.
3. Fire the tag on **Consent Initialization - All Pages**.

## Permissions

- Injects scripts only from `https://consent.documarium.com/s/*.js`.
- Writes `__dmLoadedByGtm` (nothing else in the page: it does not read or call `dataLayer` or `gtag`).
- Writes the seven Consent Mode types listed above.

## Support

Open an issue in this repository.

## License

Apache-2.0, see `LICENSE`.
