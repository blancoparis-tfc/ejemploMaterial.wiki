# Preparar el proyecto.

Aqui vamos a ver, como instalar.

## Instalar angular 2:

Voy a utilizar la herramienta, [cli-angular](https://cli.angular.io/). 

```
ng init
```

> Lo haremos dentro del directorio

La idea, ahora es compilar el proyecto y levantar el servidor para ver que funciona correctamente.

```
ng server
```

> Compila y lanza un servidor.

## Instalar angular 2- material

Ahora vamos a instalar la libreria de [Angular 2 material](https://github.com/angular/material2)

> Tambien se encuentra en beta.

### Instalamos los paquetes

Aqui vamos a instalar los paquetes.

```
npm install --save @angular2-material/core @angular2-material/button @angular2-material/card
```

> En la siguiente url [paquetes](https://www.npmjs.com/~angular2-material) , podemos ver los paquetes disponibles.

## Actualizar angular cli.

Como estamos trabajando con una versión beta, lo ideal es ir actualizando, para que alcance a la versión de angular 2 que nos interese.

### Actualizar la herramienta de ambito general

Esto sirve para actualizar la versión de angular cli.

```
npm uninstall -g angular-cli
npm cache clean
npm install -g angular-cli@latest
```
### Actualizar nuestro proyecto.

Estos comandos los utilizaremos para actualizar nuestro proyecto.

```
rm -rf node_modules dist tmp
npm install --save-dev angular-cli@latest
ng init
```