Addventure: Aprendizaje Matemático Interactivo

Addventure es una aplicación educativa desarrollada en Python con interfaz gráfica que combina elementos de gamificación y aprendizaje adaptativo para reforzar habilidades matemáticas en niños y adolescentes. El usuario crea un personaje, elige su nivel de habilidad y avanza a través de niveles temáticos con preguntas de lógica y razonamiento matemático, desde lo más básico hasta desafíos complejos.

Estructura del Proyecto
addventure/
│
├── main.py                 # Menú principal con animaciones y transiciones
├── win_form.py             # Formularios de registro e inicio de sesión
├── win_canvas.py           # Sistema de niveles y evaluación interactiva
├── assets/                 # Imágenes del menú principal (fondo, título, botón)
├── usuarios.json           # Base de datos local de usuarios registrados
├── progreso.json           # Registro del progreso por usuario y nivel
├── usuario_activo.txt      # Almacena temporalmente el nombre del usuario activo
└── README.txt              # Este archivo

Instrucciones de Ejecución

Requisitos previos:
- Python 3.8 o superior

1. Clonar o descargar el proyecto
   Asegúrate de mantener la estructura de carpetas, especialmente la carpeta "assets/".

2. Instalar dependencias
   Abre una terminal en la carpeta del proyecto y ejecuta:
      pip install pillow
   (tkinter viene incluido con Python, no requiere instalación adicional)

3. Ejecutar la aplicación
   Desde la terminal, en la raíz del proyecto, ejecuta:
      python main.py

   Esto iniciará el menú principal con efectos de fade-in/fade-out y te permitirá:
   - Registrar un nuevo héroe (usuario)
   - Iniciar sesión si ya tienes una cuenta
   - Acceder al portal de niveles y comenzar tu aventura matemática

Integrantes del Equipo y Roles

- Charly: Encargado de los negocios y finanzas de la app
- Alejandro: Desarrollo del código (backend y lógica)
- Diego: Desarrollo del código (interfaz y funcionalidades)
- Pedro: Diseño visual de la aplicación (UI/UX)
- Adrián: Diseño visual y pruebas de calidad (testing)

 Características Principales
 
- Registro e inicio de sesión de usuarios con persistencia en JSON
- Cinco niveles progresivos de dificultad matemática
- Retroalimentación inmediata con explicaciones didácticas
- Guardado automático del progreso por usuario
- Interfaz visual atractiva con temática de aventura medieval
- Animaciones suaves en las transiciones entre ventanas

Notas Adicionales

- El archivo "usuario_activo.txt" se genera temporalmente al iniciar sesión.
- Todos los datos se almacenan localmente; no se requiere conexión a internet.
- Las imágenes en la carpeta "assets/" deben estar presentes para que el menú principal se muestre correctamente.

