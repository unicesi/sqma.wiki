1. Install the latest version of the Eclipse IDE for Java EE Developers, and the JBoss AS Tools and Maven Integration for Eclipse plug-ins. Also install the Maven SCM Handler for EGit plug-in.

2. Download JBoss AS 7.1.1 final and setup runtime in the Eclipse IDE.

  - Go to http://jbossas.jboss.org/downloads and download version 7.1.1
  - Go to Eclipse -> Window -> Show view -> Other...
  - In the popup window select Server -> Servers
  - In the Servers View, right click and select New -> Server
  - Select JBoss Community -> JBoss AS 7.1

3. Create PostgreSQL 9 JDBC4 driver in JBoss 7.1.1.

  - Download JDBC driver from https://jdbc.postgresql.org/download.html
  - Paste the jar file in <JBoss-AS-installation-folder-path>/standalone/deployments (see: http://stackoverflow.com/questions/12403428/how-to-connect-jboss-as-7-1-1-with-postgresql)
  - Apparently, it is also necessary (for the later configuration of the datasource) to create the folder postgres/main inside the folder <JBoss-AS-installation-folder-path>/modules/org and paste the JDBC jar there too.

4. Clone the repository.

  - Copy the repository URL in the clipboard: `https://github.com/unicesi/sqma`
  - In Eclipse, open the GIT perspective and right-click inside the left panel (Git Repositories), then click in the popup option Paste Repository Path or URI.
  - Fill the text fields in the emergent window (you can skip the port field) and click Next.
  - Select the master branch and click Next.
  - Provide a directory for the repository and click Finish.

5. Import the projects from the cloned repository as existing Maven projects into your workspace. Right click over the cloned repository and select the option Import Maven Projects... You have to manually checkout the project _db_ that contains the database backup file.

6. Install PostgreSQL 9 and set postgres user password to `postgres`.

  - Download the installer from http://www.enterprisedb.com/products-services-training/pgdownload
  - Installation instructions available at http://www.enterprisedb.com/docs/en/9.3/pginstguide/PostgreSQL_Installation_Guide-07.htm#TopOfPage
  - During the installation process set the password to `postgres`.

6. Create a database named sqma.

  - Open pgAdminIII.
  - Double click on the server Postgresql 9.0 and enter the password (postgres).
  - Navigate to Databases
  - Right click -> New Database
  - Enter required information (name: sqma)

7. Restore database backup.

  - Once the database is created, navigate to it, right click and select Restore.
  - Select the backup file
  - Clic en restore

8. Create a datasource in standalone.xml JBoss AS 7 (java:jboss/datasources/sqmaDS)

  - Open the Jboss Web Management Console:
    i) In the Servers view, right click over the server (you should start it first) - > Show in -> Web Management Console.
    ii) You may need to execute the add-user.sh file to create a user in the server. For example julianc/sqma as administrator.
  - Create the file module.xml
  - Follow these instructions: http://blog.xebia.com/2011/07/19/developing-a-jpa-application-on-jboss-as-7/  
    ```
    Name: sqmaDS  
    JNDIName: java:jboss/datasources/sqmaDS  
    url: jdbc:postgresql://localhost:5432/sqma  
    user: postgres  
    password: postgres  
    ```

9. Compile main Maven project.

  - Start the JBoss AS
  - Deploy the sqma.ear project

10. Run EAR file in JBoss AS server using Eclipse.