# contador-cmi

Contador PÚBLICO de la promoción de apertura del CMI Premium (49 USD): dos lotes de 50 lugares. El lote 1 cierra a los 50
o el 15 de febrero de 2027; el lote 2 abre en cuanto el 1 se agota (o el 16 de febrero) y cierra a los 50 o el 31 de marzo
de 2027. Los lugares no vendidos de un lote que cierra por fecha no pasan al siguiente.
La App del Código Maestro lo lee en `contador.json` (GitHub Pages) cuando el cliente toca «Ver cuántos lugares quedan».

REGLAS DE ESTE REPOSITORIO
- Lleva SOLO el número del contador y su fecha. Nunca un nombre, un folio, un pago ni ningún dato de nadie.
- Lo actualiza la fábrica cuando el Director confirma un pago de Premium.
- En cada lote, `tomados` es un número entero entre 0 y `total`, y `hasta` es la fecha de cierre (AAAA-MM-DD).
