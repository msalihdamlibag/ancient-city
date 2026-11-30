# Proje skill'leri

Bu klasördeki skill'ler topluluk kaynaklarından olduğu gibi kopyalandı. Claude Code bu repoda çalışırken bunları otomatik olarak görür.

| Skill | Kaynak | Commit | Lisans |
|---|---|---|---|
| `emil-design-eng` | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) | `cdc447a` | MIT |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/main/.claude/skills/impeccable) (v4.12.1) | `e133001` | Apache 2.0 |
| `taste-skill` (`design-taste-frontend`) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill/tree/main/skills/taste-skill) (v2.5.1) | `952435f` | MIT |

Notlar:
- `impeccable` komut satırı aracını ilk kullanımda GitHub Releases'tan indirir ve `scripts/engine-checksums.txt` ile doğrular. Tasarım dedektörü hook'u varsayılan olarak kapalıdır; `/impeccable hooks on` ile açılır.
- `taste-skill` kontrol scriptleri (`scripts/*.mjs`) Node ve yerel bir tarayıcı gerektirir; yalnızca yerel sunucuya (127.0.0.1) bağlanır.
- Güncellemek için kaynak repodan ilgili klasörü yeniden kopyalayıp bu tablodaki commit'i güncelleyin.
