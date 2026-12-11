# EasyPay-Movil

> Aplicación móvil multiplataforma para pagos digitales, construida con Expo SDK 57, React Native y TypeScript.

[![GitHub issues](https://img.shields.io/github/issues/saul-greyna/EasyPay-Movil?style=flat-square)](https://github.com/saul-greyna/EasyPay-Movil/issues)
[![GitHub stars](https://img.shields.io/github/stars/saul-greyna/EasyPay-Movil?style=flat-square)](https://github.com/saul-greyna/EasyPay-Movil/stargazers)
[![GitHub license](https://img.shields.io/github/license/saul-greyna/EasyPay-Movil?style=flat-square)](https://github.com/saul-greyna/EasyPay-Movil/blob/main/LICENSE)
[![Expo](https://img.shields.io/badge/Expo-SDK_57-000020?logo=expo)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-0.86-61dafb?logo=react)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178c6?logo=typescript)](https://www.typescriptlang.org/)

---

## Tabla de contenidos

- [Acerca del proyecto](#acerca-del-proyecto)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Docker](#docker)
- [Contribución](#contribución)
- [Licencia](#licencia)

---

## Acerca del proyecto

**EasyPay-Movil** es una aplicación móvil desarrollada con Expo para plataforma Android, iOS y Web. El proyecto se encuentra en fase inicial de desarrollo, actualmente con la estructura base de Expo con expo-router para navegación basada en archivos.

---

## Características

- **Multiplataforma:** Android, iOS y Web desde una sola base de código
- **Navegación:** expo-router con routing basado en archivos
- **UI moderna:** React Native con soporte dark/light mode
- **Animaciones:** React Native Reanimated para transiciones suaves
- **Gestos:** React Native Gesture Handler para interacciones nativas
- **Docker:** Entorno de desarrollo containerizado

---

## Tecnologías

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Expo | SDK 57 | Framework de desarrollo móvil |
| React Native | 0.86 | Framework UI multiplataforma |
| React | 19.2.3 | UI Library |
| TypeScript | ~6.0.3 | Tipado estático |
| expo-router | ~57.0.8 | Navegación basada en archivos |
| React Native Reanimated | 4.5.0 | Animaciones nativas |

---

## Estructura del proyecto

```
EasyPay-Movil/
├── AGENTS.md                     # Instrucciones para agentes AI
├── app.json                      # Configuración de Expo
├── Dockerfile                    # Entorno de desarrollo Docker
├── docker-compose.yml            # Orquestación Docker
├── package.json
├── tsconfig.json
├── scripts/
│   └── reset-project.js          # Resetear a plantilla en blanco
├── src/
│   ├── app/                      # Rutas (expo-router)
│   │   ├── _layout.tsx           # Layout raíz (ThemeProvider + Tabs)
│   │   ├── index.tsx             # Pantalla de inicio
│   │   └── explore.tsx           # Pantalla de exploración
│   ├── components/
│   │   ├── animated-icon.tsx     # Icono animado (nativo)
│   │   ├── animated-icon.web.tsx # Icono animado (web)
│   │   ├── app-tabs.tsx          # Tabs inferiores (nativo)
│   │   ├── app-tabs.web.tsx      # Tabs inferiores (web)
│   │   ├── external-link.tsx     # Enlace externo
│   │   ├── hint-row.tsx          # Fila de hints
│   │   ├── themed-text.tsx       # Texto con tema
│   │   ├── themed-view.tsx       # Vista con tema
│   │   └── ui/
│   │       └── collapsible.tsx   # Sección colapsable
│   ├── constants/
│   │   └── theme.ts              # Colores, fuentes, espaciado
│   ├── global.css                # Variables CSS personalizadas
│   └── hooks/
│       ├── use-color-scheme.ts   # Hook de esquema de color (nativo)
│       ├── use-color-scheme.web.ts # Hook de esquema de color (web)
│       └── use-theme.ts          # Hook de tema
└── assets/
    ├── expo.icon/                # Icono iOS
    └── images/                   # Iconos y splash screens
```

---

## Requisitos previos

- Node.js ≥ 18
- npm
- Expo Go (para desarrollo en dispositivo físico)
- Android Studio (para emulador Android)
- Xcode (para emulador iOS, solo macOS)

---

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/saul-greyna/EasyPay-Movil.git
cd EasyPay-Movil

# Instalar dependencias
npm install
```

---

## Uso

### Desarrollo local

```bash
# Iniciar servidor de desarrollo
npx expo start

# Plataforma específica
npm run android    # Emulador Android
npm run ios        # Simulador iOS
npm run web        # Navegador web
```

### Linting

```bash
npm run lint
```

### TypeScript

```bash
npx tsc
```

### Resetear proyecto

```bash
npm run reset-project
```

---

## Desarrollo con Docker

```bash
docker compose up -d --build
# Expo Web / Metro: http://localhost:8081
docker compose logs -f app   # logs
docker compose down          # detener

# Opcional: ejecutar un comando puntual dentro del contenedor
docker compose run --rm app npx expo start --web --port 8081
```

Para probar en un dispositivo con Expo Go, usa la URL LAN que imprime Metro en los logs.

---

## Contribución

Las contribuciones son bienvenidas. Para cambios grandes, por favor abre un issue primero.

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## Licencia

Distribuido bajo la licencia MIT. Consulta `LICENSE` para más información.

---

**Desarrollado por [Saul Greyna](https://github.com/saul-greyna)**
