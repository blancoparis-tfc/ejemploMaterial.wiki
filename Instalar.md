# Preparar el proyecto.

Aqui vamos a ver, como instalar.

## Instalar angular 2:

Voy a utilizar la herramienta, [cli-angular](https://cli.angular.io/). 

```
ng init
```
> Lo haremos dentro del directorio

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