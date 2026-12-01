# Monitor Inteligente de Ergonomía ML

Laboratorio #8 · Taller de Desarrollo de Aplicaciones con Machine Learning (SENATI – Seminario IA 502).

Aplicación web que detecta la postura frente a la computadora en tiempo real con la cámara web,
usando un modelo de **Teachable Machine** exportado a **TensorFlow.js**. Todo se procesa en el
navegador: ningún video sale del equipo.

## Qué hace

- **Semáforo**: verde (postura correcta), rojo (mala postura), amarillo (ausente / sin certeza).
- **Probabilidades** de las 3 clases en vivo (`POSTURA CORRECTA`, `MALA POSTURA`, `AUSENTE`).
- **Contador de alertas**: suma +1 cuando la mala postura dura **3 s seguidos** (una vez por episodio).
- **Alerta por voz** (SpeechSynthesis) que se puede activar o desactivar.
- Detecta solo si el modelo es **Image** o **Pose** leyendo `metadata.json`; con un modelo Pose
  usa PoseNet y dibuja el esqueleto sobre la cámara.

## Estructura

```
monitor-ergonomia/
├── index.html
└── my_pose_model/
    ├── model.json
    ├── metadata.json
    └── weights.bin
```

## Ejecutar en local

1. Abre la carpeta en VS Code.
2. Clic derecho en `index.html` → **Open with Live Server**.
3. Pulsa **Iniciar monitoreo** y acepta el permiso de la cámara.

> No funciona abriendo el archivo con doble clic (`file://`): el navegador bloquea la carga del modelo.

## Tecnologías

TensorFlow.js 1.3.1 · @teachablemachine/image 0.8 · @teachablemachine/pose 0.8 · HTML/CSS/JS.

## Autor

Josue del Río Montoya – ID 1467745 · Ingeniería de Software con Inteligencia Artificial · SENATI.
