# Prueba Proyecto Node-RED

[![Node-RED](https://img.shields.io/badge/Node--RED-2.x-red)](https://nodered.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 Descripción

Breve descripción de tu proyecto Node-RED. Explica qué hace este conjunto de flujos y para qué sirve.

## 🚀 Instalación

### Prerrequisitos
- Node.js 22.x o superior
- npm 10.x o superior
- Node-RED 4.x

### Pasos

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/tu-proyecto.git
cd tu-proyecto
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia Node-RED:
```bash
npm start
```

4. Accede a Node-RED en `http://localhost:1880`

## 📦 Dependencias principales

- `node-red-dashboard` - Para interfaces de usuario
- `node-red-contrib-*` - Lista tus nodos personalizados aquí

## 🎯 Flujos incluidos

### [Nombre del flujo 1]
- **Descripción**: Breve explicación
- **Nodos destacados**: Lista de nodos principales
- **Uso**: Cómo utilizarlo

### [Nombre del flujo 2]
- **Descripción**: Breve explicación
- **Nodos destacados**: Lista de nodos principales
- **Uso**: Cómo utilizarlo

## 🔧 Configuración

### Variables de entorno
Crea un archivo `.env` en la raíz:

```env
PORT=1880
NODE_RED_USERNAME=admin
NODE_RED_PASSWORD=tu_contraseña
```

### Settings personalizados
Si usas `settings.js`, explica aquí las configuraciones importantes.

## 📁 Estructura del proyecto

```
├── flows.json           # Flujos principales
├── package.json         # Dependencias y scripts
├── settings.js         # Configuración (opcional)
├── .env.example        # Ejemplo de variables de entorno
└── README.md          # Este archivo
```

## 📥 Importar flujos

1. Abre Node-RED (`http://localhost:1880`)
2. Menú ☰ > Import > Clipboard
3. Pega el contenido de `flows.json`
4. Haz clic en "Import"
5. Haz clic en "Deploy"

## 🔒 Seguridad

**⚠️ Importante**: 
- No subas `flows_cred.json` ni archivos con credenciales
- Usa variables de entorno para datos sensibles
- Cambia las contraseñas por defecto

## 🤝 Contribuir

1. Haz fork del proyecto
2. Crea tu rama (`git checkout -b feature/AmazingFeature`)
3. Commit (`git commit -m 'Add some AmazingFeature'`)
4. Push (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## ✨ Agradecimientos

- [Node-RED](https://nodered.org/)
- [OpenJS Foundation](https://openjsf.org/)
