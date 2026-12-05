# Declaración de uso de IA / AI usage statement

🇪🇸 [Español](#español) · 🇬🇧 [English](#english)

## Español

### Sistema utilizado
Claude (Anthropic). Solo compartí código público y documentación de este proyecto y de la librería
[express-validator-regex-timeout-sm](https://github.com/Smejia11/express-validator-regex-timeout-sm);
ningún dato privado, credencial ni información de terceros.

### Qué hizo la IA
- Borradores del README de la librería y de esta página.
- Opciones de titulares, traducción al inglés y ejemplos de código.
- Revisión crítica de mis argumentos de diseño.

### Qué hice yo
- El diseño de la librería y sus decisiones (`node:vm` frente a `worker_threads`, timeout frente a RE2).
- Elegir entre las opciones propuestas y definir el estilo visual.
- Verificar cada dato de la página contra el repositorio antes de publicarlo.

### Errores detectados durante la revisión
- **Conteo de tests:** la página decía 25 archivos; eran 12 (verificado con
  `(Get-ChildItem test -Recurse -Filter *.test.*).Count`).
- **Provenance:** un borrador afirmaba que las versiones estaban firmadas por CI; la v1.0.0 se publicó
  manualmente con 2FA, así que la afirmación se corrigió.
- **Dependencias:** la IA sugirió una versión de `express-validator` que no existía en npm; se detectó
  con el error `ETARGET` al instalar y se corrigió.

### Responsabilidad
El resultado refleja mi comprensión y mi criterio. Asumo la responsabilidad total de la precisión y la
presentación de este contenido.

Proceso aplicado siguiendo el marco de las 4D (Delegación, Descripción, Discernimiento y Diligencia)
del curso *AI Fluency* de Anthropic Academy.

## English

### System used
Claude (Anthropic). I only shared public code and documentation from this project and from the
[express-validator-regex-timeout-sm](https://github.com/Smejia11/express-validator-regex-timeout-sm)
library; no private data, credentials or third-party information.

### What the AI did
- Drafts of the library's README and of this page.
- Headline options, the English translation and code examples.
- Critical review of my design arguments.

### What I did
- The library's design and its decisions (`node:vm` vs `worker_threads`, timeout vs RE2).
- Choosing between the proposed options and defining the visual style.
- Verifying every claim on the page against the repository before publishing it.

### Errors caught during review
- **Test count:** the page said 25 files; there were 12 (verified with
  `(Get-ChildItem test -Recurse -Filter *.test.*).Count`).
- **Provenance:** a draft claimed releases were signed by CI; v1.0.0 was published manually with 2FA,
  so the claim was corrected.
- **Dependencies:** the AI suggested an `express-validator` version that did not exist on npm; it was
  caught by an `ETARGET` error on install and fixed.

### Responsibility
The result reflects my own understanding and judgement. I take full responsibility for the accuracy
and presentation of this content.

Process followed using the 4D framework (Delegation, Description, Discernment and Diligence) from
Anthropic Academy's *AI Fluency* course.
