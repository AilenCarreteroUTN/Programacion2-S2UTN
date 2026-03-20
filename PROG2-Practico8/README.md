## **Práctico n°8:** Programación genérica.

El trabajo práctico n°8 se enfoca en el uso de Genéricos (Generics) en Java, una característica avanzada que permite diseñar clases, interfaces y métodos que operan sobre diversos tipos de datos manteniendo la seguridad de tipos en tiempo de compilación. El objetivo es maximizar la reutilización y escalabilidad del código.

---

### 🛠️ **Tecnologías y conceptos cubiertos.**

* **Tipos genéricos:** Implementación de clases y métodos que utilizan parámetros de tipo (como `<T>` o `<K>`) para manejar diferentes objetos sin necesidad de casteo manual.
* **Comodines (Wildcards):** Uso de `?`, `extends` y `super` para gestionar la varianza en colecciones y permitir que los métodos acepten familias de tipos relacionados.
* **Interfaces de comparación:** Implementación de un criterio de ordenación natural para los objetos (comparable). Creación de clases externas para definir criterios de ordenación personalizados y flexibles (comparator).
* **Búsqueda genérica:** Diseño de mecanismos de búsqueda que funcionan sobre cualquier colección que implemente una interfaz identificable.