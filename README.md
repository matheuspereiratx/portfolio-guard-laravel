# Model Portfolio Guard



Fake agencies reuse models' pictures. Check where yours are being used. This repo is a Laravel package for models and agencies, with the face search widget and ai and deepfake detector widget on the page.

> Small and still changing.

## Setup

- `composer require` this package (or add it as a path repository).
- Set `FACESEEK_REF` in `.env`.
- Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

## Good to know

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

Keep your contracts and releases handy.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Blade component version
- Publishable config
- Pest tests

## See also

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
