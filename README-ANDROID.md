# A ÚLTIMA SAÍDA — Android 0.10.2

Este repositório mantém o site na raiz para o GitHub Pages e também contém o projeto Android em `app/`.

## Gerar APK pelo GitHub
1. Envie todo o conteúdo deste ZIP para a raiz do repositório, mantendo a pasta oculta `.github/workflows`.
2. Abra **Actions** e selecione **Gerar APK Android**.
3. Clique em **Run workflow** e aguarde o processo ficar verde.
4. Abra a execução concluída e baixe o artefato **A-ULTIMA-SAIDA-APK**.
5. Extraia o artefato e instale `app-debug.apk` no Android.

O arquivo gerado é um APK debug para testes. Para distribuição pública, será necessária uma versão release assinada.
