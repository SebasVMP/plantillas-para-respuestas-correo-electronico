# Respuestas de correo

Aplicación sencilla para encontrar y preparar respuestas de correo de la UNAM y la FES Aragón. Se elige un molde, se completan los datos que hagan falta y se genera un texto listo para copiar y pegar.

## Cómo iniciar

Necesitas Python instalado. Desde la carpeta del proyecto, abre PowerShell y ejecuta:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Después visita <http://127.0.0.1:8000>.

Para detener el servidor, vuelve a la ventana de PowerShell y presiona `Ctrl+C`.

## Cómo se usa

1. Busca una respuesta por nombre o filtra el repertorio por categoría.
2. Selecciona el molde y completa los campos que aparecen.
3. Presiona **Generar respuesta**. Los nombres de personas y empresas se muestran con iniciales en mayúscula.
4. Presiona **Copiar respuesta** y pégala en tu correo.

El texto generado es de solo lectura dentro de la página. La aplicación no envía correos y no guarda la información escrita en los campos; sirve únicamente para preparar y copiar la respuesta.

## Archivos del proyecto

```text
plantillacorreo/
├── app.py
├── requirements.txt
└── templates/
    ├── index.html
    └── imagenes/
        ├── logo fes.png
        └── logo unam.png
```

- `app.py` inicia Flask en el puerto `8000`, muestra la página y sirve los logotipos.
- `templates/index.html` contiene la interfaz, los estilos, las respuestas disponibles y el código JavaScript que genera y copia los textos.
- `templates/imagenes/` guarda los logotipos de la UNAM y la FES Aragón que aparecen en el encabezado.
- `requirements.txt` lista Flask, la dependencia necesaria para ejecutar el proyecto.

## Editar los moldes

Las respuestas están dentro de la lista `templates` en `templates/index.html`. Cada molde tiene un título, una categoría y el texto que se va a generar. Los campos que la persona usuaria debe completar están escritos entre corchetes dobles, por ejemplo `[[NOMBRE]]` o `[[nombre de la empresa]]`.

Al añadir o quitar un campo, revisa también `placeholderLabels` en el mismo archivo para que aparezca con una etiqueta clara en la interfaz. Si agregas un molde, procura conservar el formato del texto para que sus saltos de línea se copien correctamente.
