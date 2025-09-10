# Contenerización de una API de Machine Learning con Docker

Este repositorio contiene un proyecto completo para entrenar un modelo de clasificación, exponerlo a través de una API REST con Flask y contenerizar toda la aplicación con Docker.

## Objetivo del Proyecto
El objetivo es demostrar el flujo de trabajo completo desde el entrenamiento de un modelo de Machine Learning hasta su despliegue como un servicio web escalable y portable utilizando contenedores de Docker.

## Archivos del Repositorio
- **train_model.py**: Script de Python para entrenar un modelo `RandomForestClassifier` con el dataset "Wine" de scikit-learn y guardarlo como `modelo.pkl`.
- **modelo.pkl**: Archivo binario que contiene el modelo ya entrenado. Se genera al ejecutar `train_model.py`.
- **app.py**: Aplicación Flask que carga `modelo.pkl` y crea una API con dos endpoints:
  - `/`: Muestra un mensaje de bienvenida.
  - `/predict`: Acepta peticiones POST con datos en JSON y devuelve una predicción.
- **requirements.txt**: Archivo que lista todas las dependencias de Python necesarias para el proyecto.
- **Dockerfile**: Contiene las instrucciones para construir la imagen de Docker que ejecutará la aplicación.
- **README.md**: Esta guía.

## Flujo de Trabajo Profesional (Buenas Prácticas)
Para mantener el proyecto limpio, reproducible y alineado con las prácticas estándar de la industria, se recomienda encarecidamente utilizar un entorno virtual y un archivo `.gitignore`.

### 1. Entorno Virtual
Un entorno virtual aísla las dependencias de tu proyecto, evitando conflictos con otros proyectos en tu misma máquina.

#### a. Crear el entorno virtual (usando venv, incluido en Python):
```bash
# Navega a la carpeta de tu proyecto, version de python utilizada python 3.11.13
python -m venv .venv
```
o
```bash
# En Linux, version de python utilizada python 3.11.13
python3.11 -m venv .venv
```
#### b. Activar el entorno:
- En Windows (PowerShell):
```bash
.venv\Scripts\Activate.ps1
```

- En macOS/Linux:
```bash
source .venv/bin/activate
```

#### c. Instalar dependencias:
Una vez activado el entorno, instala las librerías necesarias. Éstas quedarán únicamente dentro de `.venv`.
```bash
pip install -r requirements.txt
```

### 2. Archivo .gitignore
Este archivo le indica a Git qué archivos y carpetas debe ignorar para no subirlos al repositorio de GitHub. Crea un archivo llamado `.gitignore` en la raíz del proyecto con el siguiente contenido:
```plaintext
# Entorno Virtual
.venv/
venv/
env/

# Archivos de caché de Python
__pycache__/
*.pyc
*.pyo
*.pyd

# Archivos de configuración de IDEs
.vscode/
.idea/

# Modelo de Machine Learning (Opcional)
# En proyectos grandes, los modelos no se suben al repo.
# Para este ejercicio, es posible que sí necesites subirlo.
# Descomenta la línea de abajo para ignorarlo.
# *.pkl
```

## Instrucciones de Uso
Sigue estos pasos para construir y ejecutar el proyecto en tu máquina local.

### Prerrequisitos
- Tener Docker instalado y en ejecución.
- (Opcional, para desarrollo local) Tener Python 3.11 instalado.

### Paso 0: Preparar el Entorno Local (Recomendado)
Antes de nada, sigue las indicaciones de la sección "Flujo de Trabajo Profesional" para configurar tu entorno virtual e instalar las dependencias localmente. Esto es útil para ejecutar `train_model.py` y generar el archivo `modelo.pkl`.

### Paso 1: Clonar el Repositorio
Si estuvieras usando git, clonarías el repositorio. En este caso, solo asegúrate de tener todos los archivos en la misma carpeta, incluyendo el `modelo.pkl` recién generado con el siguiente comando.

```bash
# (Una vez activado el entorno virtual)
python train_model.py
```

### Paso 2: Construir la Imagen de Docker
Abre una terminal o línea de comandos en la carpeta raíz del proyecto (donde se encuentra el `Dockerfile`) y ejecuta el siguiente comando. Esto leerá el `Dockerfile` y creará una imagen llamada `ml-wine-api`.
```bash
docker build -t ml-wine-api .
```

### Paso 3: Ejecutar el Contenedor
Una vez que la imagen se haya construido exitosamente, ejecuta el siguiente comando para iniciar un contenedor a partir de la imagen.
```bash
docker run -p 5000:5000 ml-wine-api
```

- `run`: Es el comando para crear e iniciar un nuevo contenedor.
- `-p 5000:5000`: Mapea el puerto 5000 de tu máquina local al puerto 5000 del contenedor, donde la aplicación Flask está escuchando.
- `ml-wine-api`: Es el nombre de la imagen que quieres usar.

Si todo va bien, verás la salida de Gunicorn en tu terminal, indicando que el servidor está en marcha.

### Validación y Pruebas
Con el contenedor en ejecución, puedes probar la API utilizando `curl` o una herramienta como Postman.

#### Prueba del Endpoint Raíz (/)
Abre otra terminal y ejecuta:
```bash
curl http://localhost:5000/
```

Deberías recibir la siguiente respuesta:
```json
{
  "message": "Bienvenido a la API de Clasificación de Vinos. Usa el endpoint /predict para obtener una predicción."
}
```

#### Prueba del Endpoint de Predicción (/predict)
Para este endpoint, necesitas enviar una petición POST con los datos de un vino en formato JSON. El modelo espera 13 características. Ejecuta el siguiente comando `curl`:
```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{"features": [14.23, 1.71, 2.43, 15.6, 127, 2.8, 3.06, 0.28, 2.29, 5.64, 1.04, 3.92, 1065]}' \
http://localhost:5000/predict
```

La respuesta esperada para estos datos de entrada es:
```json
{
  "prediction": "class_0"
}
```

¡Y listo! Con esto hemos contenerizado y desplegado nuestra API de Machine Learning exitosamente.