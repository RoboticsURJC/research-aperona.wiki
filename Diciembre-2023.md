**10 - Diciembre**

**- Aprendiendo Angular: Bootstrapping**

Comenzamos con el tutorial de [AngularJS](https://docs.angularjs.org/tutorial/step_00) para aprender a crear una web app en dicho framework.

Antes que nada, se necesitará tener "npm" instalado, por lo que, para obtenerlo, se deberá ejecutar el comando

```bash
npm install
```

Y en el fichero index.html introducimos el siguiente código:

```html
<!doctype html>
<html lang="en" ng-app>
<head>
  <meta charset="utf-8">
  <title>My HTML File</title>
  <link rel="stylesheet" href="lib/bootstrap/dist/css/bootstrap.css" />
  <script src="lib/angular/angular.js"></script>
</head>
<body>

<p>Nothing here {{ 'yet' + '!' }}</p>

</body>
</html>
```
Ahora, analizaremos algunas partes del código:

- <html ng-app>: Marca el elemento html que AngularJS debe considerar como el elemento raíz de nuestra solicitud. Esto ayuda a que AngularJS interprete si toda la página HTML o solo un trozo de esta deba ser tratada.

- angular.js script tag:
```html
<script src="lib/angular/angular.js"></script>
```
Descarga el script de angularjs. Cuando angularJS se ejecute, buscará por la directiva ngApp. Si AngularJS encuentra la directiva, iniciará la aplicación siendo la raíz el elemento en el que se definió la directiva ngApp


**- Aprendiendo Angular: Plantilla estática**

Ahora, crearemos una plantilla puramente estática en HTML, introduciendo el siguiente código en index.html:

```html
<ul>
  <li>
    <span>Nexus S</span>
    <p>
      Fast just got faster with Nexus S.
    </p>
  </li>
  <li>
    <span>Motorola XOOM™ with Wi-Fi</span>
    <p>
      The Next, Next Generation tablet.
    </p>
  </li>
</ul>
```

Asimismo, para utilizar plantillas más dinámicas y elaboradas, logrando una mayor profundidad en la app, deberemos utilizar Angular


**- Aprendiendo Angular: Partes de la app**

Una vez abrimos nuestra aplicación con el framework de Angular, veremos los siguientes ficheros en src:

- **app.component.css**: Hoja de estilos del componente (Recordemos que en Angular se trabaja con componentes)
- **app.component.html**: Elemento html del componente
- **app.component.spec.ts**: Para realizar pruebas en Angular
- **app.component.ts**: Donde vamos a agregar el código TypeScript del componente
- **app.module.ts**

Asimismo, como podemos observar, un componente en Angular está formado por archivo css, archivo html y código JavaScript de tipo TypeScript

Vamos a observar el código index.html que nos viene por defecto:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>MiPrimeraApp</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

Lo más característico aquí es la llamada al componente app mediante: **<app-root>**, el cuál llamará al código html de **app.component.html**

Además, este componente estará creado en el fichero **app.component.ts**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, RouterOutlet],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
```

Siendo **selector** la etiqueta con la que vamos a "invocarlo" en nuestro fichero html y las urls a los ficheros a los que se tendrá que dirigir Angular para mostrar el código html y los estilos del componente.

Finalmente para concluir esta primera parte de introducción a Angular, si queremos añadir la carpeta node_modules, tendremos que hacer:

```bash
npm install
```
