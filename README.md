# 🎮 Gordos Game SAS — Servidor Multijugador

## Requisitos
- Node.js 18+ instalado
- npm

## Instalación

```bash
# 1. Entra a la carpeta
cd gordos-game

# 2. Instala dependencias (solo la primera vez)
npm install

# 3. Inicia el servidor
node server.js
```

El servidor arranca en: **http://localhost:3000**

---

## Jugar en red local (WiFi)

1. Corre el servidor en tu computador
2. Averigua tu IP local:
   - **Windows**: `ipconfig` → busca "Dirección IPv4" (ej: 192.168.1.10)
   - **Mac/Linux**: `ifconfig` o `ip addr`
3. Comparte la URL con los demás: `http://192.168.1.10:3000`
4. Todos abren esa URL en su celular/PC (misma WiFi)

---

## Jugar en internet (opcional)

Puedes usar [Railway](https://railway.app), [Render](https://render.com) o cualquier VPS:

```bash
# En Railway/Render: configura el start command como:
node server.js

# Puerto: usa la variable de entorno PORT (ya está configurado)
```

---

## Estructura del proyecto

```
gordos-game/
├── server.js          ← Servidor Node.js + WebSockets
├── package.json
└── public/
    └── index.html     ← Cliente del juego (se sirve automáticamente)
```

---

## Personalizar palabras

Edita el array `PALABRAS_DEFAULT` al inicio de `server.js`:

```js
var PALABRAS_DEFAULT = [
  'perro', 'gato', 'pizza', ...
];
```

También puedes agregar palabras al crear cada partida desde la interfaz.
