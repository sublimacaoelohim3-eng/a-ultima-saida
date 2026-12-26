# A ÚLTIMA SAÍDA — Android 0.10.2

Projeto Android que abre o jogo `index.html` localmente em uma WebView.
O jogo mantém os controles de toque que já existem na versão HTML.

## Gerar o APK no Android Studio
1. Instale o Android Studio e o Android SDK (API 35).
2. Abra esta pasta como projeto existente.
3. Aguarde a sincronização do Gradle.
4. Acesse **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de teste será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## Gerar pelo GitHub
Envie todos os arquivos deste projeto para um repositório GitHub. Abra **Actions**,
execute o workflow **Construir APK Android** (ou faça push de uma alteração nos
arquivos do projeto). Baixe o artefato `a-ultima-saida-apk-debug` quando a execução
terminar.

O APK debug serve para instalar e testar. Para distribuir publicamente, gere uma
versão release assinada com uma chave própria no Android Studio.


## Aplicativo Android
Veja [README-ANDROID.md](README-ANDROID.md) para gerar o APK pelo GitHub Actions.
