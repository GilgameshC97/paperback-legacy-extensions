# Paperback extension recovery — Camilo

Built 2026-12-28. Library: 687 entries. Old 0.6-format repos fail in Paperback 0.9
("The data couldn't be read because it is missing"); 0.8-format repos load as LEGACY (0.8).

## Add these repositories in Paperback (Settings → Extensions → Repositories → +)

1. https://thenetsky.github.io/extensions-generic-0.8/buddycomplex/
   Install: BeeHentai, BoxManhwa, MangaBuddy, MangaCute, MangaFab, ToonilyMe (248 entries)
2. https://thenetsky.github.io/netskys-extensions/0.8/
   Install: HentaiHere, MangaFox, MangaHere, MangaKatana, MangaHasu (145 entries)
3. https://thenetsky.github.io/community-extensions/0.8/  (may already be in your list)
   Install: MangaDex, NHentai (174 entries)
4. https://thenetsky.github.io/extensions-generic-0.8/mangastream/
   Install: eDoujin, MangaTX, ManhwaX, RawKuma, ThunderScans, AnigliScans (28 entries)
5. https://thenetsky.github.io/extensions-generic-0.8/mangabox/
   Install: MangaBat, Manganato (6 entries; Mangakakalot is renamed MangakakalotGG here — skip it)
6. https://thenetsky.github.io/extensions-generic-0.8/madara/
   Install: Manhuaus (3 entries)

Subtotal: 604 of 687 entries reconnect by exact source ID.

## This converted repo (remaining 83 entries)

Sources with no surviving 0.8-format repo, bundles repackaged with a fixed manifest:
eHentai (48), HentaiEra (14), Mangakakalot (10), HentaiFox (6), ComicPorn (3), IMHentai (2).

Host this folder over HTTPS and add its URL as a repository. Layout:
versioning.json + <SourceId>/source.js + <SourceId>/includes/icon.png

Caveats: bundles are 2022–23 builds; install ≠ site still parses. Test one title per source.
