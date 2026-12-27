# Better Anime para iPhone

App nativo em SwiftUI (iOS 17+), com o mesmo catálogo, conta, perfis e lista do app Android e do site betteranime.org.

## Como compilar
Todo push na `main` compila no GitHub (Mac na nuvem) e gera um `.ipa` sem assinatura em **Actions → Artifacts**.
Instale no iPhone pelo **Sideloadly** (Windows/Mac) com o seu Apple ID.

Localmente (Mac com Xcode 16+): `brew install xcodegen && xcodegen generate && open BetterAnime.xcodeproj`.

## Pastas
- `BetterAnime/Core` — rede, Supabase, catálogo, player (fontes de vídeo, pCloud), estado do app e biblioteca.
- `BetterAnime/UI` — tema, componentes e telas (Início, Obra, Player, Explorar, Buscar, Minha lista, Conta, VIP, Comentários).
- `project.yml` — projeto do Xcode (XcodeGen).
