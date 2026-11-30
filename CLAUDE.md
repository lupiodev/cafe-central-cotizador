# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Cotizador de desayunos para oficinas de Café Central. Lo usa el equipo desde la computadora. Es un solo archivo, `index.html`, con HTML, CSS y un poco de JavaScript juntos. No tiene dependencias, build ni servidor. Se abre con doble clic y debe seguir así: nada que haya que instalar y nada que dependa de internet. No guarda datos (sin localStorage).

## Precios de los paquetes (por persona, en dólares)

| Paquete   | Precio  |
|-----------|---------|
| Básico    | $8.00   |
| Completo  | $12.00  |
| Ejecutivo | $15.00  |

- En `index.html` cada precio aparece dos veces en su `<option>`: en `value` (número entero, el que se usa para calcular) y en el texto visible (`$8.00 por persona`). Si cambias un precio, cambia los dos y confirma con:
  ```bash
  grep -n "option value" index.html
  ```
- No cambies precios ni nombres de paquetes sin preguntar antes.
- El paquete de $12 se llama **Completo** a propósito. En la página web (`../cafe-central-web/index.html`) se llama "Clásico"; no cambies ninguno de los dos sin preguntar.

## Regla del descuento

- **Desde 20 personas (20 incluidas): 10 % de descuento sobre el subtotal.** Con 19 o menos no hay descuento y la fila muestra `$0.00`.
- Está en las constantes `PORCENTAJE_DESCUENTO` y `MINIMO_DESCUENTO` del `<script>`, y en el texto visible de `.nota` ("Desde 20 personas: 10 % de descuento."). Si cambia la regla, cambia las tres cosas.

## Cálculo

- Todo en centavos enteros para evitar errores de redondeo: `subtotal = precio × personas`, `descuento = round(subtotal × 10 / 100)` si aplica, `total = subtotal − descuento`.
- Formato de dinero: `$` y dos decimales (`$180.00`).
- Solo se aceptan números enteros mayores que 0. Si el campo está vacío, es 0, negativo o tiene decimales, se muestra el aviso "Escribe un número de personas mayor que 0." y nunca un total.

## Estilo

Igual al de la página de Café Central: mismas variables de `:root` (`--fondo`, `--texto`, `--acento`, `--acento-oscuro`, `--linea`…), fuentes del sistema, encabezado con degradado terracota y `.tarjeta` blanca. Si cambia el estilo de la web, cópialo aquí. Todo el texto en español.

## Cómo revisar cambios

Abre `index.html` en el panel del navegador y comprueba estos casos (todos deben pasar):

- 10 personas, Completo → total $120.00
- 25 personas, Básico → subtotal $200.00, descuento $20.00, total $180.00
- 20 personas, Ejecutivo → subtotal $300.00, descuento $30.00, total $270.00
- 0 personas → aviso, sin total
- Recargar la página → sigue calculando bien y la consola no muestra errores.
