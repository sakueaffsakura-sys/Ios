# Better Anime para iPhone

App nativo em SwiftUI (iOS 17+), com o mesmo catálogo, conta, perfis e lista do app Android e do site betteranime.org.

## Compilar pelo Expo (expo.dev)
1. Em expo.dev → projeto **ios** (conta nolllo) → **Project settings → GitHub**: conecte este repositório.
2. Em **Builds → Build from GitHub**: branch `main`, plataforma **iOS**, perfil **production** (ou ipa/preview, são iguais).
3. Quando terminar, baixe o `.ipa` na página do build e instale pelo Sideloadly.

A receita está em `eas.json` e `.eas/build/ios-sideloadly.yml` (gera o projeto com XcodeGen e compila sem assinatura).

## Compilar pelo GitHub Actions
Todo push na `main` compila no GitHub (Mac na nuvem) e gera um `.ipa` sem assinatura em **Actions → Artifacts**.
Instale no iPhone pelo **Sideloadly** (Windows/Mac) com o seu Apple ID.

Localmente (Mac com Xcode 16+): `brew install xcodegen && xcodegen generate && open BetterAnime.xcodeproj`.

## Pastas
- `BetterAnime/Core` — rede, Supabase, catálogo, player (fontes de vídeo, pCloud), estado do app e biblioteca.
- `BetterAnime/UI` — tema, componentes e telas (Início, Obra, Player, Explorar, Buscar, Minha lista, Conta, VIP, Comentários).
- `project.yml` — projeto do Xcode (XcodeGen).
