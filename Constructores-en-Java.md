**¿Que es un constructor Java?**

Un constructor es un método especial de una clase que se llama automáticamente siempre que se declara un objeto de esa clase.
La principal misión del constructor es reservar memoria e inicial izar las variables miembros de la clase.

**Funcionamiento del constructor Java**

Cuando se crea un objeto en java se realiza las siguientes operaciones de forma automática:
* Se asigna memoria para el objeto.
* Se inicializa los atributos de estos objetos con los valores predeterminados por el sistema.
* Se llama al constructor de la clase que puede ser uno entre varios.

**Características del constructor Java**

* Debe tener el mismo nombre que la clase a la que pertenece.
* En una clase puede haber varios constructores con el mismo nombre y con distinta cantidad o tipos de argumentos. Es decir permite sobrecarga.
* Los constructores no se heredan.
* Un constructor no puede devolver ningún valor incluyendo el void.
* Un constructor debería declararse publico, para que pueda ser invocado desde cualquier parte donde se desee crear un objeto de su clase.
* Es el primer método que se ejecuta.
* Se ejecuta de forma automática.

**Constructor Java por defecto**

Si para una clase no se define ningún método constructor se crea uno automáticamente por defecto.El constructor por defecto es un constructor sin parámetros que no hace nada. Los atributos del objeto son iniciados con los valores predeterminados por el sistema.
Este tipo de constructor se lo llama como constructor no-args, ya que no recibe parámetros.

**Constructor Java copia**

Es un constructor que recibe por parámetro un objeto del mismo tipo de la clase, asignando atributo por atributo al nuevo objeto generado.

***

/* Ejemplo */
public MismoNombreQueLaClase (tipo parámetro1, tipo parámetro2 …, tipo parámetro n ) {
        campo1 = valor o parámetro;
        campo2 = valor o parámetro;
        .
        .
        .
        campo n = valor o parámetro;
}

***
