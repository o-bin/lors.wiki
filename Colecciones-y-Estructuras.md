# Colecciones y Estructuras de Datos en Lors

Lors proporciona dos mecanismos fundamentales para agrupar y modelar datos complejos:
1. **`sequence<T>`**: Arreglos homogéneos contiguos para colecciones de elementos del mismo tipo.
2. **`structure`**: Registros compuestos y heterogéneos para modelar entidades con múltiples campos de distintos tipos.

---

## 1. Arreglos y Secuencias Dinámicas: `sequence<T>`

Una secuencia en Lors representa una lista ordenada y contigua de elementos del mismo tipo, con acceso aleatorio por índice en tiempo constante $O(1)$.

### Declaración e Inicialización
Se utiliza la palabra clave `sequence<Tipo>`, encerrando los elementos entre corchetes `[ ... ]` separados por comas:

```lors
datum numeros : sequence<whole> = [10, 20, 30, 40, 50];
datum decimales : sequence<precise> = [1.5, 2.5, 3.5];
datum nombres : sequence<series> = ["Caracas", "Valencia", "Mérida"];
```

### Acceso a Elementos (`arr[indice]`)
Los índices en Lors comienzan en **0** (índice base cero):
```lors
algorithm genesis() -> whole
begin
    datum arr : sequence<whole> = [100, 200, 300];

    datum primero : whole = arr[0]; // 100
    datum segundo : whole = arr[1]; // 200

    reveal(primero);
    reveal(segundo);

    result 0;
end
```

### Modificación de Elementos
Puedes reasignar valores a posiciones existentes del arreglo utilizando la sintaxis de indexación a la izquierda del operador `=`:

```lors
algorithm genesis() -> whole
begin
    datum arr : sequence<whole> = [1, 2, 3];
    
    arr[1] = 99; // Modifica el segundo elemento
    reveal(arr[1]); // Imprime 99

    result 0;
end
```

### Iteración sobre una secuencia con `cycle`
```lors
algorithm genesis() -> whole
begin
    datum valores : sequence<whole> = [10, 20, 30, 40];
    datum i : whole = 0;
    datum total_elementos : whole = 4;

    cycle (i < total_elementos) do
        reveal("Posición " + to_string(i) + ": " + to_string(valores[i]));
        i = i + 1;
    conclude

    result 0;
end
```

---

## 2. Estructuras Compuestas: `structure`

Una estructura permite definir nuevos tipos de datos que agrupan variables relacionadas bajo un mismo nombre. Son el equivalente directo a los `struct` de C o Rust.

### Declaración de una Estructura
Las estructuras se declaran en el ámbito global del archivo, antes de los algoritmos que las utilicen:

```lors
structure Servidor
begin
    datum host : series;
    datum puerto : whole;
    datum activo : state;
end
```

### Creación e Inicialización (Constructor Implícito)
Al declarar una estructura, Lors genera automáticamente una función constructora con el mismo nombre, cuyos argumentos corresponden a los campos en el orden exacto en que fueron definidos:

```lors
algorithm genesis() -> whole
begin
    // Instanciamos la estructura Servidor con sus 3 campos:
    datum srv : Servidor = Servidor("127.0.0.1", 8080, true);

    result 0;
end
```

### Acceso y Modificación de Campos con el Operador Punto (`.`)
Para leer o modificar un campo individual dentro de una estructura, se utiliza el operador punto `.`:

```lors
algorithm genesis() -> whole
begin
    datum srv : Servidor = Servidor("127.0.0.1", 8080, true);

    // Lectura de campos
    reveal("Conectando a " + srv.host + " en el puerto " + to_string(srv.puerto));

    // Modificación de un campo
    srv.puerto = 9000;
    reveal("Nuevo puerto: " + to_string(srv.puerto));

    result 0;
end
```

---

## 3. Estructuras como Parámetros y Retorno de Algoritmos

Las estructuras son tipos de datos de primer orden en Lors: puedes pasarlas a algoritmos y devolverlas como resultado:

```lors
structure Vector2D
begin
    datum x : precise;
    datum y : precise;
end

algorithm sumar_vectores(v1 : Vector2D, v2 : Vector2D) -> Vector2D
begin
    datum nuevo_x : precise = v1.x + v2.x;
    datum nuevo_y : precise = v1.y + v2.y;
    
    datum res : Vector2D = Vector2D(nuevo_x, nuevo_y);
    result res;
end

algorithm genesis() -> whole
begin
    datum a : Vector2D = Vector2D(1.5, 2.0);
    datum b : Vector2D = Vector2D(3.5, 4.0);

    datum suma : Vector2D = sumar_vectores(a, b);

    reveal("Vector resultante X: " + to_string(suma.x)); // 5.0
    reveal("Vector resultante Y: " + to_string(suma.y)); // 6.0

    result 0;
end
```

---

## 4. Qué cosas NO debes hacer con secuencias y estructuras

### Error 1: Desbordamiento de índice en secuencias (*Buffer Overflow*)
Si intentas acceder a una posición fuera de los límites de la secuencia (por ejemplo, `arr[5]` en una secuencia de 3 elementos), estás accediendo a memoria que no pertenece a la colección. En un lenguaje compilado nativo como Lors, esto provocará corrupción de memoria o un **fallo de segmentación** (*segmentation fault*). Controla siempre tus índices con cuidado.

### Error 2: Mezclar tipos dentro de un literal de secuencia
Las secuencias son estrictamente homogéneas:
```lors
// ERROR: No puedes mezclar enteros y cadenas en la misma secuencia
datum invalido : sequence<whole> = [1, "dos", 3];
```

### Error 3: Modificar campos inexistentes en una estructura
El verificador semántico de Lors comprueba en tiempo de compilación que cada campo referenciado exista en la definición de la estructura. Si escribes `srv.protocolo` cuando `protocolo` no fue declarado en `structure Servidor`, el compilador se detendrá con un error descriptivo.
