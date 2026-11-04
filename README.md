# Firma sobre documento

Una página web para quitar el fondo a una firma (o usar una foto de la firma ya recortada) y ponerla encima de un documento. Funciona con **imágenes** (JPG, PNG) y con **PDF**.

El documento que entra es el que sale: si cargas un PDF, guardas un PDF; si cargas un JPG, guardas un JPG.

## Lo que necesitas

- Un ordenador con Chrome, Edge, Firefox o Safari.
- **Nada que instalar.**
- Copiar la carpeta entera del proyecto. Dentro están `firmar.html` y una carpeta `lib/`: tienen que ir juntas.

## Paso a paso

### 1. Abre la herramienta

Haz doble clic en `firmar.html`. Se abrirá en el navegador.

### 2. Elige la foto de la firma

En el panel de la izquierda, sección **1 · Escritura o firma**, pulsa **Elegir imagen o foto** y selecciona la foto donde se ve la firma.

- Si la foto tiene fondo blanco o de color, deja marcada la casilla **Quitar el fondo automáticamente**: el papel se vuelve transparente y solo queda el trazo.
- Si la foto ya es un PNG con fondo transparente, desmárcala: se usará tal cual.
- Si el fondo no se quita del todo, mueve el deslizador **Ajuste del fondo** hasta que quede bien.

### 3. Elige el documento

En la sección **2 · Documento**, pulsa **Elegir imagen o PDF** y selecciona:

- una imagen (JPG o PNG), o
- un PDF.

Si es un PDF con varias páginas, usa las flechas **◀ ▶** para moverte. La firma se coloca en la página que estés viendo.

### 4. Coloca la firma

La firma aparece en el centro del documento.

- **Mover**: arrástrala con el ratón o con el dedo.
- **Cambiar el tamaño**: arrastra el cuadradito azul de la esquina inferior derecha. Mantiene las proporciones.
- **Colocarla exacta**: escribe los números en **X**, **Y** y **Ancho**. En un PDF están en milímetros; en una imagen, en píxeles.
- **Borrar una firma**: pulsa la **✕** roja de su esquina superior derecha, o el botón **Quitar este recorte**.
- **Añadir otra firma**: vuelve a la sección 1 y elige otra imagen. Puedes tener varias.

### 5. Guarda

Pulsa **Guardar documento firmado**. Se descargará un archivo con el mismo formato que cargaste, con `_firmado` añadido al nombre original.

### 6. Revisa el informe

Debajo aparece el **Control de metadatos**, que compara el original con el guardado:

| Veredicto | Qué significa |
|---|---|
| **APROBADA** | Todo en orden. |
| **REVISAR** | Hay algo que conviene mirar. |
| **SOSPECHOSA** | Hay señales claras de retoque. |

Pulsa **Copiar reporte** si quieres pegarlo en un correo o en un informe.

## Si algo no funciona

- **"El PDF está protegido con contraseña"**: quítale la contraseña al PDF y vuelve a cargarlo.
- **El PDF no se abre**: asegúrate de que la carpeta `lib/` está al lado de `firmar.html`. Si has movido el HTML suelto, vuelve a copiar la carpeta completa.
- Firmar imágenes funciona siempre; solo el PDF necesita la carpeta `lib/`.
