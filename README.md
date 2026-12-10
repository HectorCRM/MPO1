# Practicando con Git [![My Skills](https://skillicons.dev/icons?i=git)](https://skillicons.dev) & GitHub [![My Skills](https://skillicons.dev/icons?i=github)](https://skillicons.dev)

## Índice
- [Descripción](#descripción-books)
- [Comandos básicos utilizados](#comandos-básicos-de-git-gear)
- [Mejoras realizadas](#mejoras-arrow_up)
	- [Tabla](#en-rama-featuretabla)
	- [Footer](#en-rama-featurefooter)
- [Autor](#autor-man_student)

## Descripción :books:
Este repositorio nace con la finalidad de consolidar los conocimientos adquiridos sobre **Git** y **GitHub** en el *Módulo Profesional Optativo* del Grado Superior en Desarrollo de Aplicaciones Multiplataforma.  

## Comandos básicos de Git :gear:
Empecemos por el comando más básico de todos:
```bash
git config --global user.name "Tu nombre"
git config --global user.email email@ejemplo.com
```

Esto configurará el archivo **~/.gitconfig** o **~/.config/git/config** especifico de tu usuario.  
Una vez configurado el usuario ya podríamos iniciar un repositorio de Git en el directorio actual, esto generará la carpeta oculta **.git** para gestionar el control de versiones. Para hacerlo ejecutaremos:
```bash
git init
```

Ahora ya podemos empezar a trabajar en nuestro proyecto, aunque antes convendría tener en cuenta un par de detalles.  
En primer lugar asegurarnos de que estamos trabajando en la rama que nos interesa. Esto podemos saberlo ejecutando:
```bash
git branch
```

Esto, además de mostrarnos en que rama nos encontramos, nos mostrará las ramas existentes en el proyecto.  
Para cambiar a la que nos interesa podemos ejecutar:
```bash
git switch <Nombre de la rama>
```

O bien puede interesarnos crear una nueva. Esto podemos hacerlo con:  
```bash
git checkout -b <Nombre de la nueva rama>
```

Listo, ya estamos en la rama que nos interesa. Sólo queda tener en cuenta un detalle: si nuestro repositorio está sincronizado con un repositorio remoto, como GitHub, es recomendable sincronizar nuestro repositorio local con este antes de hacer nada. Ejecutaremos por tanto:
```bash
git pull
```

Ya esta, ahora nuestro repositorio local esta listo.  
Ahora conforme vamos trabajando podemos ir añadiendo nuestros archivos al area de preparación. Podemos hacerlo de forma individual con:
```bash
git add <Nombre archivo>
```

O bien añadir todos los archivos modificados de vez:
```bash
git add .
```

Hecho esto podemos confirmar los cambios con:
```bash
git commit -m "Mensaje descriptivo"
```

o bien con:
```bash
git commit -m "Titulo" -m "Descripción"
```

Ahora ya podemos sincronizar el repositorio local con el remoto. Primero deberemos haber conectado la carpeta del repositorio local con la url del remoto:
```bash
git remote add origin <URL del repositorio remoto>
```

Y la primera vez que hagamos push al remoto habra que ejecutar:
```bash
git push -u origin <nombre de la rama>
```

Las siguientes veces será mas sencillo, simplemente escribiremos:
```bash
git push
```

Y este es el resumen de los comandos mas básicos de Git.

## Mejoras :arrow_up:
### En rama feature/tabla
En esta rama se ha añadido una tabla con algunos comandos básicos de git. Se ha hecho pull-request y tras revisar su correccion se ha integrado en la rama principal.ç

### En rama feature/footer
En esta rama se ha trabajado sobre un footer para añadirlo a index.html. Se ha hecho pull-request y tras comprobar su corrección se ha integrado en la rama principal.

## Autor :man_student:
**Héctor Monroy Fuertes** - Estudiante de DAM.
