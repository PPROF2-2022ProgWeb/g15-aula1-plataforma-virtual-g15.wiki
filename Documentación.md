# Indice
* [Internacionalización](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#internacionalizaci%C3%B3n)
  * [Instalación de las dependencias](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#instalaci%C3%B3n-de-dependencias)
  * [Preparación de la aplicación](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#preparaci%C3%B3n-de-la-aplicaci%C3%B3n)
  * [Función cambiarIdioma()](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#creando-funci%C3%B3n-cambiaridioma)
  * [Creando traducciones](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#creamos-las-traducciones)
  * [Llamando las variables ](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#llamamos-las-variables-creadas)
* [Diagramas](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#diagrama-de-casos-de-uso-)
  * [Diagrama de Casos de uso](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#diagrama-de-casos-de-uso-)
  * [Diagrama de Clases](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#diagrama-de-clases-)
  * [Diagrama de Entidad Relación - DER](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#der-)
  * [Diagrama de Modelo Relacional - MER](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#mer-)
* [SQL Script](https://github.com/PPROF2-2022ProgWeb/g15-aula1-plataforma-virtual-g15/wiki/Documentaci%C3%B3n#sql-script)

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

## Diagrama de Casos de uso 🔀

![Diagrama de Casos de uso](https://i.ibb.co/bJZcgP3/claseUso.png)

## Diagrama de Clases 🔀

![Diagrama de Clases](https://i.ibb.co/C6GRyJd/diagrama-Clases.png)

## DER 🔀

![Diagrama](https://i.ibb.co/Fbpv1Wt/der.png)

## MER 🔀

![Diagrama de modelo relacional](https://i.ibb.co/0rnrp9T/der-final.png)

## SQL Script

```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema saber_conectar
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema saber_conectar
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `saber_conectar` DEFAULT CHARACTER SET utf8mb3 ;
USE `saber_conectar` ;

-- -----------------------------------------------------
-- Table `saber_conectar`.`provincias`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`provincias` (
  `idProvincia` INT NOT NULL AUTO_INCREMENT,
  `NombreProvincia` VARCHAR(45) NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  PRIMARY KEY (`idProvincia`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`ciudades`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`ciudades` (
  `idCiudad` INT NOT NULL AUTO_INCREMENT,
  `NombreCiudad` VARCHAR(45) NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  PRIMARY KEY (`idCiudad`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`paises`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`paises` (
  `idPais` INT NOT NULL AUTO_INCREMENT,
  `NombrePais` VARCHAR(45) NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  PRIMARY KEY (`idPais`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`usuarios`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`usuarios` (
  `idUsuario` INT NOT NULL AUTO_INCREMENT,
  `Email` VARCHAR(45) NOT NULL,
  `Contrasenia` VARCHAR(100) NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  `provincias_idProvincia` INT NOT NULL,
  `ciudades_idCiudad` INT NOT NULL,
  `paises_idPais` INT NOT NULL,
  PRIMARY KEY (`idUsuario`, `provincias_idProvincia`, `ciudades_idCiudad`, `paises_idPais`),
  INDEX `fk_usuarios_provincias1_idx` (`provincias_idProvincia` ASC) VISIBLE,
  INDEX `fk_usuarios_ciudades1_idx` (`ciudades_idCiudad` ASC) VISIBLE,
  INDEX `fk_usuarios_paises1_idx` (`paises_idPais` ASC) VISIBLE,
  CONSTRAINT `fk_usuarios_provincias1`
    FOREIGN KEY (`provincias_idProvincia`)
    REFERENCES `saber_conectar`.`provincias` (`idProvincia`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_usuarios_ciudades1`
    FOREIGN KEY (`ciudades_idCiudad`)
    REFERENCES `saber_conectar`.`ciudades` (`idCiudad`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_usuarios_paises1`
    FOREIGN KEY (`paises_idPais`)
    REFERENCES `saber_conectar`.`paises` (`idPais`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`alumnos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`alumnos` (
  `idAlumno` INT NOT NULL AUTO_INCREMENT,
  `Nombre` VARCHAR(45) NOT NULL,
  `Apellido` VARCHAR(45) NOT NULL,
  `NumeroDocumento` INT NOT NULL,
  `Fecha_Nacimiento` DATE NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  `usuarios_idUsuario` INT NOT NULL,
  PRIMARY KEY (`idAlumno`),
  INDEX `fk_alumnos_usuarios1_idx` (`usuarios_idUsuario` ASC) VISIBLE,
  CONSTRAINT `fk_alumnos_usuarios1`
    FOREIGN KEY (`usuarios_idUsuario`)
    REFERENCES `saber_conectar`.`usuarios` (`idUsuario`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`carreras`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`carreras` (
  `idCarrera` INT NOT NULL AUTO_INCREMENT,
  `NombreCarrera` VARCHAR(60) NOT NULL,
  `DescripcionCarrera` VARCHAR(180) NOT NULL,
  `FechaInicioCarrera` DATE NOT NULL,
  `FechaFinCarrera` DATE NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  PRIMARY KEY (`idCarrera`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`instituciones`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`instituciones` (
  `idInstitucion` INT NOT NULL AUTO_INCREMENT,
  `NombreInstitucion` VARCHAR(60) NOT NULL,
  `CUIT` VARCHAR(25) NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  `usuarios_idUsuario` INT NOT NULL,
  PRIMARY KEY (`idInstitucion`),
  INDEX `fk_instituciones_usuarios1_idx` (`usuarios_idUsuario` ASC) VISIBLE,
  CONSTRAINT `fk_instituciones_usuarios1`
    FOREIGN KEY (`usuarios_idUsuario`)
    REFERENCES `saber_conectar`.`usuarios` (`idUsuario`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`carreras_institucion`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`carreras_institucion` (
  `Carreras_idCarrera` INT NOT NULL,
  `Institucion_idInstitucion` INT NOT NULL,
  PRIMARY KEY (`Carreras_idCarrera`, `Institucion_idInstitucion`),
  INDEX `fk_Carreras_has_Institucion_Institucion1_idx` (`Institucion_idInstitucion` ASC) VISIBLE,
  INDEX `fk_Carreras_has_Institucion_Carreras1_idx` (`Carreras_idCarrera` ASC) VISIBLE,
  CONSTRAINT `fk_Carreras_has_Institucion_Carreras1`
    FOREIGN KEY (`Carreras_idCarrera`)
    REFERENCES `saber_conectar`.`carreras` (`idCarrera`),
  CONSTRAINT `fk_Carreras_has_Institucion_Institucion1`
    FOREIGN KEY (`Institucion_idInstitucion`)
    REFERENCES `saber_conectar`.`instituciones` (`idInstitucion`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`cursos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`cursos` (
  `idCurso` INT NOT NULL AUTO_INCREMENT,
  `NombreCurso` VARCHAR(60) NOT NULL,
  `DescripcionCurso` VARCHAR(180) NOT NULL,
  `FechaInicioCurso` DATE NOT NULL,
  `FechaFinCurso` DATE NOT NULL,
  `FechaBaja` BIT(1) NOT NULL,
  PRIMARY KEY (`idCurso`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`institucion_cursos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`institucion_cursos` (
  `Institucion_idInstitucion` INT NOT NULL,
  `Cursos_idCurso` INT NOT NULL,
  PRIMARY KEY (`Institucion_idInstitucion`, `Cursos_idCurso`),
  INDEX `fk_Institucion_has_Cursos_Cursos1_idx` (`Cursos_idCurso` ASC) VISIBLE,
  INDEX `fk_Institucion_has_Cursos_Institucion1_idx` (`Institucion_idInstitucion` ASC) VISIBLE,
  CONSTRAINT `fk_Institucion_has_Cursos_Cursos1`
    FOREIGN KEY (`Cursos_idCurso`)
    REFERENCES `saber_conectar`.`cursos` (`idCurso`),
  CONSTRAINT `fk_Institucion_has_Cursos_Institucion1`
    FOREIGN KEY (`Institucion_idInstitucion`)
    REFERENCES `saber_conectar`.`instituciones` (`idInstitucion`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`Productos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`Productos` (
  `idProducto` INT NOT NULL AUTO_INCREMENT,
  `NombreProducto` VARCHAR(60) NOT NULL,
  `PrecioProducto` INT NOT NULL,
  `Cantidad` INT(4) NULL,
  PRIMARY KEY (`idProducto`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `saber_conectar`.`resumen_venta`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`resumen_venta` (
  `idResumen_venta` INT NOT NULL AUTO_INCREMENT,
  `Cantidad` INT(5) NOT NULL,
  `Productos_idProducto` INT NOT NULL,
  `Total` INT(10) NOT NULL,
  PRIMARY KEY (`idResumen_venta`),
  INDEX `fk_resumen_venta_Productos1_idx` (`Productos_idProducto` ASC) VISIBLE,
  CONSTRAINT `fk_resumen_venta_Productos1`
    FOREIGN KEY (`Productos_idProducto`)
    REFERENCES `saber_conectar`.`Productos` (`idProducto`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `saber_conectar`.`tipoFactura`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`tipoFactura` (
  `idTipoFactura` INT NOT NULL AUTO_INCREMENT,
  `Tipo` ENUM('A', 'B', 'C') NOT NULL,
  PRIMARY KEY (`idTipoFactura`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `saber_conectar`.`facturas`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`facturas` (
  `idFactura` INT NOT NULL AUTO_INCREMENT,
  `tipoFactura_idTipoFactura` INT NOT NULL,
  `usuarios_idUsuario` INT NOT NULL,
  `fechaApertura` DATE NOT NULL,
  `resumen_venta_idResumen_venta` INT NOT NULL,
  PRIMARY KEY (`idFactura`),
  INDEX `fk_facturas_resumen_venta1_idx` (`resumen_venta_idResumen_venta` ASC) VISIBLE,
  INDEX `fk_facturas_usuarios1_idx` (`usuarios_idUsuario` ASC) VISIBLE,
  INDEX `fk_facturas_tipoFactura1_idx` (`tipoFactura_idTipoFactura` ASC) VISIBLE,
  CONSTRAINT `fk_facturas_resumen_venta1`
    FOREIGN KEY (`resumen_venta_idResumen_venta`)
    REFERENCES `saber_conectar`.`resumen_venta` (`idResumen_venta`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_facturas_usuarios1`
    FOREIGN KEY (`usuarios_idUsuario`)
    REFERENCES `saber_conectar`.`usuarios` (`idUsuario`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_facturas_tipoFactura1`
    FOREIGN KEY (`tipoFactura_idTipoFactura`)
    REFERENCES `saber_conectar`.`tipoFactura` (`idTipoFactura`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `saber_conectar`.`alumnos_has_cursos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`alumnos_has_cursos` (
  `alumnos_idAlumno` INT NOT NULL,
  `cursos_idCurso` INT NOT NULL,
  PRIMARY KEY (`alumnos_idAlumno`, `cursos_idCurso`),
  INDEX `fk_alumnos_has_cursos_cursos1_idx` (`cursos_idCurso` ASC) VISIBLE,
  INDEX `fk_alumnos_has_cursos_alumnos1_idx` (`alumnos_idAlumno` ASC) VISIBLE,
  CONSTRAINT `fk_alumnos_has_cursos_alumnos1`
    FOREIGN KEY (`alumnos_idAlumno`)
    REFERENCES `saber_conectar`.`alumnos` (`idAlumno`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_alumnos_has_cursos_cursos1`
    FOREIGN KEY (`cursos_idCurso`)
    REFERENCES `saber_conectar`.`cursos` (`idCurso`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `saber_conectar`.`alumnos_has_carreras`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `saber_conectar`.`alumnos_has_carreras` (
  `alumnos_idAlumno` INT NOT NULL,
  `carreras_idCarrera` INT NOT NULL,
  PRIMARY KEY (`alumnos_idAlumno`, `carreras_idCarrera`),
  INDEX `fk_alumnos_has_carreras_carreras1_idx` (`carreras_idCarrera` ASC) VISIBLE,
  INDEX `fk_alumnos_has_carreras_alumnos1_idx` (`alumnos_idAlumno` ASC) VISIBLE,
  CONSTRAINT `fk_alumnos_has_carreras_alumnos1`
    FOREIGN KEY (`alumnos_idAlumno`)
    REFERENCES `saber_conectar`.`alumnos` (`idAlumno`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_alumnos_has_carreras_carreras1`
    FOREIGN KEY (`carreras_idCarrera`)
    REFERENCES `saber_conectar`.`carreras` (`idCarrera`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```