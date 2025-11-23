# jtSnippets

![jtSnippets](https://s6.imgcdn.dev/YKtn9S.png)

¡Snippets de las librerías NPM de @javiert.dev para acelerar tu desarrollo!

Lee esto en [Inglés](https://github.com/javiertdev/jtSnippets/blob/main/README.md)

## Features

### Code Snippets

![jtSnippets](https://s6.imgcdn.dev/YKtkPH.png)

Colección completa de snippets organizados por librería para acelerar tu desarrollo con las utilidades de @javiert.dev.

#### Core

Snippets para importar y configurar las librerías JT:
- `jt-core-import` - Importar todas las librerías JT usando ES6 modules
- `jt-core-setup` - Configurar la constante jt con todas las librerías

#### Basic

Snippets básicos de programación para JavaScript/TypeScript:
- `jt-cl` - Declaración de console log
- `jt-fn` - Declara una función
- `jt-af` - Declara una función flecha
- `jt-interface` - Declara un interfaz
- `jt-type` - Declara un tipo

#### jtEssentials

[![jtSnippets - jtEssentials](https://s6.imgcdn.dev/YKWtzh.png)](https://www.npmjs.com/package/@javiert.dev/essentials)

Snippets completos para [@javiert.dev/essentials](https://www.npmjs.com/package/@javiert.dev/essentials) con todas las utilidades organizadas por módulo:

**Data Module (5 snippets):**
- `jt-essentials-data-stringify` - Serialización de datos con encriptación opcional
- `jt-essentials-data-parse` - Deserialización de datos con desencriptación opcional
- `jt-essentials-data-encrypt` - Encriptación AES
- `jt-essentials-data-decrypt` - Desencriptación AES
- `jt-essentials-data-usid` - Generación de IDs únicos estáticos

**Text Module (6 snippets):**
- `jt-essentials-text-capitalize` - Capitalizar palabras
- `jt-essentials-text-camelCase` - Convertir a camelCase
- `jt-essentials-text-kebabCase` - Convertir a kebab-case
- `jt-essentials-text-snakeCase` - Convertir a snake_case
- `jt-essentials-text-reverse` - Invertir texto
- `jt-essentials-text-normalize` - Normalizar texto (quitar acentos)

**Date Module (13 snippets):**
- `jt-essentials-date-format` - Formatear fechas
- `jt-essentials-date-parseTimezone` - Convertir zonas horarias
- `jt-essentials-date-daysBetween` - Calcular días entre fechas
- `jt-essentials-date-time-add` - Sumar tiempo a una fecha
- `jt-essentials-date-time-sub` - Restar tiempo a una fecha
- `jt-essentials-date-days-add` - Sumar días a una fecha
- `jt-essentials-date-days-sub` - Restar días a una fecha
- `jt-essentials-date-months-add` - Sumar meses a una fecha
- `jt-essentials-date-months-sub` - Restar meses a una fecha
- `jt-essentials-date-years-add` - Sumar años a una fecha
- `jt-essentials-date-years-sub` - Restar años a una fecha
- `jt-essentials-date-getAge` - Calcular edad
- `jt-essentials-date-getDayOfWeek` - Obtener nombre del día
- `jt-essentials-date-getMonth` - Obtener nombre del mes

**Util Module (9 snippets):**
- `jt-essentials-util-mask` - Enmascarar texto
- `jt-essentials-util-blob` - Crear URLs de blob
- `jt-essentials-util-download` - Descargar archivos
- `jt-essentials-util-isMobile` - Detectar dispositivos móviles
- `jt-essentials-util-theme-get` - Obtener el theme configurado
- `jt-essentials-util-theme-set` - Establecer el theme
- `jt-essentials-util-theme-browser` - Obtener el theme del navegador
- `jt-essentials-util-lang-get` - Obtener el idioma configurado
- `jt-essentials-util-lang-set` - Establecer el idioma
- `jt-essentials-util-lang-browser` - Obtener el idioma del navegador

**Gen Module (4 snippets):**
- `jt-essentials-gen-password` - Generar contraseñas
- `jt-essentials-gen-loremIpsum` - Generar texto Lorem Ipsum
- `jt-essentials-gen-ip-v4` - Generar direcciones IPv4
- `jt-essentials-gen-ip-v6` - Generar direcciones IPv6

**Log Module (6 snippets):**
- `jt-essentials-log-setup` - Configurar logging
- `jt-essentials-log-get` - Obtener logs
- `jt-essentials-log-push` - Agregar entradas de log
- `jt-essentials-log-clear` - Limpiar logs
- `jt-essentials-log-remove` - Eliminar todos los logs
- `jt-essentials-log-export` - Exportar logs a JSON

#### jtCedula

[![jtSnippets - jtCedula](https://s6.imgcdn.dev/YKW1B9.png)](https://www.npmjs.com/package/@javiert.dev/cedula)

Snippets completos para [@javiert.dev/cedula](https://www.npmjs.com/package/@javiert.dev/cedula) con todas las utilidades para RUN/RUT chilenos y números de documento:

**Run Module (6 snippets):**
- `jt-cedula-run-validate` - Validar RUN/RUT
- `jt-cedula-run-dv` - Calcular dígito verificador del RUN/RUT
- `jt-cedula-run-format` - Formatear RUN/RUT
- `jt-cedula-run-unformat` - Desformatear RUN/RUT
- `jt-cedula-run-generate` - Generar RUN/RUT aleatorio
- `jt-cedula-run-getAge` - Calcular edad desde RUN/RUT

**DocumentNumber Module (4 snippets):**
- `jt-cedula-documentNumber-unformat` - Desformatear número de documento
- `jt-cedula-documentNumber-format` - Formatear número de documento
- `jt-cedula-documentNumber-validate` - Validar número de documento
- `jt-cedula-documentNumber-generate` - Generar número de documento aleatorio

#### jtTransform

[![jtSnippets - jtTransform](https://s6.imgcdn.dev/YKWB68.png)](https://www.npmjs.com/package/@javiert.dev/transform)

Snippets completos para [@javiert.dev/transform](https://www.npmjs.com/package/@javiert.dev/transform) con todas las utilidades de transformación:

**Numbers Module (2 snippets):**
- `jt-transform-numberToLetter` - Convertir números a letras en español
- `jt-transform-letterToNumber` - Convertir letras en español a números

**Size Module (2 snippets):**
- `jt-transform-size-format` - Formatear bytes a tamaño legible
- `jt-transform-size-unformat` - Convertir tamaño legible a bytes

**NATO Module (2 snippets):**
- `jt-transform-nato-format` - Convertir texto a alfabeto fonético NATO
- `jt-transform-nato-unformat` - Convertir alfabeto fonético NATO a texto

**Morse Module (2 snippets):**
- `jt-transform-morse-format` - Convertir texto a código Morse
- `jt-transform-morse-unformat` - Convertir código Morse a texto

**Braille Module (2 snippets):**
- `jt-transform-braille-format` - Convertir texto a Braille
- `jt-transform-braille-unformat` - Convertir Braille a texto

**Date Module (2 snippets):**
- `jt-transform-date-weekDay` - Obtener nombre del día de la semana localizado
- `jt-transform-date-month` - Obtener nombre del mes localizado

**Color Module (6 snippets):**
- `jt-transform-color-toRGB` - Convertir color a objeto RGB
- `jt-transform-color-toRGBA` - Convertir color a objeto RGBA
- `jt-transform-color-toHex` - Convertir color a hexadecimal
- `jt-transform-color-toCMYK` - Convertir color a CMYK
- `jt-transform-color-toCMYB` - Convertir color a CMYB (alias para CMYK)
- `jt-transform-color-toAll` - Convertir color a todos los formatos

#### jtYxtus

[![jtSnippets - jtYxtus](https://s6.imgcdn.dev/YKte7y.png)](https://www.npmjs.com/package/@javiert.dev/yxtus)

Snippets completos para [@javiert.dev/yxtus](https://www.npmjs.com/package/@javiert.dev/yxtus) con utilidades de parseo de texto a HTML:

**Core (2 snippet):**
- `jt-yxtus-parse` - Parsea el texto a HTML usando jtYxtus
- `jt-yxtus-document` - Genera un documento con output en HTML y anclas para navegación usando jtYxtus

#### Cómo usar:
1. Instala la extensión jtSnippets
2. En cualquier archivo JavaScript/TypeScript, escribe "jt-" para ver todos los snippets disponibles
3. Selecciona el snippet deseado y presiona Tab para completar
4. Los parámetros con `${1:param}` se pueden navegar con Tab

> **Nota:** Todos los snippets tienen versiones completas y cortas:
> - `jt-essentials-data-stringify` → `jt-ess-data-stringify`
> - `jt-cedula-run-validate` → `jt-ced-run-validate`
> - `jt-transform-size-format` → `jt-trans-size-format`
> - `jt-yxtus-parse` → `jt-yxt-parse`

## Requirements

Esta extensión requiere que tengas instaladas las librerías de @javiert.dev, ya sea una sola o todas.  

Puedes instalarlas todas juntas de esta forma:

```bash
npm install @javiert.dev/essentials @javiert.dev/cedula @javiert.dev/transform @javiert.dev/yxtus
```

```bash
pnpm install @javiert.dev/essentials @javiert.dev/cedula @javiert.dev/transform @javiert.dev/yxtus
```

## Importante

- Los snippets están optimizados para el uso con la constante `jt` configurada (puedes usar el snippet `jt-core-setup` para configurarla).
- Asegúrate de importar las librerías que vayas usar antes de usar los snippets.
- Puedes usar una sola o todas las librerías a la vez.

**¡Disfruta programando con jtSnippets!**
