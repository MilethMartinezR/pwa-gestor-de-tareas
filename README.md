# Gestor de Tareas · PWA

**Desarrollado por:** Mileth Martínez  
**Usuario GitHub:** [MilethMartinezR](https://github.com/MilethMartinezR)  
**Institución:** Universidad Pedagógica y Tecnológica de Colombia (UPTC)  
**Materia:** Electiva PWA  

---

Aplicación Web Progresiva (PWA) construida con TypeScript sin framework, Vite, IndexedDB y WebCrypto. **El Service Worker es JavaScript**, generado por Workbox CLI; no existe una versión TypeScript del SW.

## Preparación

Requisitos: Node >=22.12 (verificado con 24.19), npm y navegador compatible.

```sh
npm ci
npx playwright install firefox
npm run typecheck
```

Las versiones exactas y dependencias transitivas están en `package-lock.json`. `node_modules/` y `dist/` no se versionan. Workbox CLI, TypeScript, Vite, Playwright, fake-indexeddb y Lighthouse son herramientas de desarrollo; `workbox-window` es dependencia de la aplicación.

## Ejecución

### Modo desarrollo:
```sh
npm run dev
```

### Modo producción (PWA, instalación y offline):
```sh
npm run build
npm run preview -- --host 127.0.0.1 --port 4173 --strictPort
```

Abrir `http://127.0.0.1:4173/`. El Service Worker se registra en modo producción.

## Características

- **Gestión de tareas:** Agregar, marcar como completadas y eliminar tareas; ordenación cronológica y filtros por prioridad (Baja, Media, Alta).
- **Acción por lote:** Completar todas las tareas pendientes de la prioridad seleccionada mediante cursor IndexedDB.
- **Notas privadas cifradas:** Cifrado simétrico en el cliente (PBKDF2 y AES-GCM) antes de persistir en almacenamiento local. Contraseña al inicio y descifrado bajo demanda.
- **Almacenamiento persistente:** Uso de IndexedDB con esquema estructurado y transaccional.
- **PWA e Instalación:** Soporte completo de instalación (`beforeinstallprompt`) y opción para ignorar/postergar.
- **Soporte Offline:** Service Worker con Workbox configurando estrategias de precaching y runtime caching (`NetworkFirst`, `StaleWhileRevalidate`).
- **Detección de conectividad:** Comprobación periódica y reactiva de respuesta del servidor (`/red.txt`).
- **Actualización controlada:** Aviso de nuevas versiones con preservación de borradores antes de recargar.

## Instrucciones para subir a tu repositorio de GitHub

Para vincular esta carpeta a tu repositorio en GitHub (`MilethMartinezR`):

```sh
# 1. Crear un nuevo repositorio en GitHub (ejemplo: pwa-gestor-de-tareas)
# 2. En la terminal dentro de esta carpeta (pwa-gestor-de-tareas):
git add .
git commit -m "feat: inicializar gestor de tareas PWA personalizado para Mileth Martínez"
git branch -M main
git remote add origin https://github.com/MilethMartinezR/pwa-gestor-de-tareas.git
git push -u origin main
```
