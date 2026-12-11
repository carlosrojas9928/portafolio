# Facturación freelance (Cobrando)

**Cotizaciones, facturas y control de cobros para freelancers, con recordatorios automáticos.**

![Estado](https://img.shields.io/badge/estado-terminado-166B48)
![Stack](https://img.shields.io/badge/stack-Next.js%20%C2%B7%20NestJS%20%C2%B7%20Prisma%20%C2%B7%20PostgreSQL-3450D3)

[← Volver al portafolio](../../README.md)

---

## Resumen

Herramienta para que freelancers e independientes (fotógrafos, diseñadores, tutores) generen facturas, compartan un **link público de pago** con sus clientes y lleven control de qué está **pagado**, **pendiente** o **vencido**, con recordatorios automáticos por email.

Un solo tipo de usuario principal (el freelancer), con foco en dashboards, estados de pago y tareas programadas.

## Estado

✅ **Terminado.** Funcional de punta a punta con pruebas unitarias en los servicios de clientes, facturas y pagos. Despliegue en dominio público pendiente.

## Funcionalidades

- Autenticación con JWT y rotación de refresh tokens (hasheados, con detección de reutilización)
- Gestión de clientes (crear, editar, ver detalle con sus facturas)
- Facturas con múltiples ítems, numeración propia por freelancer y total calculado en el servidor
- Estados de factura: pagada, pendiente, vencida
- Link público de factura (`/invoice/[publicId]`) con instrucciones de pago, sin necesidad de login
- Pagos con comprobante: el freelancer los registra, o el cliente los sube desde el link público y quedan pendientes de revisión (confirmar o rechazar)
- El estado de la factura se recalcula solo con los pagos confirmados
- Recordatorios automáticos por email antes y después del vencimiento
- Dashboard con ingresos del mes, facturas pendientes y vencidas, y total de clientes

## Stack técnico

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js (App Router) · TypeScript · Tailwind CSS |
| Backend | NestJS · Prisma ORM |
| Base de datos | PostgreSQL |
| Autenticación | JWT + refresh tokens con rotación |
| Pagos | Manual (Nequi / transferencia directa), sin pasarela automática |
| Tareas programadas | `@nestjs/schedule` (cron diario a las 8:00 a.m.) |
| Notificaciones | Email (módulo de correo) |
| Pruebas | Jest (servicios de clientes, facturas y pagos) |

## Modelo de datos

- **Usuario** — el freelancer, con datos de Nequi y contador de facturas
- **RefreshToken** — hash del token, vencimiento y revocación
- **Cliente** — nombre, correo, teléfono, notas
- **Factura** — número por freelancer, estado (`PENDING`, `PAID`, `OVERDUE`), vencimiento, total y `publicId` para el link público
- **ÍtemFactura** — `facturaId`, descripción, cantidad, precio unitario
- **Pago** — monto, comprobante y estado (`PENDING_REVIEW`, `CONFIRMED`)

## Identidad visual

Misma base de estilo que KNORIX, con un tono sobrio y profesional.

| Uso | Color | Hex |
|-----|-------|-----|
| Fondo principal | Gris azulado muy claro | `#F5F6FA` |
| Acento primario | Azul confianza | `#3450D3` |
| Estado pagada | Verde | `#166B48` |
| Estado pendiente | Naranja | `#9C5C0A` |

## Capturas

### Panel del freelancer

| Dashboard | Facturas |
|:---:|:---:|
| ![Dashboard](screenshots/dashboard.png) | ![Facturas](screenshots/facturas.png) |
| Ingresos del mes y facturas pendientes | Lista con estados pagada, pendiente y vencida |

| Clientes | Nueva factura |
|:---:|:---:|
| ![Clientes](screenshots/clientes.png) | ![Nueva factura](screenshots/factura-nueva.png) |
| Gestión de clientes | Formulario con ítems y total calculado |

| Detalle de factura |
|:---:|
| ![Detalle](screenshots/factura-detalle.png) |
| Ítems, estado y pagos registrados |

### Lo que ve el cliente

| Link público | En móvil |
|:---:|:---:|
| ![Factura pública](screenshots/factura-publica.png) | ![Móvil](screenshots/factura-publica-movil.png) |
| Factura con instrucciones de pago, sin login | La misma vista en ancho móvil |

### Calidad

| Pruebas |
|:---:|
| ![Tests](screenshots/tests.png) |
| `npm run test` en el backend |

## Snippets

> Fragmentos del código real, recortados a lo esencial.

### 1. Modelo de datos — `backend/prisma/schema.prisma`

El `publicId` permite compartir la factura sin exponer el id interno, y `@@unique([userId, number])` garantiza que cada freelancer tenga su propia numeración sin repetidos. El pago nace en `PENDING_REVIEW` hasta que el freelancer lo confirma.

```prisma
enum InvoiceStatus { PENDING PAID OVERDUE }
enum PaymentStatus { PENDING_REVIEW CONFIRMED }

model Invoice {
  id        String        @id @default(uuid())
  publicId  String        @unique @default(uuid())
  number    Int
  status    InvoiceStatus @default(PENDING)
  dueDate   DateTime
  total     Decimal       @default(0) @db.Decimal(12, 2)
  userId    String
  clientId  String
  items     InvoiceItem[]
  payments  Payment[]

  @@unique([userId, number])
  @@map("invoices")
}

model Payment {
  id         String        @id @default(uuid())
  amount     Decimal       @db.Decimal(12, 2)
  receiptUrl String?
  status     PaymentStatus @default(PENDING_REVIEW)
  invoiceId  String
  invoice    Invoice       @relation(fields: [invoiceId], references: [id], onDelete: Cascade)

  @@map("payments")
}
```

### 2. Creación de factura — `backend/src/invoices/invoices.service.ts`

El total se calcula en el servidor y el número de factura sale de un contador del usuario, incrementado dentro de una transacción: dos facturas simultáneas no pueden repetir número.

```ts
async create(userId: string, dto: CreateInvoiceDto) {
  await this.assertClientBelongsToUser(userId, dto.clientId);

  const total = this.calculateTotal(dto.items);

  return this.prisma.$transaction(async (tx) => {
    const { invoiceCounter } = await tx.user.update({
      where: { id: userId },
      data: { invoiceCounter: { increment: 1 } },
      select: { invoiceCounter: true },
    });

    return tx.invoice.create({
      data: {
        userId,
        clientId: dto.clientId,
        number: invoiceCounter,
        dueDate: new Date(dto.dueDate),
        subtotal: total,
        total,
        items: {
          create: dto.items.map((item) => ({
            description: item.description,
            quantity: item.quantity,
            unitPrice: item.unitPrice,
            total: item.quantity * item.unitPrice,
          })),
        },
      },
      include: { items: true, client: true },
    });
  });
}
```

### 3. Vista pública de la factura — `backend/src/invoices/invoices.service.ts`

El link público devuelve solo lo que necesita el cliente final: sin ids internos, sin notas y sin correo ni teléfono. Los datos de Nequi sí se incluyen porque son las instrucciones de pago.

```ts
async findByPublicId(publicId: string) {
  const invoice = await this.prisma.invoice.findUnique({
    where: { publicId },
    select: {
      publicId: true,
      number: true,
      status: true,
      dueDate: true,
      total: true,
      client: { select: { name: true } },
      items: { select: { id: true, description: true, quantity: true, unitPrice: true, total: true } },
      user: { select: { fullName: true, businessName: true, nequiPhone: true, nequiAccountHolder: true } },
    },
  });

  if (!invoice) throw new NotFoundException('Factura no encontrada');
  return invoice;
}
```

### 4. Pagos y estado de la factura — `backend/src/payments/payments.service.ts`

El cliente sube un comprobante desde el link público y queda pendiente de revisión. Solo los pagos confirmados cuentan: el estado de la factura se recalcula con ellos, y si un pago se elimina la factura vuelve a pendiente o vencida.

```ts
// Comprobante enviado por el cliente desde el link público
async createFromPublicLink(publicId: string, dto: CreatePublicPaymentDto) {
  const invoice = await this.prisma.invoice.findUnique({ where: { publicId } });

  if (!invoice) throw new NotFoundException('Factura no encontrada');
  if (invoice.status === InvoiceStatus.PAID) {
    throw new BadRequestException('Esta factura ya está pagada');
  }
  if (Number(dto.amount) > Number(invoice.total)) {
    throw new BadRequestException('El monto no puede superar el total de la factura');
  }

  await this.prisma.payment.create({
    data: {
      invoiceId: invoice.id,
      amount: Number(dto.amount),
      receiptUrl: dto.receiptUrl,
      status: PaymentStatus.PENDING_REVIEW,
    },
  });

  return { received: true };
}

// Suma solo pagos confirmados; si cubren el total → PAID
private async recalculateInvoiceStatus(invoiceId: string) {
  const invoice = await this.prisma.invoice.findUnique({
    where: { id: invoiceId },
    include: { payments: { where: { status: PaymentStatus.CONFIRMED } } },
  });
  if (!invoice) return;

  const totalPaid = invoice.payments.reduce((sum, p) => sum + Number(p.amount), 0);

  if (totalPaid >= Number(invoice.total)) {
    if (invoice.status !== InvoiceStatus.PAID) {
      await this.prisma.invoice.update({ where: { id: invoice.id }, data: { status: InvoiceStatus.PAID } });
    }
    return;
  }

  if (invoice.status === InvoiceStatus.PAID) {
    await this.prisma.invoice.update({
      where: { id: invoice.id },
      data: { status: invoice.dueDate < new Date() ? InvoiceStatus.OVERDUE : InvoiceStatus.PENDING },
    });
  }
}
```

### 5. Recordatorios automáticos — `backend/src/reminders/reminders.service.ts`

Una tarea programada que cada día a las 8:00 a.m. avisa de las facturas que vencen en los próximos 3 días y marca como vencidas las que ya pasaron su fecha, notificando al cliente.

```ts
@Cron(CronExpression.EVERY_DAY_AT_8AM)
async handleDailyReminders() {
  await this.sendUpcomingDueReminders();
  await this.markAndNotifyOverdueInvoices();
}

private async markAndNotifyOverdueInvoices() {
  const overdueInvoices = await this.prisma.invoice.findMany({
    where: { status: InvoiceStatus.PENDING, dueDate: { lt: new Date() } },
    include: { client: true, user: true },
  });

  for (const invoice of overdueInvoices) {
    await this.prisma.invoice.update({
      where: { id: invoice.id },
      data: { status: InvoiceStatus.OVERDUE },
    });

    if (!invoice.client.email) continue;

    await this.mailService.sendOverdueReminder({
      clientEmail: invoice.client.email,
      clientName: invoice.client.name,
      freelancerName: invoice.user.businessName ?? invoice.user.fullName,
      invoiceNumber: invoice.number,
      total: Number(invoice.total),
      dueDate: invoice.dueDate,
      publicId: invoice.publicId,
    });
  }
}
```

### 6. Rotación de refresh tokens — `backend/src/auth/auth.service.ts`

Cada refresh invalida el token usado y entrega un par nuevo. Los tokens se guardan hasheados (SHA-256, nunca en claro). Si se reutiliza un token ya rotado fuera de una ventana de gracia de 10 segundos, se interpreta como posible robo y se cierran todas las sesiones del usuario.

```ts
async refreshTokens(userId: string, refreshToken: string) {
  const stored = await this.prisma.refreshToken.findUnique({
    where: { tokenHash: this.hashToken(refreshToken) },
  });

  if (!stored || stored.userId !== userId) {
    await this.revokeAllSessions(userId);
    throw new UnauthorizedException('Sesión inválida');
  }

  if (stored.revokedAt) {
    if (Date.now() - stored.revokedAt.getTime() > REUSE_GRACE_MS) {
      await this.revokeAllSessions(userId);
    }
    throw new UnauthorizedException('Sesión inválida');
  }

  const user = await this.prisma.user.findUnique({ where: { id: userId } });
  if (!user) throw new UnauthorizedException('Usuario no encontrado');

  // Revocación atómica: si llegan dos peticiones con el mismo token, solo una lo consigue
  const revoked = await this.prisma.refreshToken.updateMany({
    where: { id: stored.id, revokedAt: null },
    data: { revokedAt: new Date() },
  });
  if (revoked.count === 0) throw new UnauthorizedException('Sesión inválida');

  return this.issueTokens(user.id, user.email);
}
```

### 7. Renovación automática de sesión — `frontend/src/lib/api.ts`

Un interceptor de Axios renueva el access token cuando recibe un 401 y reintenta la petición original. Con rotación de tokens, dos refrescos en paralelo cerrarían la sesión, así que todas las peticiones fallidas comparten una sola promesa de refresco.

```ts
let refreshPromise: Promise<string> | null = null;

api.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const original = error.config as RetriableConfig | undefined;
    const isAuthRoute = authRoutes.some((route) => original?.url?.includes(route));

    if (error.response?.status !== 401 || !original || original._retry || isAuthRoute) {
      return Promise.reject(error);
    }
    original._retry = true;

    try {
      // Un solo refresh a la vez, compartido por todas las peticiones en vuelo
      refreshPromise ??= refreshAccessToken().finally(() => {
        refreshPromise = null;
      });

      const newToken = await refreshPromise;
      original.headers.Authorization = `Bearer ${newToken}`;
      return api(original);
    } catch (refreshError) {
      forceLogout();
      return Promise.reject(refreshError);
    }
  },
);
```

### 8. Formulario de ítems dinámicos — `frontend/src/components/invoices/InvoiceForm.tsx`

Validación con Zod y `react-hook-form`; los ítems se agregan y quitan con `useFieldArray` y el total se recalcula en vivo mientras se escribe.

```tsx
const invoiceSchema = z.object({
  clientId: z.string().min(1, 'Selecciona un cliente'),
  dueDate: z.string().min(1, 'Requerido'),
  notes: z.string().optional(),
  items: z.array(invoiceItemSchema).min(1, 'Agrega al menos un ítem'),
});

const { fields, append, remove } = useFieldArray({ control, name: 'items' });

const items = watch('items');
const total = items.reduce(
  (sum, item) => sum + (Number(item.quantity) || 0) * (Number(item.unitPrice) || 0),
  0,
);
```

## Enlaces

- **Repositorio:** _pendiente_
- **Demo en vivo:** _próximamente_