# Documentación del sitio web Taller GitHub

## Introducción
El sitio web **Taller GitHub** está diseñado para enseñar a los estudiantes los conceptos básicos de GitHub, incluyendo control de versiones, colaboración en proyectos y automatización con GitHub Actions. Utiliza tecnologías modernas como **Bootstrap** para el diseño responsivo y **SweetAlert2** para interacciones dinámicas.

---

## Estructura del sitio
El sitio está dividido en las siguientes secciones principales:

### 1. **Inicio**
- Página principal que introduce el propósito del sitio.
- Contiene una descripción breve de GitHub y los recursos disponibles.

### 2. **Módulos**
El sitio incluye cuatro módulos educativos:
- **Módulo 1: Introducción**  
  Explica qué es GitHub y por qué es importante.
- **Módulo 2: Control de versiones**  
  Enseña cómo usar Git para gestionar cambios en el código.
- **Módulo 3: Colaboración**  
  Detalla cómo trabajar en equipo utilizando GitHub.
- **Módulo 4: Automatización**  
  Introduce GitHub Actions para automatizar tareas repetitivas.

### 3. **Recursos**
- Sección dedicada a guías, ejercicios prácticos y videos tutoriales.

### 4. **Formulario de contacto**
- Permite a los usuarios enviar preguntas o comentarios.
- Incluye validación de campos y mensajes dinámicos con **SweetAlert2**.

---

## Tecnologías utilizadas
- **HTML5**: Para la estructura del sitio.
- **CSS3**: Para estilos personalizados.
- **Bootstrap 5**: Para diseño responsivo y componentes predefinidos.
- **SweetAlert2**: Para mostrar alertas estilizadas.
- **GitHub Actions**: Para automatización de análisis con SonarCloud.

---

## Funcionalidades destacadas
### Barra de navegación
- Incluye enlaces a todas las secciones y módulos.
- Diseño responsivo con menú desplegable.

### Validación del formulario
- Verifica que todos los campos estén completos antes de enviar.
- Muestra mensajes de éxito o error utilizando **SweetAlert2**.

### Integración con SonarCloud
- Análisis automático del código fuente al realizar un push a las ramas `main` o `cambio-titulo-a`.
- Configuración mediante GitHub Actions.

---

## Cómo contribuir
1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/vzapata/TallerGitHub.git
   ```
2. **Crear una nueva rama**:
   ```bash
   git checkout -b nombre-de-tu-rama
   ```
3. **Realizar cambios**:
   - Edita los archivos HTML, CSS o YAML según sea necesario.
4. **Hacer un commit**:
   ```bash
   git commit -m "Descripción de los cambios realizados"
   ```
5. **Subir los cambios**:
   ```bash
   git push origin nombre-de-tu-rama
   ```
6. **Crear un Pull Request** en GitHub.

---

## Contacto
Si tienes preguntas o sugerencias, utiliza el formulario de contacto en el sitio web o envía un correo a **contacto@tallergithub.com**.

---

## Licencia
Este proyecto está bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.
