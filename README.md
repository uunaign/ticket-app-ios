# Tickets

App de tickets de la compra para iPhone (web + Capacitor). El `.ipa` se compila en GitHub Actions, sin Mac.

## Obtener el .ipa

```bash
git init
git add .
git commit -m "Tickets"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/tickets.git
git push -u origin main
```

1. En GitHub: pestaña **Actions** → ejecución **Build IPA** (tarda unos 5-10 min).
2. Al terminar, abajo en **Artifacts** descarga `Tickets-ipa` (un zip con `Tickets.ipa`).
   Si no arranca solo: Actions → Build IPA → **Run workflow**.

## Instalarlo con AltStore

1. Pasa `Tickets.ipa` al iPhone (AirDrop, iCloud Drive o Archivos).
2. Abre AltStore → **My Apps** → **+** → elige `Tickets.ipa`.
3. Con Apple ID gratuito caduca a los 7 días: mantén AltServer abierto en el PC/Mac, en la misma wifi, para que AltStore la refresque.

## Cambiar la web

Edita `www/index.html`, haz push y vuelve a descargar el `.ipa`.
Reinstalar encima con el mismo bundle ID conserva los datos; si cambia el bundle ID, se pierden.

## Ajustes

- Nombre / bundle ID: `capacitor.config.json` (`appName`, `appId`).
- Icono y splash: `resources/icon.png` (1024×1024, sin transparencia) y `resources/splash.png`.
