# Aplicando CSS para fondos de elementos HTML

En CSS, puedes aplicar colores de fondo o imágenes a un elemento HTML utilizando las propiedades background-color, background-image, y otras propiedades relacionadas. 

## Aplicar un color de fondo
Para establecer un color de fondo en un elemento, utiliza la propiedad `background-color`. Se pueden definir colores en formatos como nombres de color, hexadecimal, RGB, RGBA, HSL, entre otros.


```CSS
/* Usando un nombre de color */
elemento {
    background-color: red;
}

/* Usando un código hexadecimal */
elemento {
    background-color: #3498db;
}

/* Usando RGB */
elemento {
    background-color: rgb(52, 152, 219);
}

/* Usando RGBA (con opacidad) */
elemento {
    background-color: rgba(52, 152, 219, 0.5); /* 0.5 es la opacidad */
}
```

## Aplicar una imagen de fondo
Para aplicar una imagen de fondo, utiliza la propiedad background-image. Aquí también puedes ajustar cómo se muestra la imagen con otras propiedades relacionadas.
 

```CSS
/* Aplicar una imagen de fondo */
elemento {
    background-image: url('ruta/a/tu/imagen.jpg');
}
```

* Se pueden usar  propiedades adicionales para ajustar **cómo se muestran** las imágenes: 

```CSS
/* No repetir la imagen */
elemento {
    background-repeat: no-repeat;
}

/* Repetir la imagen horizontalmente */
elemento {
    background-repeat: repeat-x;
}

/* Repetir la imagen verticalmente */
elemento {
    background-repeat: repeat-y;
}

```

* `background-position`: Define la posición de la imagen de fondo.
 

```CSS
/* Posicionar la imagen al centro */
elemento {
    background-position: center;
}

/* Posicionar en la esquina superior derecha */
elemento {
    background-position: top right;
}

```

* `background-size`: Ajusta el tamaño de la imagen de fondo.
 


```CSS
/* Cubrir todo el elemento */
elemento {
    background-size: cover;
}

/* Contener la imagen dentro del elemento */
elemento {
    background-size: contain;
}
```

* `background-attachment`: Define si la imagen de fondo se desplaza con la página o permanece fija.
 


```CSS
/* Imagen fija en la pantalla */
elemento {
    background-attachment: fixed;
}

/* Imagen que se desplaza con la página */
elemento {
    background-attachment: scroll;
}

```

* `background` (propiedad abreviada): Permite combinar varias propiedades en una sola línea.
 

```CSS
/* Combinar color, imagen, repetición, posición y tamaño */
elemento {
    background: #3498db url('ruta/a/tu/imagen.jpg') no-repeat center / cover;
}

```

# Ejemplos combinados

* Color de fondo sólido: 

```CSS
div {
    background-color: #f0f0f0;
}
```

*  Imagen de fondo centrada y no repetida: 



```CSS
div {
    background-image: url('fondo.jpg');
    background-repeat: no-repeat;
    background-position: center;
}

```

* Imagen de fondo que cubre todo el elemento: 



```CSS
div {
    background-image: url('fondo.jpg');
    background-size: cover;
    background-repeat: no-repeat;
}

```


