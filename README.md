# 🌿 EcoExperiencias – Recorrido virtual del Parque Nacional Cotapata

Experiencia web en 360° para promover el turismo del Parque Nacional Cotapata (Bolivia). Combina imágenes tomadas en el parque, sonido ambiente, contenido educativo sobre su flora y fauna, y un minijuego en 3D.

🔗 **Demo en vivo:** https://ecoexperiencias.netlify.app

La página puede tardarse en abrir por los recursos utilizados como las imágenes 360 y los modelos en 3D. Y además se recomienda visitarlo desde un dispositivo móvil el cual tenga la opción de VR y el *Giroscopio* habilitado.

## 📸 Capturas

| Portada | Escena 360° | Minijuego |
|---|---|---|
| ![Portada](screenshots/portada.png) | ![Escena](screenshots/escena.png) | ![Minijuego](screenshots/minijuego.png) |

## ✨ Funcionalidades

- **3 lugares para explorar** con imágenes 360° tomadas en el parque
- **Sonido ambiente** en cada escena
- **Información educativa** sobre 3 plantas y 3 animales del parque
- **Modelos 3D** de la flora y la fauna
- **Minijuego:** entrega a cada animal la planta que le gusta; cuando se encariña, reproduce una animación y un sonido especiales
- **Responsiva:** en celular se explora moviendo el dispositivo (giroscopio), y en PC arrastrando con el mouse
- **Modo VR:** compatible con gafas de realidad virtual para celular, con pantalla dividida

## 🛠️ Tecnologías

HTML · CSS · JavaScript · A-Frame · modelos 3D en formato `.glb` · Netlify

## 🚀 Ejecutar en local

No necesita instalar nada, pero las escenas deben abrirse desde un servidor local (no con doble clic al archivo).

1. Clona el repositorio:
   ```bash
   git clone  https://github.com/xBenyax/ecoexperiencias-cotapata
   ```
2. Entra a la carpeta y levanta un servidor, por ejemplo:
   ```bash
   python -m http.server 8000
   ```
   (o usa la extensión *Live Server* de VS Code)
3. Abre `http://localhost:8000` en el navegador.

## 📁 Estructura del proyecto

```
├── index.html          → portada
├── css/estilos.css     → estilos de la portada
├── escenas/            → las 3 escenas 360° y el minijuego (escena 4)
└── assets/
    ├── audio/          → sonidos
    ├── icon/           → iconos de los paneles
    ├── img/            → logo e imágenes de animales y plantas
    ├── img360/         → imágenes 360° del parque
    └── models/         → modelos 3D (.glb)
```

## 🙏 Créditos

Las imágenes 360° fueron tomadas por el equipo en el Parque Nacional Cotapata.

| Recurso | Autor/Fuente | Licencia |
|---|---|---|
| Modelos 3D | Aaron Santiago Gomez Paredes | CC BY 4.0 |
| Audios | Pixabay | Bajo Terminos Pixabay |
| Iconos | ChatGPT | CC0 |

## 👥 Equipo

Proyecto desarrollado en grupo.

| Integrante | Rol |
|---|---|
| **Alvaro Benjamin Huanca Grimaldez** · [LinkedIn](https://www.linkedin.com/in/alvaro-huancagb) · [GitHub](https://github.com/xBenyax) | Desarrollo (autor principal del repositorio) |
| **Wilson Otoya Elena** | Análisis |
| **Juan Victor Aliaga Monrroy** | Recursos |

