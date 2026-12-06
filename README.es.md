[Read in English](README.md)

# Encargado

Un panel web para quien alquila departamentos y oficinas: unidades, inquilinos, contratos, quién debe qué, cobros y recibos. Hecho en Resistencia, Argentina, y en funcionamiento en https://encargado.com.ar.

> Esto es una vitrina. El código es privado porque Encargado es un producto que vendemos. Lo podemos recorrer juntos en una llamada.

## Capturas

| | |
|---|---|
| ![Tablero de unidades](screenshots/01-units-board.png) | ![Ingreso](screenshots/02-sign-in.png) |
| Tablero de unidades: cada una muestra si está al día, si debe, si está reservada o libre. | Ingreso desde el celular. El panel se puede instalar en la pantalla de inicio. |

Datos de ejemplo, sin información de clientes reales.

## El problema

Un dueño con unas decenas de unidades suele llevar los alquileres en planillas y chats de WhatsApp. La mora depende de cada contrato, y los aumentos siguen índices oficiales (ICL o IPC) que hay que buscar y aplicar a mano. Saber "quién me debe este mes y cuánto" lleva tiempo y es fácil equivocarse.

## Qué hace

El panel lo usa solo el administrador. Los inquilinos no tienen cuenta.

**Unidades y edificios**
- Tablero de unidades con un color por estado: al día, debe, reservada, libre.
- Edificios con sus unidades; se pueden cargar varias unidades de un edificio de una vez.
- Buscador y filtros por tipo, estado y edificio. Los filtros quedan en la dirección, así el botón de volver los conserva.

**Inquilinos y contratos**
- Datos del inquilino con DNI o CUIT, frente y dorso del documento y hasta seis fotos, guardados en privado.
- Contratos con día de vencimiento, días de gracia, regla de mora, índice y cada cuánto se actualiza, y depósito de garantía.
- Carga guiada en tres pasos para pasar de una unidad libre a un contrato nuevo. Dos contratos no se pueden superponer en la misma unidad.
- Documentos guardados en cada contrato.

**Cargos y deudas**
- El alquiler de cada mes se genera solo. Las expensas, los servicios y los ajustes se cargan con su motivo.
- Lista de quién debe, cuánto y hace cuántos días, separada por concepto (alquiler, expensas, servicios, recargos).

**Cobros**
- Pagos totales o parciales, en efectivo o por transferencia.
- Cada pago tiene su recibo numerado, en PDF o como mensaje de WhatsApp que el dueño manda con un toque.

**Aumentos, reservas y avisos**
- Cuando a un contrato le toca aumento, el panel propone el monto nuevo con el ICL (Banco Central) o el IPC (INDEC) oficiales. El dueño lo confirma o lo corrige.
- Reservas de unidades libres con seña y fecha de vencimiento.
- Cada pago llega a un grupo de Telegram, con un resumen todos los lunes y el comando /resumen para pedirlo cuando se quiera.

## Cómo está hecho

- Cloudflare Pages, con Pages Functions para la API.
- Cloudflare D1 (SQLite) para los datos, R2 para los archivos y un Worker aparte con horario para los cargos del mes, las reservas vencidas y la cola de avisos.
- JavaScript sin framework en el navegador. Tipografías servidas desde el propio sitio.
- Resend para los códigos de ingreso por mail y la API de bots de Telegram para los avisos.
- Tests con el runner de Node contra una base SQLite en memoria armada con las migraciones reales.

Decisiones que se pueden contar:

- **La plata se guarda en centavos enteros y todo saldo se calcula en el servidor.** La mora, los pagos parciales y los saldos salen de un solo módulo, así el tablero, la lista de deudas y el recibo nunca dicen cosas distintas.
- **Registrar un pago no se duplica.** El formulario manda una clave que se genera al abrirlo, así un doble toque o un reintento con mala conexión deja un solo pago.
- **Un equipo nuevo pide un código por mail.** En un celular que el dueño ya usó alcanzan el mail y la clave; en uno nuevo, además, un código de seis dígitos que vence a los diez minutos, con frenos por dirección y por cuenta.
- **La app instalada no guarda datos de inquilinos en el celular.** El service worker solo guarda la pantalla sin conexión; la API y las páginas del panel siempre vienen de la red, así un celular prestado no se queda con deudas ni teléfonos después de cerrar la sesión.
- **Un cobro nunca espera a Telegram.** El aviso queda en cola en el mismo lote de la base que el pago y sale después, con reintentos, así una caída de Telegram no frena ni pierde nada.

## Estado

En producción en https://encargado.com.ar desde octubre de 2026, con su primer cliente administrando departamentos y oficinas. 57 commits y más de 180 tests automáticos.

## Contacto

Hecho por Celfar, Resistencia, Argentina. https://celfar.com.ar
