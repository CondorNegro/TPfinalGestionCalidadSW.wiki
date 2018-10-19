#Pasos Jenkins.

1. docker pull jenkins/jenkis:lts
2. docker run -p 8080:8080 -p 50000:50000 jenkins/jenkis:lts
3. Entrar a localhost:8080
4. Sacar clave de iniciacion de container del docker.
5. Instalar plugins sugeridos
6. Siguiente paso: crear usuario admin, pwd, full name, email. Guardar y continuar.
7. Solicita jenkins URL. Dejar localhost.
8. Click en FreeStyle Project. Asignar nombre y click en OK.
9. En Source Code Management, click en Git. Poner URL del repo de git y la branch.
10. Configurar Build Triggers. Click en Poll SCM (Build por tiempo). En schedule, escribir: H/15 * * * * (periodico cada 15 min).
11. Configurar Build. Seleccionar Invoke Gradle Script.  En la opción use Gradle Wrapper, escribir en Tasks: "build"
12. Tildar Make gladew executable y Use Gradle Wrapper.
13. Escribir mail. Dar en OK.
