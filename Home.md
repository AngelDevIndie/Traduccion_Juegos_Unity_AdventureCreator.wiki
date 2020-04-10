# Welcome to the Traduccion_Juegos_Unity_AdventureCreator wiki!

1. Abrir archivo nombrado con level + número. Por ejemplo: _level2_.
2. Extraer los archivos actionspeech que son los scripts acabados de type "-68" ya que son creados con AdventureCreator.

![](https://github.com/AngelDevIndie/Traduccion_Juegos_Unity_AdventureCreator/blob/master/01.jpg)

3. Una vez extraidos modificar con un editor hexadecimal de la siguiente forma.

![](https://github.com/AngelDevIndie/Traduccion_Juegos_Unity_AdventureCreator/blob/master/02.jpg)

4. Los primeros bytes es el puntero de la longitud de la cadena string.

![](https://github.com/AngelDevIndie/Traduccion_Juegos_Unity_AdventureCreator/blob/master/03.jpg)

5. La cadena string acaba con un código hexadecimal **FF FF FF FF**, pero ocupando el espacio cada 4 bytes. Lo que quiere decir que si hay que añadir una letra a la traducción, hay que añadir 3 bytes más desplazando la cadena hexadecimal **FF FF FF FF**.

![](https://github.com/AngelDevIndie/Traduccion_Juegos_Unity_AdventureCreator/blob/master/04.jpg)

6. Después del código hexadecimal **FF FF FF FF**, existen 40h caracteres nulos **(0h)**.


![](https://github.com/AngelDevIndie/Traduccion_Juegos_Unity_AdventureCreator/blob/master/05.jpg)