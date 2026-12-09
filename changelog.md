## Changelog ##

* [ARVE Pro changelog](https://nextgenthemes.com/plugins/arve-pro/#changelog)
* [ARVE Random Videos changelog](https://nextgenthemes.com/plugins/arve-random-video/#changelog)

### Unreleased ###

#### Fix ####

* Fix: TikTok embeds after TikTok changed its oEmbed response. The embed is now built from `embed_product_id` and the `player/v1` URL instead of the removed blockquote markup. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/6188f22d663c714bce58a2be9254e9d093d4bb66).
* Fix: Stored XSS via HTML5 video source attributes (`mp4`, `m4v`, `webm`, `ogv`, `av1mp4` and `url`); source attributes are now escaped. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/6c57a05428b4b17f8c89f72346eb5cb511c5163d).
* Fix: Arbitrary HTML injection via the internal `video_sources_html` shortcode attribute; it is no longer accepted as input. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/6c57a05428b4b17f8c89f72346eb5cb511c5163d).
* Fix: Only allow `http` and `https` URLs for media sources, thumbnails and embeds, blocking `javascript:`, `file:` and similar schemes. See [wp-settings commit](https://github.com/nextgenthemes/wp-settings/commit/83ea694864d6502e8f60ffaddd24303988f88ae2).
* Fix: Escaped lightbox link titles and sanitized link URLs in ARVE Pro. See [ARVE Pro commit](https://github.com/nextgenthemes/arve-pro/commit/d22e1956ac6468595f03b6789827c5ebe5acbc7b).

#### Improved ####

* Improved: TikTok autoplay support. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/6188f22d663c714bce58a2be9254e9d093d4bb66).
* Improved: Tested up to WordPress 7.2. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/ed600245a8dc6fc9a550d0fea4b306375ff36160).
* Improved: The plugin name is only shortened in the admin plugins list, the product name is unchanged. See [commit](https://github.com/nextgenthemes/advanced-responsive-video-embedder/commit/ed600245a8dc6fc9a550d0fea4b306375ff36160).

### 2026-10-10 10.9.5 ###

* Fix: Incorrect PHP types for notice dismiss code.

### 2026-08-05 10.9.4 ###

* Improved: Removed debug code

### 2026-08-05 10.9.3 ###

* Improved: Removed short php tags

### 2026-08-05 10.9.1 ###

* Improved: Removed node_modules inside vendor

### 2026-08-05 10.9.0 ###

* New: Opt-in to ARVE news in the Settings page. News is no longer fetched by default.
* Improved: Tested up to WordPress 7.0.2.
* Improved: No more heredoc syntax.

### 2026-05-09 10.8.6 ###

* Fix: Outdated plugins getting executed.

### 2026-05-07 10.8.5 ###

* Improved: Change script into module.
* Improved: Always add Vimeo secret ID do src URL.
* Fix: Issues with black frames by improving Safari workarround to load video frames as poster image.
* Fix: Corrected SEO data output.
* Removed banned.video, it got taken down.

### 2026-02-19 10.8.4 ###

* Fix: Removes `.video-container` from Hueman Child Theme to fix aspect ratios.

### 2026-02-17 10.8.3 ###

* Fix: Errors on when saving settings related to old plugin options.
* Improved: Provider data is not loaded more efficiently only once.

### 2026-01-18 10.8.2 ###

* New: Added `#t=0.1` to HTML5 video sources to fix Safari not showing still frames.

[Older Changes](https://github.com/nextgenthemes/advanced-responsive-video-embedder/blob/master/changelog-old.md)
