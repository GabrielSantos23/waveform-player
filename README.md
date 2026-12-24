# Waveform

Player de música para **Windows** feito com **Flutter + Rust**.
Sem anúncios, com cache offline, letras sincronizadas, «Minha Onda», audição compartilhada e transferência de playlists de outros serviços.

> Cópia local modificada do [Poly Music](https://github.com/polyhrom/Poly-Music) de Polyhrom: só a versão para Windows, com a interface em português (e inglês). O código é regido pela [LICENSE](LICENSE) original (Source-Available / All Rights Reserved), que não permite publicar versões modificadas.

![Waveform](docs/screenshots/desktop.jpg)

## Recursos

- **Temas Flow Matrix e Flow Paper:** preto OLED puro e papel claro.
- **Núcleo nativo em Rust** (`crates/` + `flutter_app/rust/`): proxy de áudio local, saída WASAPI, normalização de volume, cache e busca.
- **Integração com o Windows:** atalhos locais e globais configuráveis, bandeja e controles de mídia do sistema (SMTC).
- **Fontes de música:** SoundCloud, YouTube Music, Spotify, Bandcamp e arquivos de áudio locais, com predefinição de busca «Personalizado».
- **Transferência de playlists:** Yandex Music, VK Música, Spotify, Apple Music, YouTube Music e SoundCloud.
- **Letras e álbuns:** letras sincronizadas (LRC), páginas de artista com discografia.
- **Conta (opcional):** sincroniza biblioteca, histórico e «Minha Onda» pelo servidor `music.polyhrome.online`.

## Estrutura

```text
├── crates/                 # Bibliotecas Rust: áudio, banco de dados, letras e provedores
├── flutter_app/
│   ├── lib/                # Interface em Flutter
│   ├── rust/               # Ponte FFI (flutter_rust_bridge) e proxy de áudio local
│   ├── windows/            # Projeto Windows e empacotador do EXE único
│   └── test/               # Testes automatizados
├── LICENSE
└── SECURITY.md
```

## Compilar e testar

Requer Flutter SDK, Rust/Cargo e Visual Studio com «Desenvolvimento para desktop com C++».

```bash
cd flutter_app
flutter pub get
flutter analyze lib test
flutter test
flutter build windows --release   # build/windows/x64/runner/Release/waveform.exe

cd rust && cargo test --lib       # testes do núcleo Rust
```

## Licença

**Copyright © 2025–2026 Polyhrom. All Rights Reserved.** Texto completo: [LICENSE](LICENSE).
