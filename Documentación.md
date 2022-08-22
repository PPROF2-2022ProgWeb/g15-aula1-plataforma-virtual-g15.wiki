# Indice
* [Internacionalización](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#internacionalizaci%C3%B3n)
  * [Instalación de las dependencias](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#instalaci%C3%B3n-de-dependencias)
  * [Preparación de la aplicación](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#preparaci%C3%B3n-de-la-aplicaci%C3%B3n)
  * [Función cambiarIdioma()](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#creando-funci%C3%B3n-cambiaridioma)
  * [Creando traducciones](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#creamos-las-traducciones)
  * [Llamando las variables ](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#llamamos-las-variables-creadas)
* [Mapa del sitio](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#mapa-de-sitio-)
* [Diagrama Entidad Relación - DER](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#der-)


***


## Internacionalización

### Instalación de dependencias

Comenzamos la instalación de dependencias necesarias para utilizar @ngx-translate

```
npm install @ngx-translate/http-loader --save
npm install @ngx-translate/core --save 
```

### Preparación de la aplicación

Dentro de `app.component.ts` vamos a agregar los siguientes scripts. Comenzamos importando los requerimientos

```
import { TranslateService } from '@ngx-translate/core';
```
Dentro de `export class AppComponent`, vamois a agregar:
```
langs: string[] = [];

  constructor(private translate: TranslateService) {
    
    this.translate.setDefaultLang('en');

     this.translate.use('en');
     this.translate.addLangs(['es', 'en']);
     this.langs = this.translate.getLangs();
  }
```

Creamos dentro de `src/assets/` una carpeta llamada `/i18n` y dentro creamos 2 archivos `.json`; `en.json` y `es.json`.

Ahora bien, dentro de cada módulo que tengamos creados, en nuestro caso `layout` y `pages`, en su archivo `.module.ts` vamos a agregar los siguientes scripts

```
import {HttpClientModule, HttpClient} from '@angular/common/http';
import {TranslateModule, TranslateLoader} from '@ngx-translate/core';
import {TranslateHttpLoader} from '@ngx-translate/http-loader';

export function createTranslateLoader(http: HttpClient) {
  return new TranslateHttpLoader(http, './assets/i18n/', '.json');
}
```
Dentro de `@NgModule` al final de la sección de `imports` agregamos:
```
HttpClientModule,
    TranslateModule.forRoot({
      loader: {
          provide: TranslateLoader,
          useFactory: (createTranslateLoader),
          deps: [HttpClient]
      }
    }) 
```
>Recordá repetir estas implementaciones de script en todos los módulos

### Creando función cambiarIdioma()

Ahora bien, tenemos todo listo pero falta eso que nos permita cambiar el idioma al realizar una acción. En nuestro caso decidimos colocar banderas de cada idioma en una sección superior de la web. Dicha sección se encuentra dentro de un componente de un módulo. Pero necesitamos poder manipular esta acción en cualquier parte de nuestra aplicación. 

![seccion idiomas](https://i.ibb.co/RzFntw3/5.jpg)

Creamos los botones correspondientes a cada idioma y creamos una función que nos permita cambiar el idioma.
Dentro de `commerce-header.component.html` agregamos:

```
<button class="border-0 bg-white" (click)="changeLeng('es')"><img src="../../../assets/esp.png" alt="Seleccionar idioma español"></button>
<button class="border-0 mx-3 bg-white" (click)="changeLeng('en')"><img src="../../../assets/eng.png" alt="Seleccionar idioma inglés"></button>
```

Dentro del `commerce-header.component.ts` de este componente, creamos un `Output` de salida que nos envié el resultado del botón presionado para arriba.

Debajo de `export class CommerceHeaderComponent{` colocamos el output.

```
@Output() newItemEvent = new EventEmitter<string>();
```
y también agregamos la función más abajo
```
changeLeng(idioma:string):void{
    this.newItemEvent.emit(idioma);
  }
```

Ok, tenemos Evento creado, para que cuando se presione uno de los botones, se envie para arriba el resultado del evento. Pero en nuestro caso, ese componente hijo, esta dentro de otro componente hijo del `app.component` que en nuestro caso se llama `header.component`

Dentro del html de nuestro componente (padre del que comienza el evento) vamos a llamar a una función que tome el evento enviado desde el hijo

```
<header class="container-fluid px-0" id="headerHeader">
    <!-- AQUÍ FIGURA LA FUNCION QUE TOMA EL VALOR ENVIADO DESDE EL COMPONENTE HIJO ($event) -->
    <app-commerce-header (newItemEvent)="changeLeng($event)"></app-commerce-header>

    <nav class="navbar sticky-top bg-white navbar-expand-lg shadow-lg" id="navHeader">
    ....................... CONTENIDO DEL HEADER   
    </nav>
</header>
```
Volvemos a repetir el `Output` para enviar el evento con el resultado traido desde el hijo
Debajo de `export class HeaderComponent{`

```
@Output() newItemEvent = new EventEmitter<string>();
```
y mas abajo colocamos la función que envía el evento

```
changeLeng(idioma:string):void{
    this.newItemEvent.emit(idioma);
  }
```
Por último toca obtener el dato traído desde los componentes hijos al `app.component` que es el componente padre.
Dentro de `app.component.html` especificamos la función que va a permitir el cambio de los idiomas

![app.component.html](https://i.ibb.co/DM61q2y/6.jpg)


y dentro del `app.component.ts` debajo del constructor, agregamos la función que va a establecer el idioma "en uso".

```
changeLang(lang:string){
    this.translate.use(lang);
  }
```
Ahora a comprobar si los botones cambian el idioma! 

### Creamos las traducciones

En la siguiente imagen figura la ruta en donde se guardan toda la internacionalización que hagamos de nuestra web. Cada idioma tendrá su respectivo archivo `.json`.
Por el momento sólo tenemos traducción al inglés, entonces vamos a encontrar 2 archivos `.json`: `es.json` y `en.json`

![ruta](https://i.ibb.co/0FySwpz/2.jpg) 

Al abrir cualquiera de los archivos, vamos a encontrar el listado de palabras "traducidas" englobadas por variables de referencia como son:  `"PAISES"`,`"LINKS"`,`"INPUTS"`,`"SECCION"`.

De esta forma es más fácil saber que palabras ya fueron traducidas con anterioridad.


![archivos .json](https://i.ibb.co/tLY2hvb/3.jpg)

Si agregamos una nueva palabra a traducir dentro de `"INPUTS":{...}`, lo haremos así.
```
...
"INPUTS":{
    ...,
    "NUEVA_PALABRA":"Significado de la nueva palabra según idioma" (la última variable no lleva coma al final)
},
....
```

Luego de agregar la nueva palabra en uno de los archivos `.json`, debemos repetir la acción anterior dentro del otro archivo `.json`.

### Llamamos las variables creadas

Continuamos seleccionando el html en donde necesitamos mostrar el valor de las variables con las traducciones creadas.
En nuestro caso nos dirigimos al header en donde tenemos nuestro menú de navegación.

![header.html](https://i.ibb.co/wzdmFSy/4.jpg)

Seleccionamos el texto que queremos alterar dinámicamente según el idioma y lo reemplazamos en nuestro caso por su equivalente ubicado en el archivo `.json`. 

```
<li class="nav-item m-3">
 <a class="nav-link" aria-current="page" routerLink='/login'>Inicio</a>
</li>
```
Suplantamos por
```
<li class="nav-item m-3">
 <a class="nav-link" aria-current="page" routerLink='/login'>{{ "LINKS.INICIO" | translate}}</a>
</li>
```

## Mapa de Sitio 🗺
El proyecto se encuentra en fase de desarrollo y esta sujeto a constantes cambios.

![Mapa del sitio](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/blob/JenniferFarias/docs/sitemap.png)

## DER 🔀
El proyecto se encuentra en fase de desarrollo y esta sujeto a constantes cambios.

![Diagrama](https://ibb.co/sqgqp1n"><img src="https://i.ibb.co/0rnrp9T/der-final.png)