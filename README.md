# SayLant Game Skills

Six Claude skills that help you make better calls while building and releasing a mobile game. They come from the right and wrong decisions of a small indie studio.

| Skill | Helps you decide |
|---|---|
| `game-design-calls` | What to build, cut or fix; first session, balance, story |
| `unity-mobile-calls` | Performance, sharpness, size, Android builds, saves |
| `game-art-calls` | 2D, UI and Blender workflows |
| `game-audio-calls` | Effects, music, voice and mix |
| `store-revenue-calls` | Google Play, prices, purchases, AdMob and consent |
| `game-ads-calls` | Whether to advertise, campaign setup, trailers |

## Install

In Claude Code:

```
/plugin marketplace add Muratmd/saylant-game-skills
/plugin install saylant-game-skills@saylant
```

Then ask normally, for example: "My Unity game stutters at 120 FPS. Should I turn MSAA off?" To call one directly, type `/saylant-game-skills:unity-mobile-calls`.

In the Claude app, download a skill's ZIP from this repository's Releases page and upload it where you manage your skills.

## What to expect

Each skill gives a verdict (do it, don't, or test first), the reason, how strong the evidence is and the cheapest way to check it.

**What this is not:** a formula for making money. No skill can promise installs or revenue. Each one asks Claude to separate evidence from opinion. Store and ad rules change, so check the official pages. Last reviewed: December 2026.

## Who made this

SayLant Studios. The lessons come from making our own games, including:

- [Nations.io: Drop Army](https://play.google.com/store/apps/details?id=com.saylant.ulkesavasi)
- [Vampire Keep: Blood Castle](https://play.google.com/store/apps/details?id=com.saylant.vampirekeep)
- [Woodpecker Idle: Tree Chopper](https://play.google.com/store/apps/details?id=com.muratmd.woodpeckeridle)

The games came first; the skills were written from what we learned.

Not affiliated with Anthropic, Unity, Google, Meta or Blender.

## Türkçe

Mobil oyun yaparken ve yayınlarken doğru karar vermeye yardım eden altı Claude skill'i. Küçük bir bağımsız stüdyonun doğru ve yanlış kararlarından çıktı.

Oyun tasarımı, Unity performansı, 2D/3D üretim, ses, Google Play ile gelir ve reklam konularını kapsar. Skill'ler İngilizce yazıldı, ama Claude'a Türkçe sorabilirsin.

**Kurulum:** Claude Code'da yukarıdaki iki komutu sırayla çalıştır. Claude uygulamasında ise Releases sayfasından istediğin skill'in ZIP dosyasını indirip skill'lerini yönettiğin yerden yükle.

**Para kazandırma formülü değildir.** Hiçbir skill yükleme ya da gelir sözü veremez.

## Feedback

Found a wrong call, or a case where the advice failed? Open an issue with what you tried and what happened. / Yanlış bir karar görürsen issue aç.

## License

MIT
