# Destruição Caótica — compilação APK pelo GitHub Actions

Este pacote preserva o jogo original em `www/index.html` e acrescenta o workflow `.github/workflows/android.yml`.

## Envio ao GitHub

Envie o **conteúdo** deste ZIP para a raiz do repositório (não envie o ZIP como um único arquivo). Preserve a pasta oculta `.github` e o caminho `.github/workflows/android.yml`.

Depois, abra **Actions** e execute **Compilar Destruicao Caotica APK**. O APK será publicado em **Artifacts** com o nome `Destruicao-Caotica-APK`.

O workflow instala as dependências, cria a plataforma Android pelo Capacitor e compila o APK de depuração. A compilação ainda precisa ser executada no GitHub para confirmar o resultado.
