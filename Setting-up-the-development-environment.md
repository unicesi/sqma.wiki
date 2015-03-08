1. Install the latest version of the Eclipse IDE for Java EE Developers and the JBoss AS Tools plug-in for Eclipse.

2. Download JBoss AS 7.1.1 final and setup runtime in the Eclipse IDE.
* Ir al sitio http://jbossas.jboss.org/downloads y descargar la versión 7.1.1
* Luego ir a Eclipse -> Window -> Show view -> Other… 
* En la ventana que se abre, seleccionar Server->“Servers”
* Aparece la vista Servers.
* Clic derecho, New->Server
* En la ventana que aparece seleccionar JBoss Community-> JBoss AS 7.1
* Siguiente hasta finalizar. El Nuevo servidor aparece en la vista.

3. Create PostgreSQL 9 JDBC4 driver in JBoss 7.1.1 
* Descargar el driver (JDBC4) en https://jdbc.postgresql.org/download.html
* Pegar el archivo en la carpeta standalone/deployments
* (ver ref: http://stackoverflow.com/questions/12403428/how-to-connect-jboss-as-7-1-1-with-postgresql)
* Al parecer, también es necesario (para la posterior configuración del datasource) crear la carpeta postgres/main en la ruta modules/org del directorio de instalación de jboss y poner el archivo allí. Generalmente hay que crear esa ruta.

4. Checkout the SVN repository 
* Tener el plug-in de Maven integration for Eclipse (m2e):
* Help->Install New Software
* En work with, seleccionar: Juno - http://download.eclipse.org/releases/juno
* En el filtro indicar “m2e” para filtrar el plug-in. Seleccionar e instalar.
* Instalar SVN Subversion SVN Team Provider usando el mismo procedimiento
* Instalar un conector de SVN con Maven (subversive integration for the m2eclipse project) por la misma pantalla. Agregar el url http://community.polarion.com/projects/subversive/download/integrations/update-site/
* Una vez instalado todo, ir a la perspectiva de SVN Repository Exploring y abrir el repositorio (http://sqma.googlecode.com/svn/) (New->Repository Location)
* Navegar hasta trunk->sqma 3, clic derecho y elegir “Check out as Maven Project…”
* Seguir los pasos del asistente. El proyecto quedará en la perspectiva Java EE así:

5. Install PostgreSQL 9 and set postgres user password to ‘postgres’.
* Descargar el instalador en http://www.enterprisedb.com/products-services-training/pgdownload
* Instrucciones de instalación (es un wizard) en http://www.enterprisedb.com/docs/en/9.3/pginstguide/PostgreSQL_Installation_Guide-07.htm#TopOfPage
* Durante la instalación establecer el password en ‘postgres’

6. Create a database named sqma.
* Abrir pgAdminIII
* Doble clic en el servidor que se desea crear la BD (En nuestro caso, Postgresql 9.0), ingresar la contraseña (postgres).
* Navegar hasta Databases
* Clic derecho -> Nueva BD
* Ingresar la información requerida (nombre: sqma)

7. Restore database backup.
* Una vez creada la bd, Navegar hasta la bd, clic derecho -> restore
* Seleccionar el archivo de backup
* Clic en restore

8. Create a datasource in standalone.xml JBoss AS 7 (java:jboss/datasources/sqmaDS)
* Abrir la consola web de Jboss :
  i) En la vista Servers (Eclipse) clic derecho en el servidor Jboss (debe estar iniciado) - > show in -> Web Management Console
  ii) Es posible que haya que ejecutar el add-user.sh por primera vez para tener un usuario para administrar la consola. En nuestro caso se agregó el usuario julianc/sqma como administrador.
* Crear el archivo module.xml en la ruta de jboss que se dijo anteriormente
* Seguir las instrucciones de este enlace: http://blog.xebia.com/2011/07/19/developing-a-jpa-application-on-jboss-as-7/
* Que básicamente consisten en llenar el archivo module.xml, modificar el archivo standalone.xml, ir a la consola de administración de Jboss y configurar el ds.
`Name: sqmaDS
JNDIName: java:jboss/datasources/sqmaDS
url: jdbc:postgresql://localhost:5432/sqma
usuario: postgres, clave: postgres`

9. Compile main Maven project.
* Subir el jboss
* Luego en el servidor: “add and remove” y agregar el proyecto sqma.ear

10. Run EAR file in JBoss AS server using Eclipse.