# A ÚLTIMA SAÍDA — Android

O aplicativo Android carrega o jogo HTML localmente em uma WebView. Não precisa de internet para jogar.

## Requisitos
- Android Studio recente
- JDK 17
- Android SDK Platform 35
- Gradle 8.7 (o GitHub Actions configura automaticamente)

## Gerar APK no Android Studio
1. Abra a pasta do projeto no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. O APK debug ficará em `app/build/outputs/apk/debug/app-debug.apk`.

## Gerar APK pelo GitHub
1. Abra a aba **Actions** deste repositório.
2. Selecione **Construir APK Android**.
3. Clique em **Run workflow** ou aguarde o build iniciado por um push.
4. Ao terminar, abra a execução e baixe o artefato **a-ultima-saida-apk-debug**.

O APK debug é para testes. Para publicação na Play Store, será necessário gerar e assinar uma versão release.
