# Changelog

## v1.0.0

- Initial release of jtSnippets extension.
- **jtSnippets - Core**: Import and setup snippets for JT libraries.
    - `jt-core-import`: Import all JT libraries using ES6 modules.
    - `jt-core-setup`: Configure the jt constant with all libraries.
- **jtSnippets - Basic**: Basic programming snippets for JavaScript/TypeScript.
    - Console log, function declarations, arrow functions, interfaces, type aliases.
- **jtSnippets - Essentials**: Complete collection of snippets for jt@essentials library.
    - **Data Module (5 snippets)**: stringify, parse, encrypt, decrypt, usid.
    - **Text Module (6 snippets)**: capitalize, camelCase, kebabCase, snakeCase, reverse, normalize.
    - **Date Module (13 snippets)**: format, parseTimezone, daysBetween, time operations, days operations, months operations, years operations, getAge, getDayOfWeek, getMonth.
    - **Util Module (9 snippets)**: mask, blob, download, isMobile, theme operations, language operations.
    - **Gen Module (4 snippets)**: password, loremIpsum, ip.v4, ip.v6.
    - **Log Module (6 snippets)**: setup, get, push, clear, remove, export.
- All snippets use "jt-" prefix for easy discovery.
- Support for both JavaScript and TypeScript.
- Spanish descriptions with file path references.
- **jtSnippets - Cedula**: Complete collection of snippets for jt@cedula library.
    - **Run Module (6 snippets)**: validate, dv, format, unformat, generate, getAge.
    - **DocumentNumber Module (4 snippets)**: unformat, format, validate, generate.
- **jtSnippets - Transform**: Complete collection of snippets for jt@transform library.
    - **Numbers Module (2 snippets)**: numberToLetter, letterToNumber.
    - **Size Module (2 snippets)**: format, unformat.
    - **NATO Module (2 snippets)**: format, unformat.
    - **Morse Module (2 snippets)**: format, unformat.
    - **Braille Module (2 snippets)**: format, unformat.
    - **Date Module (2 snippets)**: weekDay, month.
    - **Color Module (6 snippets)**: toRGB, toRGBA, toHex, toCMYK, toCMYB, toAll.
- **jtSnippets - Yxtus**: Complete collection of snippets for jt@yxtus library.
    - **Parse Module (2 snippet)**: parse, document.

## Roadmap

- [x] jtSnippets - Core: Import and setup snippets
- [x] jtSnippets - Basic
- [x] jtSnippets - jtEssentials
- [x] jtSnippets - jtCedula
- [x] jtSnippets - jtTransform
- [x] jtSnippets - jtYxtus