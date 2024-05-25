## 1. paquete Address 
   * AdressBookAplication: clase Main contiene el método donde incia la aplicación
   * Menu: clase que maneja las entradas de texto del usuario y los métodos de la clase AddressBook
    ![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/6c6cadf6-efa3-44bf-ad6d-4eeafe49130c)

## 1. paquete AddressData
   * AddressEntry: clase que actua como un **registro en solitario de la libreta de direcciones** contiene todos **los get y set** de los atributos de la clase y un metodo implementado para mostrar una tabla con todos los datos de una sola entrada llamado **generateInfoTable()**.
   ![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/201b3d66-571e-45f2-ba9f-878698357f81)

   * AddressBook: clase que **maneja la forma en que la libreta es modificada** contiene métodos y funciones como 
   ** filterAddress(), addaddress() ,deleteAddress() ,showAddress()**, contiene como atributo principal un** ArrayList** de **AddressEntry** el cual será nuestra libreta, el constructor de esta clase acepta un **Arraylist** de **AdressEntry** como parámetro, de esta manera toma la iguala a la lista que está dentro de la clase esto puede paracer un poco raro debido a que se iguala la referencia en memoria pero esto lo hice para hacer de una manera más comoda los test, también al hacer esto se reescribe el archivo que guarda los contactos. **El constructor sin parámetros** siempre leerá el archivo JSON contactos.json al iniciar
     ![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/03dc29b1-818a-4dfe-a0d0-2d675d24b23d)
## 1. paquete utilies
    * FileManagement: clase solamente centrada en el uso de archivos de texto para poder guardarlos, 
      copiarlos y sobrescribirlos cuando hagan falta en el programa, también contiene metodos para abrir un explorador 
      de archivos para buscar un archivo por  ruta especifico de manera mas fácil.
![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/4f664844-e450-4f38-a1af-7f5d204930e4)

    *HighlightText: clase dedicada a albergar colores y dos métodos para resaltar un texto de busqueda.
![image](https://github.com/Firepants69/proyecto-principios-de-construccion/assets/131135211/f5537687-41eb-470f-b5fa-0f843618ef20)

