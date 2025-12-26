## Objetivo

Estandarizar el proceso de creación de videoclases y evaluaciones asociadas en el LMS de CertiCSS, garantizando trazabilidad del contenido, calidad pedagógica y reutilización eficiente de materiales.

## Herramientas utilizadas

- **YouTube** (cuenta institucional Google de DENADOI)
- **YouTranscripts** ([https://www.youtranscripts.com/es/](https://www.youtranscripts.com/es/))
- **ChatGPT** (para generación de banco de preguntas)
- **CertiCSS LMS**

## Flujo de trabajo paso a paso

### 1. Publicación del video de la clase

1. Exportar la clase grabada en formato final (MP4).    
2. Subir el video a **YouTube** usando la **cuenta institucional de Google de DENADOI**.
3. Configurar la visibilidad como **“No listado”**.
    - Esto permite incrustar el video en el LMS sin hacerlo público.
4. Copiar:
    - URL del video
    - Código **embed** (se usará más adelante en el LMS)

### 2. Transcripción del contenido

1. Acceder a: [https://www.youtranscripts.com/es/](https://www.youtranscripts.com/es/)    
2. Proporcionar el enlace de YouTube.
3. Generar la transcripción automática.
4. Exportar la transcripción en formato **.txt**.
5. Revisar rápidamente:
    - Corrección mínima de errores graves
    - No es necesario pulir estilo, solo legibilidad

📌 **Nota**: El texto se utiliza como base semántica para generar preguntas, no como material editorial.

### 3. Generación del banco de preguntas

1. Abrir ChatGPT.    
2. Cargar el archivo `.txt` con la transcripción.
3. Utilizar el **prompt estandarizado para creación de banco de preguntas**    
4. Generar el banco de preguntas (recomendado: ≥20 ítems).
5. Revisar:
    - Predominio de viñetas clínicas
    - Coherencia clínica
    - Correspondencia con los objetivos de la clase
6. Guardar el banco de preguntas en la sección QBanks de CertiCSS    

### 4. Creación de la actividad en CertiCSS

1. Ingresar al **panel administrativo de CertiCSS**.
2. Crear un nuevo evento.
	- Marcar la casilla **Evento de Registro Abierto**
	- Añadir el afiche de portada y el certificado plantilla
3. En el listado del eventos abiertos
    - Seleccionar **Gestionar LMS**

### 5. Creación de la videoclase

1. Dentro del LMS del evento:    
    - Crear una nueva **videoclase**
		1. Insertar el video utilizando el **código embed de YouTube**.
		2. Verificar:
	        - Reproducción correcta
	        - Que el video no sea público
	- Añadir examen
		- Usar el ID único del QBank (ejemplo: `O5W4YTK2`).
		- añadir el examen utilizando el formato tipo _shortcode_: `[O5W4YTK2 preguntas=5 aleatorio=si]`
			- Donde:
				- `O5W4YTK2` → ID único del banco de preguntas
				- `preguntas=5` → número de preguntas que el LMS extraerá
				- `aleatorio=si` → selección aleatoria desde el banco
