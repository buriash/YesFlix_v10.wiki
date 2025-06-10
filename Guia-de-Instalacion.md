# ⚙️ Guía de Instalación de YesFLix

Esta guía te ayudará a instalar y ejecutar YesFLix en modo local para desarrollo o pruebas. El proyecto se despliega mediante un archivo `.WAR` y requiere varias herramientas configuradas correctamente.

---

## 🧰 Requisitos Previos

Asegúrate de tener instaladas las siguientes herramientas:

- **Eclipse IDE** (recomendado: versión 2023-06 o superior)
- **Maven 3.2.3**
- **MySQL Workbench**
- **Lombok 1.18.38**
- **MySQL Connector/J 9.3.0**
- **JDK 11 o superior**

> ⚠️ Asegúrate de tener configurado correctamente el entorno JAVA (`JAVA_HOME`).

---

## 🗂️ Pasos para la Instalación

### 1. Clonar el Repositorio
git clone **https://github.com/tu-usuario/YesFLix.git**

### 2. Importar el Proyecto en Eclipse
1. Abre Eclipse.

1. Ve a File > Import > Maven > Existing Maven Projects.

1. Selecciona la carpeta del proyecto clonado.

1. Haz clic en Finish.

### 3. Configurar Lombok
1. Descarga lombok.jar desde: **https://projectlombok.org/download**

1. Ejecuta el JAR y selecciona el archivo eclipse.exe de tu instalación de Eclipse.

1. Reinicia Eclipse.

### 4. Configurar la Base de Datos
Abre MySQL Workbench.

Crea una base de datos para YesFLix:

sql
Copiar
Editar
CREATE DATABASE yesflix_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

(Opcional) Dejaremos el archivo SQL por si preferís importarlo.


## ▶️ Ejecutar en Modo Local
### Opción 1: Desde Eclipse (con Tomcat)
Configura Apache Tomcat en Eclipse.

Crea un nuevo servidor y agrega el proyecto YesFLix.

Inicia el servidor.

### Opción 2: Manualmente con Tomcat
Copia el archivo YesFLix.war a la carpeta webapps/ de tu instalación local de Tomcat.

Ejecuta el archivo startup.bat o startup.sh.

Abre el navegador en: http://localhost:8080/YesFLix

## ✅ Probar el Proyecto
Una vez desplegado:

Regístrate como nuevo usuario.

Agrega contenido: películas, series y canciones.

Accede a sus respectivas páginas y gestiona tu perfil.

## 🆘 Problemas Comunes
Problema: Error de conexión a la base de datos
Solución: Verifica que las credenciales y el nombre de la base estén correctos en application.properties.

Problema: Lombok no funciona
Solución: Asegúrate de haber ejecutado el instalador de Lombok y reiniciado Eclipse.

Problema: El WAR no se genera
Solución: Revisa los errores de compilación en la consola de Maven.