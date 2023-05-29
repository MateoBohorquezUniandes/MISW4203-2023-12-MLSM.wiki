# HU01: Listar Álbumes

## Error 1
`Descripciones de elementos co.edu.uniandes.misw4203.group18.backvynils:id/albumListTitle El texto hablado de este elemento en el que no se puede hacer clic: "Albums" es idéntico al de otros 1 elementos.`

### Solución
Anteriormente se utilizaba el mismo recurso (`@strings/title_albums_list_fragment`) para el ítem del menú y el título de la lista de álbumes. Por ello, se tomó la decisión de crear otro recurso (`@strings/title_albums_menu`) con otro valor ("My Albums").

![Screen Shot 2023-05-28 at 12 54 13 AM](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/25346635/19e0c53d-8fad-4177-8d1a-a1640fea1dcc)

## Error 2
`Elemento táctil co.edu.uniandes.misw4203.group18.backvynils:id/albumListProgressBar. Este elemento tiene una altura de 16dp. ¿Por qué no la aumentas a 48dp o a un valor superior?

### Solución
Por una parte, se modificó el valor del `ProgressBar` para tener un tamaño mayor al indicado. Adicionalmente, se utilizó la propiedad `Android:layout_gravity` para posicionar el elemento dentro de la lista

![Screen Shot 2023-05-28 at 1 03 59 AM](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/25346635/3fa36663-996a-4138-9e15-2bb6ccd58c36)


# HU02: Consultar la Información Detallada de un Álbum

## Error 1
`Elemento táctil co.edu.uniandes.misw4203.group18.backvynils:id/addTrackButton`
`Este elemento tiene una altura de 32dp. ¿Por qué no la aumentas a 48dp o a un valor superior?`
### Solución
Se modificó el atributo padding del botón para cumplir con el estandar

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111300300/7f032231-9018-4c14-99b3-2d8d3dbe3c0f)

## Error 2
* `Contraste del texto co.edu.uniandes.misw4203.group18.backvynils:id/albumListTitle. La relación de contraste del texto del elemento es 2,08.`
* `Contraste del texto co.edu.uniandes.misw4203.group18.backvynils:id/createAlbumButton. La relación de contraste del texto del elemento es 1,57.`
* `Contraste del texto co.edu.uniandes.misw4203.group18.backvynils:id/albumName. La relación de contraste del texto del elemento es 4,04.` 
* `Contras te del texto co.edu.uniandes.misw4203.group18.backvynils:id/albumGenre. La relación de contraste del texto del elemento es 3,34.` 
* `Contraste del texto co.edu.uniandes.misw4203.group18.backvynils:id/albumName. La relación de contraste del texto del elemento es 1,88.`

`Te recomendamos que uses colores que aumenten la relación de contraste más de 4,50 para textos de pequeño tamaño o a 3,00 para textos de gran tamaño.`

### Solución

Para solucionar los problemas de contraste, se definieron nuevos valores dentro del archivo `res/values/colors.xml`. A partir de esto, se seleccionaron colores con mayor contraste para cada uno de los elementos mencionados anteriormente, y se modificaron los layouts para hacer uso de dichos valores

![Screen Shot 2023-05-28 at 12 59 57 AM](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/25346635/73a7dfbd-7b96-467c-a2c2-adf98e6d118a)








# HU03: Listar Artistas

## Error 1: Texto hablado
`co.edu.uniandes.misw4203.group18.backvynils:id/textView2
El texto hablado de este elemento en el que no se puede hacer clic: "Artists" es idéntico al de otros 1 elementos.`

![screen10](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111300300/e9d7e41e-21d0-41bc-8a34-ae8987b7e301)

### Solución
Se añade un nuevo string para que sean diferentes el titulo de la lista a la opción en el menú

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111300300/94d67402-bed5-4e23-b089-ccc7268f3eba)



# HU04: Consultar la información detallada de un artista

## Error 1: Descripción del contenido
`Fragment_artists_detail.xml : Missing contentDescription attribute on image`
###  Solución
Se añade el atributo contentDescription

![Imagen1](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111300300/9e55cc6a-7ff0-4358-8c06-fe77f5ab8b9b)

# HU05: Listar colleccionistas

## Error 1: Texto hablado
`co.edu.uniandes.misw4203.group18.backvynils:id/textView2
El texto hablado de este elemento en el que no se puede hacer clic: "Collectors" es idéntico al de otros 1 elementos.`

### Solución 
Se añade un nuevo string para que sean diferentes el titulo de la lista a la opción en el menú

![WhatsApp Image 2023-05-27 at 8 40 11 PM](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/4743503a-52a9-40ad-8b9b-3d90defc8def)

# HU07: Crear un álbum

## Error 1: Área de clic muy pequeña
Los campos de texto no son lo suficientemente altos; se recomienda una altura mínima de 48dp.
<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/9364f482-f67b-4782-8442-143a65cea9be" alt="app-screen" width="300" height="auto" />
### Solución
Se agrega la altura mínima para los elementos y se implementa _ScrollView_ para desplazarse hacia el final del formulario en dispositivos pequeños.

<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/2f742158-1fa6-4903-85c3-e7879abfcfe8" alt="app-screen" width="300" height="auto" />
<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/536581d9-3cf8-4ead-9580-b5abb1f3b872" alt="app-screen" width="300" height="auto" />

**Nota** en estas capturas los campos parecen tener menor altura ya que se tomaron desde otro dispositivo.

## Error 2: Contraste
El contraste es demasiado bajo entre varios elementos de texto del formulario y sus fondos.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/6165bf49-fbac-4af3-87f7-8167202d831b)
<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/2f742158-1fa6-4903-85c3-e7879abfcfe8" alt="app-screen" width="300" height="auto" />

### Solución
Se seleccionan otros colores para aumentar el contraste.

<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/e1245fad-60a5-4fae-b4ec-a1bc4ba46cb5" alt="app-screen" width="300" height="auto" />

**Nota:** en este caso se presenta una situación de contienda con el uso de memoria ya que el fondo de elementos _TextInputEditText_ se debe pintar dos veces para mejorar el contraste.


# HU08: Asociar tracks con un álbum

## Error 1: Contraste

El contraste es demasiado bajo entre los elementos de texto del formulario y sus fondos.

<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/499eae7b-3c0c-4312-8f0d-bf8ac8d9c832" alt="app-screen" width="300" height="auto" />

### Solución
Se seleccionan otros colores para aumentar el contraste.

<img src="https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/54eb3106-7288-4a50-b22f-c367abbc321e" alt="app-screen" width="300" height="auto" />

**Nota:** al igual que en HU07, en este caso se presenta una situación de contienda con el uso de memoria ya que el fondo de elementos _TextInputEditText_ se debe pintar dos veces para mejorar el contraste.



