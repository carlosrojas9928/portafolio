# Blok.site

**Creador de landing pages por bloques, con editor visual y publicación por subdominio o dominio propio.**

![Estado](https://img.shields.io/badge/estado-terminado-166B48)
![Stack](https://img.shields.io/badge/stack-Next.js%20%C2%B7%20NestJS%20%C2%B7%20Prisma%20%C2%B7%20PostgreSQL-A020E0)

[← Volver al portafolio](../../README.md)

---

## Resumen

Blok.site permite armar una página de aterrizaje combinando bloques predefinidos (portada, sobre nosotros, servicios, testimonios, precios y contacto), personalizar el contenido y los estilos de cada bloque, y publicarla en un subdominio propio o en un dominio personalizado.

El reto técnico principal está en el **editor visual del frontend**: orden de bloques con arrastrar y soltar, edición en vivo con deshacer y rehacer, y una vista previa fiel a lo que se publica, porque el editor y la página pública usan el mismo renderizador.

## Estado

✅ **Terminado.** Editor completo, plantillas por rubro, publicación y bandeja de mensajes de contacto. Despliegue en dominio público pendiente.

## Funcionalidades

- Editor con tres zonas: barra lateral de bloques, canvas e inspector
- Seis tipos de bloque, cada uno con su formulario de contenido y su esquema de validación en el backend
- Reordenamiento con arrastrar y soltar, botones subir/bajar y navegación con teclado
- Deshacer y rehacer, con agrupación de cambios seguidos al escribir en un campo
- Panel de estilos por bloque y tema global de la página (colores, tipografía)
- Duplicar y eliminar bloques, con tope de 30 bloques por página
- Vista previa antes de publicar
- Plantillas por rubro para empezar
- Publicación por subdominio (`{slug}.dominio`) y por dominio personalizado (plan Pro)
- Formulario de contacto en la página publicada, con bandeja de mensajes (leído / sin leer) y aviso por correo al dueño
- Subida de imágenes
- Plan Gratis (hasta 3 páginas) y plan Pro, con panel de administración de usuarios

## Stack técnico

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js (App Router) · TypeScript · Tailwind CSS |
| Editor | Zustand + Immer (estado) · dnd-kit (arrastrar y soltar) |
| Backend | NestJS · Prisma ORM · Zod (validación por tipo de bloque) |
| Base de datos | PostgreSQL (contenido y estilos de cada bloque en columnas JSON) |
| Autenticación | JWT + Refresh Tokens |
| Enrutamiento | `proxy.ts` de Next.js: subdominios y dominios personalizados |
| Pagos | Manual (Nequi / transferencia directa) para el plan Pro |

## Modelo de datos

- **User** — dueño de las páginas, con rol (`USER` / `ADMIN`) y plan (`FREE` / `PRO`) con vencimiento
- **Page** — nombre, slug único, dominio personalizado opcional, publicada (sí/no), SEO, tema global (JSON) y correo de contacto
- **Block** — página, tipo (`HERO`, `ABOUT`, `SERVICES`, `TESTIMONIALS`, `CONTACT`, `PRICING`), orden, contenido (JSON) y estilos (JSON)
- **Template** — nombre, rubro, tema y estructura de bloques base (JSON)
- **ContactMessage** — página, remitente, mensaje y fecha de lectura

## Identidad visual

Misma base de estilo que KNORIX, con paleta creativa y vibrante.

| Uso | Color | Hex |
|-----|-------|-----|
| Fondo principal | Lavanda muy claro | `#FDF5FF` |
| Acento primario | Morado vibrante | `#A020E0` |
| Acento secundario | Rosa | `#D61F7A` |
| Acento terciario | Azul | `#1D6FD4` |

## Capturas

### Producto y plantillas

| Landing | Plantillas |
|:---:|:---:|
| ![Landing](screenshots/landing.png) | ![Plantillas](screenshots/plantillas.png) |
| Presentación con vitrina de plantillas | Selector por rubro |

### Editor

| Editor completo |
|:---:|
| ![Editor](screenshots/editor.png) |
| Barra lateral, canvas e inspector |

| Contenido del bloque | Estilos |
|:---:|:---:|
| ![Bloque](screenshots/editor-bloque.png) | ![Estilos](screenshots/editor-estilos.png) |
| Formulario del bloque seleccionado | Colores y tipografía |

### Publicación

| Vista previa | Publicar |
|:---:|:---:|
| ![Preview](screenshots/preview.png) | ![Publicar](screenshots/publicar.png) |
| Antes de publicar | Subdominio y dominio propio |

| Página publicada | En móvil |
|:---:|:---:|
| ![Publicada](screenshots/publicada.png) | ![Móvil](screenshots/publicada-movil.png) |
| Resultado visto desde afuera | Diseño adaptable |

| Mensajes de contacto |
|:---:|
| ![Mensajes](screenshots/mensajes.png) |
| Bandeja del formulario de la página publicada |

## Snippets

> Fragmentos del código real, recortados a lo esencial para mostrar las decisiones más importantes del proyecto.

### 1. Modelo de datos — `backend/prisma/schema.prisma`

El contenido y los estilos de cada bloque se guardan como JSON, y la forma de ese JSON la valida el backend según el tipo. Una plantilla es una lista de bloques base que se copia al crear la página.

```prisma
enum BlockType { HERO ABOUT SERVICES TESTIMONIALS CONTACT PRICING }

model Page {
  id           String    @id @default(uuid())
  slug         String    @unique // subdominio: {slug}.ROOT_DOMAIN
  customDomain String?   @unique // solo plan Pro
  published    Boolean   @default(false)
  contactEmail String?   // destino de las notificaciones del formulario
  theme        Json      @default("{}") // estilos globales
  blocks       Block[]
  messages     ContactMessage[]
  // ...
}

model Block {
  id      String    @id @default(uuid())
  type    BlockType
  order   Int
  content Json      @default("{}") // textos, imágenes, listas (validado por tipo en el backend)
  styles  Json      @default("{}") // colores, tipografía, espaciado de este bloque

  pageId String
  page   Page   @relation(fields: [pageId], references: [id], onDelete: Cascade)

  @@index([pageId, order])
}

model Template {
  id       String @id @default(uuid())
  industry String // rubro: restaurante, abogados, fotografía, etc.
  blocks   Json   @default("[]") // estructura base: [{ type, order, content, styles }]
  // ...
}
```

### 2. Esquema de un bloque — `backend/src/blocks/block-schemas/hero.schema.ts` y `index.ts`

Cada tipo de bloque tiene un esquema Zod que valida su contenido JSON. El mapa está tipado con `Record<BlockType, ...>`: si se agrega un tipo nuevo al enum, TypeScript obliga a registrar su esquema.

```ts
// hero.schema.ts
export const heroSchema = z.object({
  title: text(120),
  subtitle: text(300).optional(),
  ctaText: text(40).optional(),
  ctaHref: linkHref.optional(),
  imageUrl: imageUrl.optional(),
});

// index.ts
// Un schema por cada valor del enum BlockType de Prisma.
// Si agregas un tipo nuevo al enum, TypeScript te obliga a registrarlo aquí.
export const blockContentSchemas: Record<BlockType, z.ZodType> = {
  HERO: heroSchema,
  ABOUT: aboutSchema,
  SERVICES: servicesSchema,
  TESTIMONIALS: testimonialsSchema,
  CONTACT: contactSchema,
  PRICING: pricingSchema,
};
```

### 3. Guardado de bloques — `backend/src/blocks/blocks.service.ts`

El editor envía la página completa; el backend valida todos los bloques, reúne **todos** los errores (no solo el primero) y guarda el resultado ya parseado, de modo que lo desconocido se descarta. El reemplazo es atómico: si algo falla, la página queda como estaba.

```ts
async saveAll(userId: string, pageId: string, dto: SaveBlocksDto) {
  await this.pages.findOwned(userId, pageId);

  // 1. Validar todos los bloques y juntar los errores (no solo el primero)
  const issues: ValidationIssue[] = [];
  const rows = [];

  dto.blocks.forEach((block, index) => {
    const content = blockContentSchemas[block.type].safeParse(block.content);
    const styles = blockStylesSchema.safeParse(block.styles ?? {});

    if (!content.success) {
      content.error.issues.forEach((i) =>
        issues.push({ index, type: block.type, field: ['content', ...i.path].join('.'), message: i.message }),
      );
    }
    if (!styles.success) { /* igual para styles */ }

    if (content.success && styles.success) {
      // Se guarda el resultado parseado: lo desconocido queda descartado
      rows.push({ type: block.type, order: index, content: content.data, styles: styles.data });
    }
  });

  if (issues.length > 0) {
    throw new BadRequestException({ message: 'Hay bloques con datos inválidos', errors: issues });
  }

  // 2. Reemplazo atómico: si algo falla, la página queda como estaba
  return this.prisma.$transaction(async (tx) => {
    await tx.block.deleteMany({ where: { pageId } });
    await tx.block.createMany({ data: rows.map((r) => ({ ...r, pageId })) });
    await tx.page.update({ where: { id: pageId }, data: { updatedAt: new Date() } });
    return tx.block.findMany({ where: { pageId }, orderBy: { order: 'asc' } });
  });
}
```

### 4. Página pública y plan — `backend/src/public/public.service.ts` y `common/utils/plan.ts`

La API pública expone solo lo necesario para renderizar, sin `userId`, `contactEmail` ni datos del dueño. Un dominio personalizado solo resuelve si el dueño tiene plan Pro vigente; un Pro vencido cuenta como Gratis.

```ts
// Solo se expone lo necesario para renderizar: sin userId, contactEmail ni datos del dueño
const publicPageSelect = {
  name: true, slug: true, seoTitle: true, seoDescription: true, theme: true, publishedAt: true,
  blocks: {
    orderBy: { order: 'asc' as const },
    select: { id: true, type: true, order: true, content: true, styles: true },
  },
};

async findByDomain(domain: string) {
  const page = await this.prisma.page.findFirst({
    where: { customDomain: domain.toLowerCase(), published: true },
    select: { ...publicPageSelect, user: { select: { plan: true, planExpiresAt: true } } },
  });
  if (!page || effectivePlan(page.user) !== Plan.PRO) {
    throw new NotFoundException('Página no encontrada');
  }
  const { user, ...rest } = page;
  return rest;
}

// plan.ts: un PRO vencido cuenta como FREE. PRO sin fecha de vencimiento no vence.
export function effectivePlan(user: { plan: Plan; planExpiresAt: Date | null }): Plan {
  if (user.plan !== Plan.PRO) return Plan.FREE;
  if (user.planExpiresAt && user.planExpiresAt.getTime() <= Date.now()) return Plan.FREE;
  return Plan.PRO;
}
```

### 5. Enrutamiento por dominio — `frontend/src/proxy.ts`

Una sola aplicación atiende la plataforma, los subdominios de los usuarios y los dominios propios: según el host, reescribe la ruta a `/s/{slug}` o `/d/{dominio}`. Los hosts propios de la plataforma y los subdominios reservados (`app`, `api`…) pasan sin tocar.

```ts
export function proxy(request: NextRequest) {
  if (!ROOT_HOST) return NextResponse.next();

  const rawHost = request.headers.get("x-forwarded-host") ?? request.headers.get("host") ?? "";
  const host = rawHost.toLowerCase().split(":")[0];

  if (
    !host || host === ROOT_HOST || host === `www.${ROOT_HOST}` || host === "localhost" ||
    IPV4.test(host) || PLATFORM_SUFFIXES.some((suffix) => host.endsWith(suffix))
  ) {
    return NextResponse.next();
  }

  const url = request.nextUrl.clone();

  if (host.endsWith(`.${ROOT_HOST}`)) {
    const sub = host.slice(0, -(ROOT_HOST.length + 1));
    // Subdominios compuestos o reservados (app, api…) no son páginas de usuarios
    if (sub.includes(".") || RESERVED_SLUGS.has(sub)) return NextResponse.next();
    url.pathname = `/s/${sub}`;
  } else {
    // Cualquier otro host se trata como dominio personalizado
    url.pathname = `/d/${host}`;
  }

  return NextResponse.rewrite(url);
}
```

### 6. Estado del editor — `frontend/src/store/editor.store.ts`

Bloques, selección, historial y cambios sin guardar en un único store de Zustand, con Immer para que cada bloque sea inmutable. Cada cambio guarda un punto de deshacer, pero los cambios seguidos con la misma clave (escribir en un campo) se agrupan en un solo paso. Un contador de revisión permite saber si se editó mientras se guardaba.

```ts
const HISTORY_LIMIT = 100;
/** Cambios seguidos con la misma clave (escribir en un campo) se agrupan en un solo paso de deshacer. */
const COALESCE_MS = 1000;

/** Aplica un cambio y guarda el estado anterior en el historial. */
function commit(next: Partial<Snapshot>, coalesceKey?: string) {
  const state = get();
  const now = Date.now();

  const coalesce =
    !!coalesceKey && lastCoalesce?.key === coalesceKey && now - lastCoalesce.at < COALESCE_MS;
  lastCoalesce = coalesceKey ? { key: coalesceKey, at: now } : null;

  set({
    blocks: next.blocks ?? state.blocks,
    theme: next.theme ?? state.theme,
    past: coalesce
      ? state.past
      : [...state.past, { blocks: state.blocks, theme: state.theme }].slice(-HISTORY_LIMIT),
    future: [],
    dirty: true,
    revision: state.revision + 1,
  });
}

moveBlock(id, toIndex) {
  const { blocks } = get();
  const from = blocks.findIndex((b) => b.id === id);
  const to = Math.max(0, Math.min(blocks.length - 1, toIndex));
  if (from === -1 || from === to) return;

  const next = produce(arrayMove(blocks, from, to), (draft) => {
    draft.forEach((b, i) => { b.order = i; });
  });
  commit({ blocks: next });
},

markSaved(savedRevision) {
  // Si se editó durante el guardado, la página sigue "sin guardar"
  set((state) => ({
    dirty: state.revision === savedRevision ? false : state.dirty,
    savedAt: Date.now(),
  }));
},
```

### 7. Registro y renderizado de bloques — `frontend/src/lib/block-registry.ts` y `components/blocks/BlockRenderer.tsx`

El registro define, para cada tipo, su etiqueta, ícono y contenido por defecto. El renderizador es único: **lo usan el editor, la vista previa y la página pública**, y el `never` final hace que TypeScript marque error si se agrega un tipo y se olvida renderizarlo.

```tsx
// block-registry.ts
export const BLOCK_DEFINITIONS: { [K in BlockType]: BlockDefinition<K> } = {
  HERO: {
    type: "HERO",
    label: "Portada",
    description: "Título principal, subtítulo y botón de acción.",
    icon: Rocket,
    defaultContent: { title: "Tu título principal va aquí", ctaText: "Empieza ahora", ctaHref: "#contacto" },
    defaultStyles: { backgroundColor: "#A020E0", textColor: "#FFFFFF", align: "center", paddingY: "lg" },
  },
  // ... ABOUT, SERVICES, TESTIMONIALS, CONTACT, PRICING
};

/** Crea un bloque nuevo con su contenido por defecto (copia profunda, sin compartir referencias). */
export function createBlock<T extends BlockType>(type: T, order = 0): Block<T> {
  const def = BLOCK_DEFINITIONS[type] as unknown as BlockDefinition<T>;
  return { id: nanoid(), type, order, content: structuredClone(def.defaultContent), styles: { ...def.defaultStyles } };
}

// BlockRenderer.tsx
/** Un solo bloque. Lo usan el editor, la vista previa y la página pública. */
export function BlockRenderer({ block, theme, mode = "view", slug }: BlockRendererProps) {
  const resolved = resolveStyles(theme, block.styles);
  const common = { resolved, mode, slug };

  switch (block.type) {
    case "HERO":         return <HeroBlock content={block.content} {...common} />;
    case "ABOUT":        return <AboutBlock content={block.content} {...common} />;
    case "SERVICES":     return <ServicesBlock content={block.content} {...common} />;
    case "TESTIMONIALS": return <TestimonialsBlock content={block.content} {...common} />;
    case "CONTACT":      return <ContactBlock content={block.content} {...common} />;
    case "PRICING":      return <PricingBlock content={block.content} {...common} />;
    default: {
      // Si agregas un tipo nuevo y olvidas renderizarlo, TypeScript marca error aquí
      const _exhaustive: never = block;
      return _exhaustive;
    }
  }
}
```

### 8. Bloque arrastrable — `frontend/src/components/editor/SortableBlock.tsx`

Integra dnd-kit con el canvas: el asa de arrastre es un botón accesible, el bloque se puede reordenar también con botones y teclado, y renderiza el mismo `BlockRenderer` en modo `edit`. Va envuelto en `memo` porque los bloques son inmutables: solo se vuelve a renderizar el que cambió.

```tsx
function SortableBlockBase({ block, index, total, selected, theme, slug }: SortableBlockProps) {
  const select = useEditorStore((s) => s.select);
  const moveBlock = useEditorStore((s) => s.moveBlock);

  const { attributes, listeners, setNodeRef, setActivatorNodeRef, transform, transition, isDragging } =
    useSortable({ id: block.id });

  const label = BLOCK_DEFINITIONS[block.type].label;

  return (
    <div
      ref={setNodeRef}
      style={{ transform: CSS.Transform.toString(transform), transition }}
      role="group"
      aria-label={`${label}, bloque ${index + 1} de ${total}`}
      tabIndex={0}
      className={cn("block-item", isDragging && "block-dragging z-20", selected ? "block-selected" : "block-hover")}
      onClick={(event) => {
        event.stopPropagation(); // evita que el clic llegue al lienzo y deseleccione
        select(block.id);
      }}
    >
      <div className="block-toolbar" data-selected={selected}>
        <span className="block-tag">{label}</span>
        <button ref={setActivatorNodeRef} aria-label={`Arrastrar ${label}`} {...attributes} {...listeners}>
          <GripVertical className="h-4 w-4" aria-hidden="true" />
        </button>
        <button aria-label="Subir bloque" disabled={index === 0} onClick={() => moveBlock(block.id, index - 1)}>
          <ChevronUp className="h-4 w-4" aria-hidden="true" />
        </button>
        {/* bajar, duplicar y eliminar siguen el mismo patrón */}
      </div>

      <BlockRenderer block={block} theme={theme} mode="edit" slug={slug} />
    </div>
  );
}

// Los bloques son inmutables (immer): solo se vuelve a renderizar el que cambió
export const SortableBlock = memo(SortableBlockBase);
```

## Enlaces

- **Repositorio:** _pendiente_
- **Demo en vivo:** _próximamente_