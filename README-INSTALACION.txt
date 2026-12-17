N55 FLASHTOOL PWA — V1

QUÉ ES
Prototipo web progresivo de interfaz. No es una app nativa y no se conecta al coche.

CÓMO PUBLICAR GRATIS CON GITHUB PAGES
1. En Safari abre https://github.com y crea/inicia sesión en una cuenta.
2. Crea un repositorio nuevo, por ejemplo n55-flashtool.
3. Sube TODOS los archivos de esta carpeta a la raíz del repositorio.
4. En el repositorio abre Settings > Pages.
5. En Build and deployment elige Deploy from a branch.
6. Selecciona branch main y folder /(root), luego Save.
7. Espera a que GitHub Pages publique el sitio. La dirección será similar a:
   https://TU-USUARIO.github.io/n55-flashtool/
   Sustituye TU-USUARIO por tu usuario real; no es una dirección existente hasta publicarlo.

CÓMO INSTALAR EN IPHONE
1. Abre la dirección publicada en Safari (no dentro de un navegador integrado).
2. Pulsa Compartir.
3. Elige Añadir a pantalla de inicio.
4. Activa Abrir como app web si aparece.
5. Pulsa Añadir.

LÍMITES
- Los datos y estados son demostrativos.
- No hay comunicación OBD/ENET ni comandos BMW.
- Una PWA en Safari no puede abrir sockets TCP arbitrarios como un controlador nativo.
- Para ENET real, UDS/HSFZ y operaciones de escritura será necesaria una app nativa iOS compilada y firmada mediante Xcode/macOS.
