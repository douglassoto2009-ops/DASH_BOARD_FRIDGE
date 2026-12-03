# KD Smart Home

KD Smart Home es un panel doméstico en español pensado para un iPad en la cocina. Reúne la agenda familiar, el clima, un reloj mundial, un temporizador y la lista de compras en una sola pantalla.

**[Abrir el panel en GitHub Pages](https://douglassoto2009-ops.github.io/DASH_BOARD_FRIDGE/)**

## Funciones

| Función | Qué puedes hacer |
| --- | --- |
| Agenda | Consultar el calendario mensual, navegar entre meses y ver los eventos de un día. |
| Clima | Consultar las condiciones actuales y el pronóstico de siete días para San Pedro Sula, Honduras. |
| Reloj mundial | Ver la hora de varias ciudades y elegir cuál aparece en el panel principal. |
| Temporizador de cocina | Ajustar la duración, iniciar, pausar o reiniciar la cuenta regresiva y recibir una alerta al terminar. |
| Lista de compras | Agregar productos frecuentes o personalizados, tacharlos y sincronizar la lista con Google Sheets si está configurado. |
| Apariencia | Cambiar entre tema claro y oscuro y elegir un color de acento. |

## Primeros pasos

1. Abre el panel desde Safari en el iPad o desde tu navegador.
2. En el iPad, puedes usar **Compartir → Agregar a pantalla de inicio** para abrirlo desde un icono.
3. Si tienes la clave del conector de Google de esta instalación, ingrésala en **Ajustes**. La lista de compras también funciona en modo local y se guarda en el navegador.

## Ejecutar en local

El panel usa HTML, CSS y JavaScript. Todo el código de la interfaz está en [index.html](index.html) y no requiere instalar dependencias ni compilar. Con Git y Python 3 puedes levantar un servidor local:

```sh
git clone https://github.com/douglassoto2009-ops/DASH_BOARD_FRIDGE.git
cd DASH_BOARD_FRIDGE
python3 -m http.server 8000
```

Abre [http://localhost:8000](http://localhost:8000). Las preferencias, los datos guardados y la clave se almacenan por origen, así que el navegador mantiene por separado lo guardado en local y en GitHub Pages.

## Fuentes de datos

- **Open-Meteo** proporciona el clima de San Pedro Sula. La zona horaria de referencia del panel es `America/Tegucigalpa`.
- **WorldTimeAPI** proporciona la hora de red. Si no hay una hora de red disponible, el panel puede usar el reloj del dispositivo.
- **Google Calendar** proporciona los eventos. El panel admite una consulta directa si está configurada y un respaldo mediante Google Apps Script.
- **Google Apps Script y Google Sheets** permiten sincronizar la lista de compras con una hoja configurada. El código del conector se mantiene fuera de este repositorio.

## Reportar un problema

Abre una [incidencia en GitHub](https://github.com/douglassoto2009-ops/DASH_BOARD_FRIDGE/issues/new) con el dispositivo, el navegador y los pasos para reproducir el problema. Omite claves de acceso y datos privados de tu agenda o lista.

## Licencia

El repositorio aún no declara una licencia de software.
