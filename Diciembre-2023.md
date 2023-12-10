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

