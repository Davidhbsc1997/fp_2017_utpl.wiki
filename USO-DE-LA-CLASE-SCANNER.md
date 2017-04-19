# **USO DE LA CLASE SCANNER EN JAVA**
#### Java tiene un metodo llamado System.in, la cual obtiene la informacion de usuario. Sin embargo, Sytem.in no es tan simple como System.out. La razon porque no es tan facil es porque System.in solo lee la informacion en bytes. Bytes no nos sirve de mucho ya que los programas usualmente trabajan con valores de otro tipo (integrales, Strings, bool, etc). Para solucionar este problema usamos la clase Scanner. La clase Scanner esta diseñado para leer los bytes y convertirlo en valores primitivos (int, double, bool, etc) o en valores String.
### **Acontinuacion se detalla el funcionamiento de esta clase:**
#### *Primero tiene que crear un objeto Scanner y conectarlo con System.in
#### **Scanner teclado = new Scanner(System.in);**
### **Veamos este codigo por partes.La primera parte:**
## **Scanner teclado**
#### Este codigo declara una variable llamado teclado. El tipo de data de esta variable es **Scanner**. Ya que Scanner es una clase, la variable teclado es un objeto de la clase Scanner.
## **= new Scanner(System.in);**
#### Lo primero que vemos es el simbolo =, lo cual esta asignando un valor a la variable teclado. El valor es **Scanner(System.in)** que en palabras comunes esta diciendo que el valor de teclado es lo que **System.in** tenga. Osea, cuando un usuario presiona una tecla, la computadora convierte esta informacion en bytes. Estos bytes son guardados en el objeto System.in, y por ultimo son asignados a la variable teclado. Despues del simbolo = vemos la palabra clave **new** lo cual crea un nuevo objeto en la memoria, el tipo de objeto que creara es **Scanner(System.in)**, basicamente esta reservando memoria en la computadora para que se pueda guardar la informacion de System.in.
# **Bibliografia:**
#### http://puntocomnoesunlenguaje.blogspot.com
***
#### http://empezandoconjava.blogspot.com
***

