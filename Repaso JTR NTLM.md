
## ¿Qué es un hash NTLM?

Cuando sacamos los hashes con `hashdump` en Volatility, el output tiene este formato:

```
Usuario:RID:hashLM:hashNTLM:::
```

El hash LM es antiguo y en sistemas modernos suele estar vacío (aparece como `aad3b435b51404eeaad3b435b51404ee`, que significa "sin contraseña LM"). El que nos interesa es el **hash NTLM**, que es el de la derecha.

Ejemplo real de un hashdump:

```
Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Pepito:1001:aad3b435b51404eeaad3b435b51404ee:a7c3b2c6fbb5772aa6cc389d940f5ffb:::
```

El hash `31d6cfe0d16ae931b73c59d7e0c089c0` es especial, significa que la cuenta **no tiene contraseña**. Si lo ves, esa cuenta está vacía.

---

## Preparar el fichero

Guardamos el output del hashdump en un fichero de texto, directamente desde Volatility:

```powershell
.\volatility_2.6_win64_standalone.exe -f "mem.raw" --profile=<PERFIL> hashdump > hashes.txt
```

O copiar y pegar el resultado en un `hashes.txt` a mano. El fichero tiene que tener el formato tal cual sale del hashdump, una línea por usuario. John lo entiende directamente.

---

## Tipos de ataque

### 1. Ataque por diccionario

Lo más rápido. Le pasamos un diccionario de contraseñas conocidas (como rockyou.txt) y John prueba todas:

```bash
john --format=NT --wordlist=/ruta/rockyou.txt hashes.txt
```

- `--format=NT` le dice a John que son hashes NTLM
- `--wordlist` es el diccionario a usar

### 2. Ataque por fuerza bruta incremental

Si no tenemos diccionario o no funciona, fuerza bruta probando todas las combinaciones posibles:

```bash
john --format=NT --incremental hashes.txt
```

Esto tarda mucho porque prueba TODAS las combinaciones posibles de todos los caracteres.

### 3. Ataque por máscara

Aquí es donde se pone interesante. Si sabemos algo de la contraseña (longitud, tipo de caracteres, posiciones fijas, etc.) podemos reducir el espacio de búsqueda muchísimo.

---

## Máscaras: los placeholders

Los placeholders son los comodines que le dicen a John qué tipo de carácter probar en cada posición:

|Placeholder|Qué representa|Caracteres|
|---|---|---|
|`?l`|Minúsculas|a-z|
|`?u`|Mayúsculas|A-Z|
|`?d`|Dígitos|0-9|
|`?s`|Símbolos especiales|!@#$%^&*()...|
|`?a`|Todos los imprimibles|minúsculas + mayúsculas + dígitos + símbolos|
|`?1` a `?9`|Charset personalizado|lo que tú definas|

---

## Ejemplos de máscara según lo que sepamos

### Solo sabemos la longitud

Si sabemos que la contraseña tiene **8 caracteres** pero no sabemos qué tipo:

```bash
john --format=NT --mask='?a?a?a?a?a?a?a?a' hashes.txt
```
### Sabemos longitud + solo minúsculas

Contraseña de 8 caracteres, solo letras minúsculas:

```bash
john --format=NT --mask='?l?l?l?l?l?l?l?l' hashes.txt
```
### Sabemos longitud + solo mayúsculas

```bash
john --format=NT --mask='?u?u?u?u?u?u?u?u' hashes.txt
```
### Sabemos longitud + solo dígitos

Contraseña numérica de 6 cifras (tipo PIN):

```bash
john --format=NT --mask='?d?d?d?d?d?d' hashes.txt
```
### Sabemos longitud + minúsculas y dígitos mezclados

Contraseña de 8 caracteres que puede tener minúsculas y números, definimos un charset personalizado:

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='?l?d' hashes.txt
```

- `-1='?l?d'` define el charset 1 como minúsculas + dígitos (36 caracteres posibles)
- Se pueden combinar placeholders dentro de la definición del charset

### Sabemos longitud + mayúsculas y minúsculas

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='?l?u' hashes.txt
```

### Sabemos longitud + todo tipo de letras y números

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='?l?u?d' hashes.txt
```

---

## Charsets personalizados con letras concretas

Si nos dicen que ciertas teclas están desgastadas o sabemos qué letras puede contener la contraseña, definimos un charset solo con esas letras.

### Ejemplo: la contraseña solo contiene las letras x, y, z, w

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='xyzw' hashes.txt
```

### Ejemplo: la contraseña contiene los dígitos 1, 3, 5, 7 y las letras a, b

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='1357ab' hashes.txt
```

### Ejemplo: la contraseña tiene letras r, s, t, e más cualquier dígito

```bash
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='rste0123456789' hashes.txt
```

---

## Múltiples charsets personalizados

Se pueden definir hasta 9 charsets (de `-1` a `-9`), útil cuando sabemos que ciertas posiciones tienen ciertos caracteres.

### Ejemplo: primera letra mayúscula, resto minúsculas

```bash
john --format=NT --mask='?u?l?l?l?l?l?l?l' hashes.txt
```

### Ejemplo: empieza por mayúscula, 6 minúsculas y termina en dígito

```bash
john --format=NT --mask='?u?l?l?l?l?l?l?d' hashes.txt
```

### Ejemplo: sabemos que las posiciones 1-4 son letras y las 5-8 son dígitos

```bash
john --format=NT --mask='?l?l?l?l?d?d?d?d' hashes.txt
```

### Ejemplo: sabemos que la posición 3 es siempre una "x"

Se pone el carácter fijo directamente:

```bash
john --format=NT --mask='?l?lx?l?l?l?l?l' hashes.txt
```

---

## Rangos de longitud

Si no sabemos la longitud exacta pero sabemos un rango, por ejemplo entre 6 y 10 caracteres:

```bash
john --format=NT --mask='?l?l?l?l?l?l' --min-length=6 --max-length=10 hashes.txt
```

John probará primero las de 6, luego 7, luego 8... hasta 10.

---
## Ver contraseñas crackeadas

Cuando John termina, para ver las contraseñas encontradas:

```bash
john --show --format=NT hashes.txt
```

---

## Resumen

```bash
# Diccionario
john --format=NT --wordlist=rockyou.txt hashes.txt

# Fuerza bruta pura
john --format=NT --incremental hashes.txt

# Máscara 8 minúsculas
john --format=NT --mask='?l?l?l?l?l?l?l?l' hashes.txt

# Máscara con charset personalizado
john --format=NT --mask='?1?1?1?1?1?1?1?1' -1='caracteres' hashes.txt

# Diccionario + reglas
john --format=NT --wordlist=dic.txt --rules hashes.txt

# Ver resultados
john --show --format=NT hashes.txt
```