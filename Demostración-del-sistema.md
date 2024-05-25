# leer entradas de un archivo:
![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/ff895e82-2139-4618-9afd-cc4d84a154de)

El sistema rechaza la entrada duplicada y solo importa 1 entrada
![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/a65f7d0a-894d-4ac0-9852-10ae176fa3a6)

Lo que contenía el archivo importado:

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/29780e34-2161-4e99-99c8-60d3ed50946f)



# Agregar una entrada

En esta caso compruebo el funcionamiento de la comprobación de la cadena email y teléfono , teléfono debe ser un numero y tener 10 dígitos, y email tiene que tener un formato en especifico nombre@nombre.algo 

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/b6cd5d60-6c87-4858-b327-263a17ee2579)


Al mostrar todos los registros inmediatamente después de agregar uno nuevo se refleja la vista de todas las entradas

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/d2a2669d-09d1-47b9-b882-ae8f84a5034f)

# Eliminar registro

En esta parte el programa te pregunta el nombre del registro que deseas eliminar, lo que hace este método es buscar coincidencias dentro de la cadena del nombre del AddressEntry existen varias opciones para eliminar la que estoy tomando en esta captura sirve para eliminar varias coincidencias dentro del AddressBook después de insertar el índice se elimina correctamente registro.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/844cb7a9-7453-4f61-b22b-c250cced62f8)

También se pueden eliminar todas las coincidencias presionando e

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/fbfa4868-c7ec-442b-b115-0bd8b4f54d13)

Ahora al imprimir todos los contactos, no encontramos todos los borrados debido a que funcionó con éxito.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/2a74a28c-16f8-45ed-b6d3-bab7d200340e)

Al solo haber una coincidencia nos mostrará todo el registro y nos preguntará si lo queremos borrar, el AdressBook al estar vacía mostrará una un anuncio en la pantalla del menú para hacernos saber.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/85501e05-7134-4964-a995-4b042835854d)

El programa en la sección de eliminar nos deja ver completo el registro para asegurarnos de que en verdad queremos borrar ese, con -1 salimos del menu que nos deja ver las la información completa de las coincidencias.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/5d2aef10-4346-4262-bf56-858d790bba3c)

# Búsqueda de entrada

Esto es una búsqueda la cual regresa más de una coincidencia, muestra al inicio todos los nombres de las entradas que regresó la búsqueda, también dejando la opción de ver la información completa de cada uno de ellos.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/ac2a83ed-afd4-4f76-9a6f-903ef254aa15)

si la búsqueda solo nos regresa un resultado se mostrará completamente en pantalla sin indicárselo.

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/297c849b-7325-4576-b08d-37b976890417)

si la búsqueda no regresa ninguna coincidencia el programa solo mandará el mensaje de "sin resultados" y nos preguntará si queremos volver al menú principal 

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/32d55e07-e827-452d-9bea-b5acfb7317d3)

# exportar contactos

al exportar todo tu archivo de contactos a un .txt solo se te preguntará el nombre y donde deberá de estar

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/750a56fc-5236-4eb5-97ce-7827e2b69be1)

el archivo se exporta correctamente

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/71e9972a-496c-49c3-b60e-63962bcf6e90)

archivo generado por exportar

![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/1fc6c286-2144-4583-898d-cfd4bad8f422)

