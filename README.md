# Demo · Reserva embebida de HalpMe

Página estática que simula la web de un negocio, para que el equipo de HalpMe pruebe y enseñe la reserva embebida (`/embed/b/:slug`) sin tener una web propia.

**URL:** https://halpmee.github.io/embed-demo/

## Uso

1. En la webapp de HalpMe, con la cuenta del negocio: **Ajustes › Enlace › «Insertar en tu web»**. Activa la reserva embebida y escribe como dominio `https://halpmee.github.io`.
2. Abre la URL de la demo, pega el enlace de reservas del negocio (o su slug) y pulsa «Ver reservas». Opcional: el nombre que se mostrará en la cabecera.
3. «Copiar enlace de esta demo» guarda el negocio en la URL (`?b=slug&nombre=...`) para compartirla.

Requisitos: el interruptor de la plataforma (`/bo/admin/embed-reservas`) encendido, un negocio en Colombia y un plan de pago. Las reservas hechas aquí son reales.

No carga nada más que el iframe y el script de `halpme.ee`, exactamente como el código que da Ajustes. No tiene analítica.
