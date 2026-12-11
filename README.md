# 3er Examen Parcial Práctico - Plataforma Excel e IA Generativa

**Proyecto:** `Exa_3er-ReyesGarciaMax_12_12_IS`  
**Tecnologías:** Java (JSP / JDBC), MySQL, HTML5, CSS3  
**Modelo aplicado:** MVC adaptado a JSP (`ConexionBD` + vistas `.jsp` + controladores `.jsp`)

## Requerimientos implementados
- **RF01:** Login de usuario Administrador (`login.jsp`, `validarLogin.jsp`) y catálogo público de cursos, tips y consejos con imágenes cargadas desde MySQL (`index.jsp`).
- **RF02:** Formulario web de 3 campos (`panelAdmin.jsp` -> `guardarContenido.jsp`) para registrar nuevos contenidos en la base de datos y consulta del listado completo de contenidos registrados.

## Instrucciones rápidas de ejecución
1. Importa `database/examen_ia_excel.sql` en tu servidor MySQL (XAMPP / phpMyAdmin / MySQL Workbench).
2. Verifica las credenciales en `src/main/java/com/universidad/examen/ConexionBD.java` (`root` sin contraseña por defecto).
3. Copia el driver `mysql-connector-j` (`.jar`) dentro de `WebContent/WEB-INF/lib/`.
4. Despliega la carpeta `WebContent` en Apache Tomcat desde VS Code.
5. Credenciales de prueba Administrador:
   - **Correo:** `admin@universidad.edu.mx`
   - **Contraseña:** `Admin123*`
