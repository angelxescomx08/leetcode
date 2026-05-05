# 14. Prefijo Común más Largo

| Dificultad | Tema | Estado |
|------------|------|--------|
| 🟢 Fácil | Cadenas | Intentado |

## Problema

Escribe una función que encuentre el prefijo común más largo entre un arreglo de cadenas.

Si no existe un prefijo común, retorna una cadena vacía `""`.

## Ejemplos

**Ejemplo 1**
```
Entrada: strs = ["flower","flow","flight"]
Salida:  "fl"
```

**Ejemplo 2**
```
Entrada: strs = ["dog","racecar","car"]
Salida:  ""
```
> No existe ningún prefijo común entre las cadenas de entrada.

## Restricciones

- `1 <= strs.length <= 200`
- `0 <= strs[i].length <= 200`
- `strs[i]` contiene solo letras minúsculas del inglés (si no está vacío)
