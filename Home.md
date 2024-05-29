## **CLASES EN PYTHON**
En el mundo de la programación, una clase actúa como un modelo o patrón a partir del cual se crean objetos. Estos objetos, llamados instancias, son copias de la clase original y comparten las mismas características y comportamientos definidos en ella. Sin embargo, cada instancia puede tener valores diferentes para los atributos específicos de la clase.

En el lenguaje de programación Python, una clase se define utilizando la palabra clave "class", seguida del nombre de la clase y dos puntos (:). A continuación, se encuentra el cuerpo de la clase, donde se encuentran las definiciones de métodos y atributos. Estos elementos pueden ser públicos o privados dependiendo del nivel de acceso deseado.

En resumen, una clase en Python sirve como base para crear objetos con características y comportamientos similares, pero con la posibilidad de tener valores únicos para cada uno.

**Elementos de una clase:**

**Atributos:** Son las variables que almacenan el estado de un objeto. Se definen dentro de la clase utilizando la asignación simple o métodos **especiales.**
**Métodos:** Son las funciones que definen el comportamiento de un objeto. Se definen dentro de la clase utilizando la palabra clave def.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Dacampoverde11/assets/147666274/f9278267-79a5-4a4b-9b21-62f098fdee74)

En este ejemplo, Persona es una clase que tiene un constructor __init__ y un método saludar. El constructor __init__ se utiliza para inicializar los atributos de la instancia (self) cuando se crea un nuevo objeto de tipo Persona.

## **OBJETOS EN PYTHON**
Los objetos son instancias de una clase, es decir, representaciones concretas de los atributos y métodos definidos en la clase. Se crean utilizando la palabra clave new seguida del nombre de la clase y entre paréntesis se pueden especificar valores iniciales para los atributos.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Dacampoverde11/assets/147666274/d9b8821f-b0bf-4efc-87e1-85942e1fe83e)

En este ejemplo, persona1 y persona2 son objetos (instancias) de la clase Persona. Cada uno tiene sus propios valores para los atributos nombre y edad.

## **Constructores en Python**

El constructor es un método especial que se ejecuta automáticamente cuando se crea un objeto. Su función principal es inicializar los atributos del objeto con valores predeterminados o especificados por el usuario. El nombre del constructor por defecto es __init__.

**Uso del Constructor**
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Dacampoverde11/assets/147666274/bb3e1090-3098-4ed4-b073-300926e69495)

## **Ventajas de Usar Clases, Objetos y Constructores**
**Encapsulación**: Permite agrupar datos (atributos) y comportamiento (métodos) en una sola unidad.

**Reutilización de Código**: Las clases permiten definir plantillas reutilizables para crear múltiples objetos con el mismo comportamiento.

**Modularidad**: Facilita la organización del código en partes más pequeñas y manejables.

**Herencia y Polimorfismo**: Permite la creación de jerarquías de clases y la reutilización de comportamientos a través de la herencia, así como el polimorfismo que permite tratar objetos de diferentes clases de manera uniforme.

