# Frota Perdida (APK offline)

Jogo em HTML/canvas dentro de um WebView Android (Kotlin). Tudo (imagens, sons, fontes) está embutido em
`app/src/main/assets/index.html`, então funciona sem internet.

## Baixar o APK
Aba **Actions** → última execução de *Compilar APK* → **Artifacts** → `FrotaPerdida-apk` → extraia o zip e instale `app-debug.apk`.

## Atualizar o jogo
Substitua `app/src/main/assets/index.html` e faça commit; o APK é recompilado sozinho.
