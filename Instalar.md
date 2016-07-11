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

### Establecer el paquete en angular-cli

*angular-cli-build.js*
``` javascript
 // Angular-CLI build configuration
// This file lists all the node_modules files that will be used in a build
// Also see https://github.com/angular/angular-cli/wiki/3rd-party-libs

/* global require, module */

var Angular2App = require('angular-cli/lib/broccoli/angular2-app');

module.exports = function(defaults) {
  return new Angular2App(defaults, {
    vendorNpmFiles: [
      'systemjs/dist/system-polyfills.js',
      'systemjs/dist/system.src.js',
      'zone.js/dist/**/*.+(js|js.map)',
      'es6-shim/es6-shim.js',
      'reflect-metadata/**/*.+(ts|js|js.map)',
      'rxjs/**/*.+(js|js.map)',
      '@angular/**/*.+(js|js.map)',
      '@angular2-material/**/*'
    ]
  });
};

```

> Al final simplemente añadimo la linea *'@angular2-material/**/*'*, al final del array.

### Configurar SystemJs

Indicar donde se encuentra el paquete, para recuperar el paquete.

```javascript
const map: any = {
   '@angular2-material': 'vendor/@angular2-material'
};
```

Ahora le indicamos a system donde buscar los paquetes, a system js y coincidiran con los diferentes paquetes.

```javascript
const materialPkgs: string[] = [
  'core',
  'button',
  'card'
];

materialPkgs.forEach((pkg) => {
  packages[`@angular2-material/${pkg}`] = {main: `${pkg}.js`};
});
```

Ejemplo de configuración [systemjs.ts](https://github.com/blancoparis-tfc/ejemploMaterial/blob/master/src/system-config.ts)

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