# offline-language-packs

A mirror of offline machine-translation models, used as a fallback download source when the original host is unavailable.

## Contents

The [`models-v2` release](https://github.com/robertvava/offline-language-packs/releases/tag/models-v2) holds unmodified,
zstd-compressed model files (model, lexical shortlist and vocabulary) for translation between English and 30 languages.

- **Source:** Mozilla Firefox Translations, `translations-models-v2` collection on Firefox Remote Settings
  (`https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/translations-models-v2/records`).
- **Naming:** each asset keeps the file name of its original Mozilla attachment.
- **Integrity:** clients should verify each file against the SHA-256 and size that Mozilla publishes (`attachment.hash` and `attachment.size`).

## License

The models are © Mozilla and contributors, licensed under the [Mozilla Public License 2.0](LICENSE).
They are redistributed unmodified; the original records and files are available from Mozilla at the URL above.
