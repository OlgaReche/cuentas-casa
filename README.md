# Cuentas de Casa

Aplicación web de contabilidad doméstica: ingresos y gastos de cada mes, gastos fijos, suscripciones, pagos a plazos, hipoteca, dinero prestado y ahorro.

**Pruébala:** https://olgareche.github.io/cuentas-casa/

## Por qué la hice

Vengo de trabajar más de seis años en administración y finanzas, y quería controlar las cuentas de casa con la misma claridad: saber cada mes cuánto falta por llegar, cuánto me quedará a fin de mes y en qué se va el dinero. Las hojas de cálculo se me quedaban cortas, así que diseñé mi propia aplicación.

## Qué hace

- **Mes:** cada mes se abre con los ingresos y gastos fijos, y se marca lo que ya se ha cobrado o pagado. Calcula lo que falta por llegar y el saldo previsto a fin de mes.
- **Fijos:** ingresos y gastos que se repiten cada mes, y gastos anuales (seguro, IBI…) que se añaden solos en el mes que toca.
- **Aplicaciones:** suscripciones mensuales y anuales.
- **Tarjeta y plazos:** recibo de la tarjeta y compras a plazos, con las cuotas que quedan y cuándo terminan.
- **Hipoteca:** a partir del capital, el interés y los años calcula la cuota mensual (sistema francés), el capital pendiente y los intereses pagados.
- **Préstamos:** dinero prestado a otras personas y lo que falta por devolver.
- **Ahorro:** saldo del ahorro con sus movimientos.
- **Año:** resumen anual con gráfica de evolución y los gastos más grandes.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks, en un solo archivo.
- Gráficas dibujadas con SVG.
- Los datos se guardan en el `localStorage` del navegador (en esta versión no hay servidor).

## Cómo se hizo

La idea, las funcionalidades y el diseño de cómo debía funcionar son míos. El código lo escribí con ayuda de IA (Claude), revisando y ajustando cada parte.

## Cómo usarla en local

Descarga el repositorio y abre `index.html` en el navegador. Los datos se quedan en ese navegador.

## Autora

Olga — estudiante de Desarrollo de Aplicaciones Web (DAW).

