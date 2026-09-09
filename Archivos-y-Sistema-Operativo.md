# Archivos y Sistema Operativo en Lors

Lors ofrece un conjunto directo y nativo de funciones para interactuar con el sistema de archivos y el sistema operativo anfitrión. No necesitas importar bibliotecas pesadas: estas funciones están disponibles de inmediato en cualquier programa.

---

## 1. Operaciones con Archivos

### 1. Escribir en un archivo: `file_write`
La función `file_write(ruta : series, contenido : series)` crea o sobreescribe un archivo en disco con el contenido especificado:

```lors
algorithm genesis() -> whole
begin
    datum ruta : series = "config.txt";
    datum datos : series = "puerto=8080\nmodo=produccion";

    file_write(ruta, datos);
    reveal("Archivo guardado exitosamente.");

    result 0;
end
```

### 2. Leer un archivo: `file_read`
La función `file_read(ruta : series) -> series` abre el archivo en modo lectura y devuelve su contenido íntegro como una cadena de texto (`series`):

```lors
algorithm genesis() -> whole
begin
    datum ruta : series = "config.txt";
    datum contenido : series = file_read(ruta);

    reveal("Contenido del archivo:");
    reveal(contenido);

    result 0;
end
```

### 3. Verificar si un archivo existe: `file_exists`
Para evitar errores al leer archivos que no existen, usa `file_exists(ruta : series) -> state`, que devuelve `true` si el archivo está presente en el disco:

```lors
algorithm genesis() -> whole
begin
    datum ruta : series = "datos_usuario.txt";

    verify (file_exists(ruta)) then
        datum info : series = file_read(ruta);
        reveal("Datos cargados: " + info);
    otherwise
        reveal("El archivo no existe. Creando archivo inicial...");
        file_write(ruta, "usuario_inicial");
    conclude

    result 0;
end
```

### 4. Eliminar un archivo: `file_remove`
Para borrar un archivo del sistema de archivos, usa `file_remove(ruta : series)`:

```lors
algorithm genesis() -> whole
begin
    datum archivo_temporal : series = "temp.log";
    
    verify (file_exists(archivo_temporal)) then
        file_remove(archivo_temporal);
        reveal("Archivo temporal eliminado.");
    conclude

    result 0;
end
```

---

## 2. Interacción con el Sistema Operativo

### 1. Variables de Entorno: `env_get`
La función `env_get(nombre : series) -> series` consulta el entorno del sistema operativo (equivalente a `getenv` de C). Si la variable no existe, devuelve una cadena vacía `""`:

```lors
algorithm genesis() -> whole
begin
    datum ruta_home : series = env_get("HOME");
    datum usuario : series = env_get("USER");

    reveal("Usuario actual: " + usuario);
    reveal("Directorio de inicio: " + ruta_home);

    result 0;
end
```

### 2. Ejecución de Comandos del Sistema: `execute_system`
Permite ejecutar cualquier comando en el shell del sistema operativo (vía `system()` de C) y devuelve un entero (`whole`) que representa el código de retorno del proceso:

```lors
algorithm genesis() -> whole
begin
    reveal("Creando directorio de respaldos...");
    datum codigo : whole = execute_system("mkdir -p respaldos");

    verify (codigo == 0) then
        reveal("Directorio creado sin errores.");
    otherwise
        reveal("Fallo al crear directorio, código: " + to_string(codigo));
    conclude

    result 0;
end
```

### 3. Salida Inmediata del Programa: `exit_program`
Si tu programa detecta una condición crítica o un error irreparable, puedes abortar la ejecución inmediatamente entregando un código de error al sistema con `exit_program(codigo : whole)`:

```lors
algorithm genesis() -> whole
begin
    datum archivo_clave : series = "licencia.key";

    verify (not file_exists(archivo_clave)) then
        reveal("Error fatal: No se encontró la clave de licencia.");
        exit_program(1); // Finaliza el programa con código de salida 1
    conclude

    reveal("Licencia verificada. Continuando ejecución...");
    result 0;
end
```

---

## 3. Ejemplo Completo: Flujo de Gestión de Archivos

Este programa integra todas las funciones en un flujo robusto:

```lors
algorithm genesis() -> whole
begin
    datum nombre_archivo : series = "registro_demo.txt";

    // 1. Escritura inicial
    file_write(nombre_archivo, "Línea 1: Registro creado\nLínea 2: Proceso completado");

    // 2. Comprobación y lectura
    verify (file_exists(nombre_archivo)) then
        datum contenido : series = file_read(nombre_archivo);
        reveal("=== Contenido leído de disco ===");
        reveal(contenido);
    conclude

    // 3. Limpieza de disco
    file_remove(nombre_archivo);
    reveal("Archivo limpiado correctamente.");

    result 0;
end
```
