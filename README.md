# Documarium cookie banner, Tag Manager template

A Google Tag Manager tag template that loads a Documarium cookie banner. It sets Consent Mode
defaults to denied for everything except `security_storage` (with `wait_for_update: 500`), tells
the banner that Tag Manager loaded it, and injects `https://consent.documarium.com/s/<key>.js`.

Fire it on **Consent Initialization - All Pages**, with the banner key from the banner's Install
card as its only field.

## Files

- `template.tpl`: the template, with its permissions and its tests.
- `metadata.yaml`: the gallery's listing file. Replace the two `REPLACE-WITH-…` values.
- `LICENSE`: Apache-2.0, as the gallery requires. Fill in the year and the copyright owner.
- `thumbnail.png`: the Documarium app icon, scaled, not redrawn.

## Submitting it (the owner's steps)

1. Create a public GitHub repository under your account and put these files at its root.
2. In Tag Manager, open Templates, New, the three-dot menu, Import, choose `template.tpl`, and
   press Run tests on the Tests tab. They should all pass.
   The tests mock `injectScript`, so they cannot tell whether Tag Manager accepts the pattern
   `https://consent.documarium.com/s/*.js` (a wildcard in the middle of a path). Check it once in
   Preview on a test container; if it is refused, narrow the permission to the prefix
   `https://consent.documarium.com/s/`.
   The listing's icon comes from the template's Info tab, not from `thumbnail.png`: set it there
   (or paste the image into `brand.thumbnail`) before you submit.
3. Put the repository's address in `metadata.yaml`'s `homepage`, the full commit SHA you want
   listed in `sha`, commit, and push.
4. Submit the repository at https://tagmanager.google.com/gallery/#/developers.
5. After Google lists it, tell Claude. Flipping `GTM_TEMPLATE_LISTED` in
   `src/modules/cookies/domain/copy.ts` shows the template line in the dashboard and in the
   setup text.

The template needs these permissions: it may inject only `https://consent.documarium.com/s/*.js`,
read and write `dataLayer` and `gtag`, write `__dmLoadedByGtm`, and write the seven Consent Mode
types (`security_storage` included).
