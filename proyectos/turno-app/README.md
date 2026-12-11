# Turno.app

**Motor de reservas genérico para canchas, salas, consultorios o cualquier recurso reservable, con buscador público, pagos con comprobante y planes de suscripción.**

![Estado](https://img.shields.io/badge/estado-terminado-166B48)
![Stack](https://img.shields.io/badge/stack-Next.js%20%C2%B7%20NestJS%20%C2%B7%20Prisma%20%C2%B7%20PostgreSQL%20%C2%B7%20S3-FF8E5F)

[← Volver al portafolio](../../README.md)

---

## Resumen

Un negocio define sus **recursos** reservables (una cancha, una sala, un consultorio), configura su horario semanal y publica una página propia. Los clientes encuentran el negocio en un **directorio público**, ven el calendario con los horarios libres, reservan y, si el recurso lo requiere, suben el comprobante de pago para que el administrador lo apruebe.

El modelo es genérico: el mismo motor sirve para distintos tipos de negocio, cada uno con su propia identidad.

## Estado

✅ **Terminado.** Incluye panel de administración, vista del cliente final, directorio público, SEO y almacenamiento de archivos. Despliegue en dominio público pendiente.

## Funcionalidades

**Para el negocio (administrador)**
- Recursos con duración de reserva, descanso entre reservas y horario semanal configurable (varias franjas por día)
- Bloqueo manual de horarios y cancelación de reservas
- Revisión de pagos: aprobar o rechazar comprobantes, con aviso por correo al cliente
- Perfil del negocio con logo, portada, testimonios y vista previa en vivo
- Dashboard con métricas y planes de suscripción con límite de recursos por plan

**Para el cliente final**
- Directorio público con buscador de negocios (`/explore`)
- Página pública del negocio y calendario de cada recurso
- Reserva con sesión o como invitado, con código de seguimiento
- Subida del comprobante de pago solo con el código de la reserva, sin login
- Consulta y cancelación por código, y panel "Mis reservas"

**Plataforma**
- Confirmación de reserva por correo y recordatorio automático antes de la cita
- SEO: `sitemap` y `robots` generados
- Almacenamiento intercambiable entre disco local y S3, con archivos privados para los comprobantes
- Roles: administrador de negocio, cliente final y administrador de plataforma

## Stack técnico

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js (App Router) · TypeScript · Tailwind CSS |
| Backend | NestJS · Prisma ORM · `@nestjs/schedule` · `date-fns-tz` |
| Base de datos | PostgreSQL |
| Autenticación | JWT + Refresh Tokens (cookie de refresco), guards por rol |
| Almacenamiento | Driver local o S3 (`@aws-sdk/client-s3`) |
| Pagos | Manual: instrucciones de pago + comprobante revisado por el administrador |
| Notificaciones | Email: confirmación, recordatorio y estado del pago |

## Modelo de datos

- **User** — administrador de negocio, cliente final o administrador de plataforma
- **Business** — perfil público, slug, logo, portada, plan y vencimiento
- **Testimonial** — testimonios visibles en la página del negocio
- **Resource** — nombre, tipo libre, duración, descanso, zona horaria, precio opcional
- **Availability** — regla semanal o bloqueo puntual por fecha
- **Booking** — recurso, cliente registrado o invitado, horario, estado y código público
- **Payment** — reserva, monto, comprobante y estado (`PENDING`, `PAID`, `REJECTED`)

## Identidad visual

Misma base de estilo que KNORIX, en modo oscuro morado.

| Uso | Color | Hex |
|-----|-------|-----|
| Fondo principal | Morado oscuro | `#1C1730` |
| Superficie de tarjetas | Morado medio | `#2A2345` |
| Acento primario | Naranja coral | `#FF8E5F` |
| Acento secundario | Verde menta | `#4FD1A0` |

## Capturas

### Experiencia del cliente

| Explorar | Página del negocio |
|:---:|:---:|
| ![Explorar](screenshots/explorar.png) | ![Negocio](screenshots/negocio-publico.png) |
| Buscador público de negocios | Perfil con testimonios |

| Calendario del recurso | Reserva confirmada |
|:---:|:---:|
| ![Calendario](screenshots/recurso-calendario.png) | ![Reserva](screenshots/reserva-codigo.png) |
| Horarios libres por día | Código de seguimiento y subida de comprobante |

| En móvil |
|:---:|
| ![Móvil](screenshots/movil.png) |
| Calendario público en ancho móvil |

### Panel de administración

| Dashboard | Horario del recurso |
|:---:|:---:|
| ![Dashboard](screenshots/dashboard.png) | ![Horario](screenshots/recurso-horario.png) |
| Métricas del negocio | Horario semanal y bloqueos manuales |

| Reservas | Revisión de pagos |
|:---:|:---:|
| ![Reservas](screenshots/reservas-admin.png) | ![Pagos](screenshots/pagos-revision.png) |
| Filtros y cancelación | Aprobar o rechazar comprobantes |

| Editor del negocio | Plan |
|:---:|:---:|
| ![Editor](screenshots/negocio-editor.png) | ![Plan](screenshots/plan.png) |
| Perfil con vista previa en vivo | Plan actual y uso de recursos |

## Snippets

> Fragmentos del código real, recortados a lo esencial para mostrar las decisiones más importantes del proyecto.

### 1. Modelo de datos — `backend/prisma/schema.prisma`

Un recurso es genérico (el tipo es texto libre) y `Availability` cumple dos funciones: reglas semanales y bloqueos puntuales por fecha. La reserva tiene un `publicCode` para consultarla o cancelarla sin iniciar sesión, y el pago es opcional según el recurso.

```prisma
model Resource {
  id              String   @id @default(uuid())
  slug            String   @unique // URL pública: /r/{slug}
  name            String
  type            String   // texto libre: "cancha", "consultorio", etc.
  durationMinutes Int      @default(60) // duración de cada reserva
  bufferMinutes   Int      @default(0)  // descanso entre reservas
  timezone        String   @default("America/Bogota")
  requiresPayment Boolean  @default(false)
  price           Decimal? @db.Decimal(12, 2)
  isActive        Boolean  @default(true)
  // ...
}

// 1) Regla semanal:  dayOfWeek = 0..6, date = null,  isBlocked = false
// 2) Bloqueo puntual: date = fecha,    dayOfWeek = null, isBlocked = true
model Availability {
  id        String    @id @default(uuid())
  dayOfWeek Int?
  date      DateTime? @db.Date
  startTime String    // "08:00"
  endTime   String    // "20:00"
  isBlocked Boolean   @default(false)
  // ...
}

model Booking {
  id             String        @id @default(uuid())
  publicCode     String        @unique @default(uuid()) // ver/cancelar sin login
  startsAt       DateTime
  endsAt         DateTime
  status         BookingStatus @default(CONFIRMED)
  reminderSentAt DateTime?
  customerId     String?       // usuario registrado, o invitado:
  guestName      String?
  guestEmail     String?
  payment        Payment?
  // ...
}
```

### 2. Cálculo de horarios libres — `backend/src/availability/slots.service.ts`

Función pura que parte cada franja semanal en turnos del tamaño del recurso y descarta los que chocan con bloqueos o reservas existentes (una reserva ocupa su duración más el descanso posterior) y las horas que ya pasaron. Trabaja en la zona horaria del recurso y devuelve cada slot en UTC.

```ts
private buildDaySlots(
  resource: Resource, date: string,
  rules: Availability[], blocks: Availability[], bookings: Booking[], now: Date,
): Slot[] {
  const tz = resource.timezone;
  const dur = resource.durationMinutes;
  const buffer = resource.bufferMinutes;

  const blocked = blocks.map((b) => ({ start: toMinutes(b.startTime), end: toMinutes(b.endTime) }));

  // Una reserva ocupa su duración + el descanso posterior
  const booked = bookings.map((b) => {
    const start = minutesOfDayInTz(b.startsAt, tz);
    let end = minutesOfDayInTz(b.endsAt, tz);
    if (end <= start) end = 1440; // termina a medianoche
    return { start, end: end + buffer };
  });

  const overlaps = (s: number, e: number, r: { start: number; end: number }) =>
    s < r.end && e > r.start;

  const slots: Slot[] = [];
  for (const rule of [...rules].sort((a, b) => a.startTime.localeCompare(b.startTime))) {
    const ruleEnd = toMinutes(rule.endTime);

    for (let s = toMinutes(rule.startTime); s + dur <= ruleEnd; s += dur + buffer) {
      const e = s + dur;
      if (blocked.some((r) => overlaps(s, e, r))) continue;
      if (booked.some((r) => overlaps(s, e, r))) continue;

      const startsAt = fromZonedTime(`${date}T${minutesToTime(s)}:00`, tz);
      if (startsAt <= now) continue; // no se reservan horas pasadas

      slots.push({
        startTime: minutesToTime(s),
        endTime: minutesToTime(e),
        startsAt: startsAt.toISOString(),
        endsAt: fromZonedTime(`${date}T${minutesToTime(e)}:00`, tz).toISOString(),
      });
    }
  }
  return slots;
}
```

### 3. Creación de reserva — `backend/src/bookings/bookings.service.ts`

Antes de crear, vuelve a verificar que ese horario exacto sigue libre. Permite reservar con sesión o como invitado, crea el pago pendiente si el recurso lo exige y envía el correo de confirmación sin bloquear la respuesta. Si dos personas reservan a la vez, la base rechaza la segunda y el conflicto se traduce en un error claro.

```ts
async create(slug: string, dto: CreateBookingDto, user: AuthUser | null) {
  const resource = await this.prisma.resource.findFirst({ where: { slug, isActive: true } });
  if (!resource) throw new NotFoundException('Recurso no encontrado');

  const slot = await this.slots.findSlot(slug, dto.startsAt);
  if (!slot) throw new ConflictException('Ese horario ya no está disponible');

  // ...identidad: usuario con sesión o invitado (nombre y correo obligatorios)

  try {
    const booking = await this.prisma.booking.create({
      data: {
        resourceId: resource.id,
        customerId, guestName, guestEmail: guestEmail?.toLowerCase(), guestPhone,
        startsAt: new Date(slot.startsAt),
        endsAt: new Date(slot.endsAt),
        status: 'CONFIRMED', // confirmación automática
        ...(resource.requiresPayment && resource.price
          ? { payment: { create: { amount: resource.price, status: 'PENDING' } } }
          : {}),
      },
      include: bookingInclude,
    });

    // Sin await: el correo no retrasa la respuesta (send() nunca lanza error)
    void this.mail.sendBookingConfirmation({ ...booking, paymentInstructions });
    return { ...booking, paymentInstructions };
  } catch (e) {
    // El índice único parcial rechazó una reserva simultánea
    if (e instanceof Prisma.PrismaClientKnownRequestError && e.code === 'P2002') {
      throw new ConflictException('Ese horario acaba de ser reservado por otra persona');
    }
    throw e;
  }
}
```

### 4. Comprobantes de pago — `backend/src/payments/payments.service.ts`

El cliente sube el comprobante solo con el código de su reserva, sin login. El tipo de archivo se detecta por su contenido (no por la extensión), se guarda como privado con un nombre aleatorio y, si la base de datos falla, se borra el archivo para no dejar huérfanos. El administrador solo puede ver y resolver pagos de sus propios recursos; al aprobar o rechazar, el cliente recibe un correo.

```ts
// ---------- Cliente: subir comprobante (sin login, con el código de reserva) ----------
async uploadReceipt(code: string, file?: Express.Multer.File) {
  if (!file) throw new BadRequestException('Adjunta el comprobante en el campo "file"');

  const type = detectFileType(file.buffer);
  if (!type) throw new BadRequestException('Formato no permitido. Usa JPG, PNG, WebP o PDF');

  const booking = await this.prisma.booking.findUnique({
    where: { publicCode: code },
    include: { payment: true },
  });
  if (!booking) throw new NotFoundException('Reserva no encontrada');
  if (!booking.payment) throw new BadRequestException('Esta reserva no requiere pago');
  if (booking.status === 'CANCELLED') throw new ConflictException('La reserva está cancelada');
  if (booking.payment.status === 'PAID') throw new ConflictException('El pago ya fue confirmado');

  const filename = `${randomUUID()}.${type.ext}`;
  await this.storage.put({
    key: receiptKey(filename),
    body: file.buffer,
    contentType: MIME_BY_EXT[type.ext] ?? 'application/octet-stream',
    visibility: 'private', // los comprobantes nunca son públicos
  });

  try {
    const updated = await this.prisma.payment.update({
      where: { id: booking.payment.id },
      data: { receiptUrl: filename, receiptUploadedAt: new Date(), status: 'PENDING', rejectionReason: null },
    });
    if (booking.payment.receiptUrl) await this.deleteFile(booking.payment.receiptUrl);
    return { id: updated.id, status: updated.status, receiptUploadedAt: updated.receiptUploadedAt };
  } catch (e) {
    await this.deleteFile(filename); // no dejar archivos huérfanos
    throw e;
  }
}

// ---------- Admin ----------
async approve(id: string, ownerId: string) {
  const payment = await this.findOwned(id, ownerId);
  if (payment.status === 'PAID') throw new ConflictException('El pago ya está confirmado');
  if (payment.booking.status === 'CANCELLED') {
    throw new ConflictException('La reserva está cancelada: no se puede confirmar el pago');
  }

  const updated = await this.prisma.payment.update({
    where: { id },
    data: { status: 'PAID', paidAt: new Date(), rejectionReason: null },
    include: paymentInclude,
  });

  void this.mail.sendPaymentApproved(updated.booking);
  return updated;
}

async reject(id: string, ownerId: string, reason?: string) {
  const payment = await this.findOwned(id, ownerId);
  if (payment.status === 'PAID') throw new ConflictException('Un pago confirmado no se puede rechazar');

  const updated = await this.prisma.payment.update({
    where: { id },
    data: { status: 'REJECTED', paidAt: null, rejectionReason: reason ?? null },
    include: paymentInclude,
  });

  void this.mail.sendPaymentRejected(updated.booking, reason);
  return updated;
}
```

### 5. Planes de suscripción — `backend/src/plans/plans.ts`

Los límites viven en un único lugar. Un plan vencido entra en un período de gracia de 5 días y después el negocio se comporta como Gratis, sin borrar nada.

```ts
export const PLANS: Record<PlanTier, PlanDefinition> = {
  FREE:  { label: 'Gratis', maxResources: 1,  priceCop: 0 },
  BASIC: { label: 'Básico', maxResources: 3,  priceCop: 29_000 },
  PRO:   { label: 'Pro',    maxResources: 10, priceCop: 59_000 },
};

export function resolvePlan(source: PlanSource | null | undefined, now: Date = new Date()) {
  const plan: PlanTier = source?.plan ?? 'FREE';
  const expiresAt = source?.planExpiresAt ?? null;

  let status: PlanStatus = 'free';
  let graceEndsAt: Date | null = null;

  if (plan !== 'FREE') {
    if (!expiresAt || expiresAt >= now) {
      status = 'active';
    } else {
      graceEndsAt = new Date(expiresAt.getTime() + PLAN_GRACE_DAYS * DAY_MS);
      status = graceEndsAt >= now ? 'grace' : 'expired';
    }
  }

  const effectivePlan: PlanTier = status === 'expired' ? 'FREE' : plan;

  // El límite a medida solo aplica a planes de pago vigentes
  const maxResources =
    effectivePlan === 'FREE'
      ? PLANS.FREE.maxResources
      : (source?.resourceLimitOverride ?? PLANS[effectivePlan].maxResources);

  return { plan, effectivePlan, status, expiresAt, graceEndsAt, maxResources };
}
```

### 6. Almacenamiento intercambiable — `backend/src/storage/storage.types.ts` y `s3.driver.ts`

Una interfaz común con dos implementaciones (disco local para desarrollo y S3 para producción), elegidas por configuración. En S3, lo público vive bajo `public/` y lo privado bajo `private/`, y la política del bucket solo abre `public/*`.

```ts
// storage.types.ts
export type Visibility = 'public' | 'private';

export interface StorageDriver {
  put(input: PutInput): Promise<void>;
  /** null si el archivo no existe */
  get(key: string, visibility: Visibility): Promise<{ body: Readable } | null>;
  remove(key: string, visibility: Visibility): Promise<void>;
  /** Solo para archivos públicos */
  publicUrl(key: string): string;
  /** Configuración activa, sin credenciales */
  describe(): StorageInfo;
}

// s3.driver.ts
export class S3Driver implements StorageDriver {
  // Lo público vive bajo "public/" y lo privado bajo "private/":
  // la política del bucket solo abre "public/*"
  private objectKey(key: string, visibility: Visibility) {
    return `${visibility}/${key}`;
  }

  async put({ key, body, contentType, visibility }: PutInput) {
    await this.client.send(
      new PutObjectCommand({
        Bucket: this.bucket,
        Key: this.objectKey(key, visibility),
        Body: body,
        ContentType: contentType,
        CacheControl: visibility === 'public' ? 'public, max-age=31536000, immutable' : 'private, no-store',
      }),
    );
  }

  publicUrl(key: string) {
    return `${this.publicBase.replace(/\/$/, '')}/public/${key}`;
  }
}
```

### 7. Recordatorios programados — `backend/src/reminders/reminders.service.ts`

Un cron cada 10 minutos busca las reservas confirmadas que empiezan dentro de la ventana configurada. Cada reserva se "reclama" con una actualización condicional, de modo que dos ejecuciones nunca envían el mismo aviso; si el correo falla, se libera para reintentar.

```ts
@Cron(CronExpression.EVERY_10_MINUTES)
async sendDueReminders() {
  if (this.running) return; // evita que dos ejecuciones se pisen
  this.running = true;

  try {
    const hours = Number(this.config.get('REMINDER_HOURS_BEFORE') ?? 24);
    const windowMs = hours * 3_600_000;
    const now = new Date();

    const due = await this.prisma.booking.findMany({
      where: {
        status: 'CONFIRMED',
        reminderSentAt: null,
        guestEmail: { not: null },
        startsAt: { gt: now, lte: new Date(now.getTime() + windowMs) },
      },
      include: { resource: { select: { name: true, timezone: true, requiresPayment: true } } },
      orderBy: { startsAt: 'asc' },
      take: 100,
    });

    for (const booking of due) {
      // Reclamar la reserva: solo una ejecución puede ganarla
      const claim = await this.prisma.booking.updateMany({
        where: { id: booking.id, reminderSentAt: null, status: 'CONFIRMED' },
        data: { reminderSentAt: now },
      });
      if (claim.count === 0) continue;

      // Reservó dentro de la ventana: ya recibió la confirmación
      if (booking.createdAt.getTime() >= booking.startsAt.getTime() - windowMs) continue;

      const ok = await this.mail.sendBookingReminder(booking);
      if (!ok) {
        // Liberar para reintentar en la próxima ejecución
        await this.prisma.booking.update({
          where: { id: booking.id },
          data: { reminderSentAt: null },
        });
      }
    }
  } finally {
    this.running = false;
  }
}
```

### 8. Selector de horarios — `frontend/src/components/calendar/SlotPicker.tsx`

Componente que muestra los slots libres del día elegido, con estados de carga, error y día sin horarios, y gestiona la selección de forma accesible (`aria-pressed`).

```tsx
export function SlotPicker({ date, day, loading, error, selected, onSelect }: Props) {
  if (!date) {
    return <p className="text-sm text-muted">Elige un día en el calendario para ver los horarios libres.</p>;
  }

  return (
    <div className="space-y-3">
      <h2 className="font-semibold capitalize">{formatDateOnly(date, "EEEE d 'de' MMMM")}</h2>

      {loading && (/* esqueletos de carga */ null)}
      {!loading && error && <Alert>{error}</Alert>}
      {!loading && !error && day?.slots.length === 0 && (
        <p className="text-sm text-muted">No quedan horarios libres este día. Prueba con otro.</p>
      )}

      {!loading && !error && day && day.slots.length > 0 && (
        <div className="grid grid-cols-2 gap-2 sm:grid-cols-3">
          {day.slots.map((s) => {
            const active = selected?.startsAt === s.startsAt;
            return (
              <button
                key={s.startsAt}
                type="button"
                onClick={() => onSelect(s)}
                aria-pressed={active}
                className={cn(
                  'rounded-control border px-3 py-2.5 text-center transition-colors',
                  active ? 'on-p' : 'border-border bg-bg hover:border-accent hover:bg-accent/10',
                )}
              >
                <span className="block font-semibold">{s.startTime}</span>
                <span className="block text-xs">hasta {s.endTime}</span>
              </button>
            );
          })}
        </div>
      )}
    </div>
  );
}
```

## Enlaces

- **Repositorio:** _pendiente_
- **Demo en vivo:** _próximamente_