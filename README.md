# Karaoke Oliveira (Opção 2) — Catálogo numerado + fila + pontuação (streaming)

Este pacote é **o código do app** (Flutter). Ele roda no Android e toca karaokê via **YouTube embed**.
✅ Você escolhe música por **número**, adiciona na **fila**, e o app toca em sequência.
✅ Tem **pontuação (modo festa)** baseada em voz/pitch/estabilidade.
✅ Modo TV: letra/tela gigante (ideal pra espelhar).

> Aviso chato porém real: eu não embuti um catálogo de pagode/sertanejo “novo/atual” dentro do app,
> porque isso seria distribuir conteúdo protegido. O app já vem com a estrutura e você só cola os links/IDs
> dos vídeos de karaokê que você já usa (sem baixar).

---

## Caminho mais rápido (com PC)

### 1) Instale o Flutter
- Baixe e instale o Flutter + Android Studio (pra ter Android SDK).

### 2) Crie um projeto Flutter novo
No terminal:
```bash
flutter create karaoke_oliveira
cd karaoke_oliveira
```

### 3) Copie este pacote por cima
- Copie as pastas **lib/** e **assets/** para dentro do seu projeto
- Substitua o **pubspec.yaml** pelo deste pacote

Depois rode:
```bash
flutter pub get
```

### 4) Build do APK
```bash
flutter build apk --release
```

O APK sai em:
`build/app/outputs/flutter-apk/app-release.apk`

Instale no celular (habilite “fontes desconhecidas”).

---

## Sem PC (build online — GitHub Actions)
Dá pra compilar o APK na nuvem e baixar.

1. Crie um repositório no GitHub e suba o projeto Flutter (já montado).
2. Use uma action de Flutter Android build (procure “Flutter APK GitHub Actions”).
3. Baixe o APK em “Artifacts”.

---

## Como usar
- Abra o app
- Toque em **Adicionar**
- Cole um link do YouTube (ou só o Video ID)
- Defina número, gênero, título
- Adicione na fila e canta.

Dica real: pra pontuação ficar menos “zuada”, canta com a TV num volume moderado,
ou usa um microfone externo/fone.

---

## Pastas importantes
- `assets/catalog/default_catalog.json` -> catálogo inicial (exemplo)
- O catálogo que você criar no app fica salvo no celular.



## AndroidManifest (microfone)
No arquivo `android/app/src/main/AndroidManifest.xml`, garanta:
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.INTERNET" />
```

