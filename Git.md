# Este apartado registra los pasos a seguir para subir un proyecto a GIT

## Crear .gitignore

Este archivo evitará subir archivos innecesarios al repositorio. Esto evita tener archivos basura.

Ejecutamos el siguiente código en la consola de Visual Studio

```
dotnet new gitignore
```

## Evitar mensajes Warnign al añadir archivos al stash
```
git config core.autocrlf true
```
