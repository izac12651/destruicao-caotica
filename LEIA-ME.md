# Destruição caótica — kit pra compilar o APK

Este kit já vem com o jogo em `www/index.html` e o salvamento automático ligado:
no app, ele grava o progresso em **Documentos/DestruicaoCaotica/save.txt** no celular
(e também no armazenamento do app, de reserva). Ao abrir de novo, ele lê esse arquivo
e volta de onde parou: habilidades, base, nível, personagens, sucatas, NEX, árvore e a run.

## O que precisa no computador
- Node.js (nodejs.org)
- Android Studio (developer.android.com/studio)

## Passo a passo
1. Descompacta este kit numa pasta.
2. Abre o terminal nessa pasta e roda:
   ```
   npm install
   npx cap add android
   npx cap sync
   ```
3. Pra deixar o jogo sempre deitado, abre
   `android/app/src/main/AndroidManifest.xml`, acha a linha da `<activity`
   principal e acrescenta dentro dela:
   `android:screenOrientation="landscape"`
4. Abre o projeto no Android Studio:
   ```
   npx cap open android
   ```
5. No Android Studio: menu **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.
6. Quando terminar, clica em **locate** na notificação pra achar o APK,
   manda pro celular e instala.

Se travar em algum passo, manda print pro Noah que ele te guia daí.
