# Patch provenance

No additional patches. The source is Ondřej Surý's complete
`php7.3 7.3.33-47+debsuryorg12.1+1` package (packages.sury.org), whose
`debian/patches/0142-Avoid-state-corruption-via-bailout.patch` and
`0144-missing-in-previous-Avoid-state-corruption-via-bailo.patch` fix CVE-2026-109618 and CVE-2026-109619.
Since `7.3.33-36` it also has the security fixes Sury backported from PHP 8.1.32 to 8.2.34 (see `debian/changelog`).
Since `7.3.33-40` it also has the security fixes Sury backported from PHP 8.2.36, such as CVE-2026-129538 and CVE-2026-129496 (see `debian/changelog`).
Since `7.3.33-47` it also has the 13 security fixes Sury backported from PHP 8.2.37, such as CVE-2026-151113 and CVE-2026-128988.
The `.dsc` SHA256 is pinned in `target.conf`. It is the same file as for
`debian9-stretch/php7.3-sury` and `ubuntu16.04-xenial/php7.3-sury`: one source, rebuilt
per release.

Changes:

- the secure-DNS telemetry patch `0125` and its follow-up `0224` are dropped from the series,
- shipped alongside: `php-common` rebuilt from Sury's `php-defaults` 109+debsuryorg12.1+1
  (`.dsc` SHA256 pinned in `build/build.conf`) without the `Breaks` field of `php-common`:
  it lists older PECL extension packages (`php-apcu (<< 5.1.24-1~)`, `php-imagick
  (<< 3.7.0-12~)`, …) that do not work with PHP 8, and would make apt remove working
  extensions here. The packages need `php-common (>= 2:103~)`, and buster has 2:69.
