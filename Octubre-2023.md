## **- 20 Octubre**

### -> Aprendiendo JavaScript & Angular

![Imagen angular](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Octubre%202023/angularjs.jpg)


Comienzo a aprender el lenguaje **JavaScript** y el pertinente framework **AngularJS** mediante los siguientes recursos:

 - **JavaScript**:

     Libros:

      - Eloquent JavaScript
      - Javascript inspirate

     Paginas web:

      - https://developer.mozilla.org/es/docs/Web/JavaScript/Guide
      - https://www.theodinproject.com/paths/full-stack-javascript

 - **Angular**:

      - https://angular.io/tutorial


Aprendo los fundamentos del lenguaje JavaScript en torno a:

 - Control flow & errores
 - funciones
 - bucles 
 - operadores 
 - arrays -> Métodos avanzados de arrays


## **- 29 Octubre**

### -> Aprendiendo JavaScript & Angular

Continuo con mi formación en el lenguaje **JavaScript** y su framework **Angular** siguiendo el siguiente [microcurso](https://www.youtube.com/watch?v=sS90VVmBPcg)

Para comenzar un proyecto, nos dirigiremos a la carpeta donde queramos comenzar el proyecto e introduciremos el siguiente comando:

```bash
ng new nombre-app
```

Asimismo, indicamos algunos parámetros para la creación del proyecto:

```
?Would you like to add Angular routing? Yes
?Which stylesheet format would you like to use? CSS
```

De esta forma, nos generará el código suficiente para empezar a programar nuestro proyecto.

Abrimos el proyecto en nuestro IDE de confianza, en este caso voy a usar **JetBrains Webstorm**

Podemos ver que el la app del proyecto está separada en 6 ficheros:

- **app.component.css**
- **app.component.html**
- **app.component.spec.ts**
- **app.component.ts**
- **app.module.ts**
- **app-routing.module.ts**

TODO: AÑADIR IMAGEN FICHEROS


- En **app.component.ts** tendremos toda la lógica de componentes mediante TypeScript
- En **app.component.html** tendremos las vistas HTML
- En **app.component.css** tendremos la hoja de estilos


Por ejemplo, cambiamos en **app.component.ts** un componente y le editamos:

```TypeScript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'mydev-app';

  changeTitle(){
    this.title = 'changed';
  }
}
```

Además, podemos crear un componente llamado "product" con el comando:

```bash
ng g c components/product
```

Cada componente tiene los mismos ficheros que app


Creamos una carpeta de Models y creamos el fichero **product.model.ts**


```TypeScript
export interface Product {
  id : number
  title : string
  price : number
  images : string[]
}
```

Asimismo, editamos el **product.component.ts**

```TypeScript
import { Component , Input} from '@angular/core';
import { Product } from './../../models/product.model'


@Component({
  selector: 'app-product',
  templateUrl: './product.component.html',
  styleUrls: ['./product.component.css']
})
export class ProductComponent {

  @Input() product! : Product;
  
}
```

E importamos en **app.module.ts**

```TypeScript
import {HttpClientModule} from '@angular/common/http'
```

**¡¡¡¡AVISO:!!!! Tenemos que ponerlo en los imports**:

```TypeScript
@NgModule({
  declarations: [
    AppComponent,
    ProductComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

**NOTA IMPORTANTE DEL CURSO:** En el curso indican que si queremos crear un servidor para comunicarnos con AWS, necesitaremos que este tendra NodeJS del lado del servidor.







   

