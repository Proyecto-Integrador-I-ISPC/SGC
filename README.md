# AMMAIA

<img width="full" height="auto" alt="Gemini_Generated_Image_iarhd8iarhd8iarh" src="https://github.com/user-attachments/assets/c4960f5c-69af-49fd-985e-5ad2266c741d" />

## Descripción

AMMAIA es un proyecto desarrollado por un grupo de 6 profesionales apasionados por la tecnología. Somos una **consultora IT** especializada en:

- Desarrollo UX/UI  
- Programación web  
- Diseño de experiencias digitales  
- Desarrollo de aplicaciones interactivas  

Nuestro objetivo es ofrecer soluciones tecnológicas completas, desde la conceptualización del diseño hasta la implementación final, adaptándonos a las necesidades de cada cliente. Este repositorio centraliza los recursos y guías necesarias para instalar, configurar y probar los proyectos web que desarrollamos, sirviendo como punto de partida para desarrolladores y colaboradores.

---

## Instrucciones de instalación y uso

### Requisitos previos
Antes de instalar cualquier proyecto web, es recomendable contar con:

1. **Una computadora con algun SO como ser Windows, macOS o Linux**  
2. **Conexión a Internet** para descargar programas y recursos  
3. **Permisos de administrador** para instalar software en el equipo

---

### 1. Instalación de XAMPP

XAMPP es un paquete que facilita la instalación de **servidores locales** para probar sitios web en tu propia computadora.

1. Descargar XAMPP desde su página oficial: [https://www.apachefriends.org/es/index.html](https://www.apachefriends.org/es/index.html)  
2. Elegir la versión según tu sistema operativo y hacer clic en **Descargar**.  
3. Ejecutar el instalador y seguir los pasos:
   - Aceptar las condiciones de uso  
   - Seleccionar los componentes que deseas instalar (recomendado: Apache y MySQL)  
   - Elegir la carpeta de instalación (por defecto: `C:\xampp`)  
   - Finalizar la instalación  
4. Abrir el **Panel de Control de XAMPP** y arrancar los módulos:
   - **Apache** → servidor web  
   - **MySQL** → base de datos  

5. Probar que funciona:
   - Abrir un navegador y escribir: `http://localhost/`  
   - Debería aparecer la página de bienvenida de XAMPP  

---

### 2. Instalación de WordPress en XAMPP

WordPress permite crear sitios web dinámicos de manera sencilla.  

1. Descargar WordPress desde su sitio oficial: [https://es.wordpress.org/download/](https://es.wordpress.org/download/)  
2. Extraer el contenido del archivo descargado y copiarlo a la carpeta: C:\xampp\htdocs\nombre_de_mi_sitio
3. Crear una base de datos para tu sitio web:
- Abrir el navegador y entrar a: `http://localhost/phpmyadmin/`  
- Hacer clic en **Bases de datos** → Crear nueva base de datos (ejemplo: `wordpress_db`)  
4. Configurar WordPress:
- Abrir `http://localhost/nombre_de_mi_sitio/` en el navegador  
- Seguir el asistente de instalación:
  - Elegir idioma  
  - Conectar con la base de datos creada (nombre de la DB, usuario: `root`, sin contraseña por defecto)  
  - Crear usuario administrador del sitio  
5. Una vez completado, tu sitio estará activo en: `http://localhost/nombre_de_mi_sitio/`  

---

### 3. Uso general

- Para **iniciar tu sitio**, siempre arrancar XAMPP y activar Apache y MySQL.  
- Para **agregar contenido**, ingresar al panel de WordPress: http://localhost/nombre_de_mi_sitio/wp-admin
- Para **detener el sitio**, cerrar Apache y MySQL desde el Panel de Control de XAMPP.  
- Todos los archivos del proyecto se encuentran en la carpeta `htdocs`, donde se pueden modificar según necesidades.

---
