# Organizador (APK Android)

App com checklists, notas com fotos e caderno de inglês. Funciona sem internet e guarda tudo no próprio celular.

## Jeito 1: sem instalar nada (GitHub)
1. Crie uma conta em github.com e um repositório privado novo.
2. Envie todos os arquivos desta pasta para o repositório (botão "Add file > Upload files"; inclua a pasta oculta .github).
3. Abra a aba Actions, escolha "Gerar APK" e clique em "Run workflow".
4. Quando terminar (uns 5 minutos), abra a execução e baixe o arquivo "organizador-apk" no fim da página. Dentro do zip está o app-debug.apk.
5. Passe o app-debug.apk para o celular e instale (o Android pede para permitir instalar de fontes desconhecidas).

## Jeito 2: Android Studio
1. Instale o Node 22 e o Android Studio.
2. Na pasta do projeto: npm install, depois npx cap sync android.
3. npx cap open android. No Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. O arquivo fica em android/app/build/outputs/apk/debug/app-debug.apk.

## Para mudar o app
Edite www/index.html e rode npx cap sync android antes de gerar o APK de novo.

## Dados e backup
Os dados ficam no armazenamento do app. Limpar os dados do app ou desinstalar apaga tudo. Use o botão Backup (topo do app) para guardar uma cópia e Restaurar para trazer de volta.
