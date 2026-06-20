# 🏠 Tarea para casa — React 19

> Después de la clase de teoría + ejemplos. Esto se entrega antes de la próxima.
> **Sigue la regla de oro del módulo:** podés usar IA, pero entregás solo lo que podés explicar.

---

## 🎯 Qué vas a aprender haciéndolo

- A diferenciar **cuándo usar cada hook nuevo** (no son intercambiables).
- A combinar **Suspense + ErrorBoundary + `use()` o data fetching async**.
- A sentir en el cuerpo la diferencia entre el patrón viejo y el nuevo.

---

## 🔧 Setup (5 minutos)

```bash
npm create vite@latest react19-practice -- --template react-ts
cd react19-practice
npm install
npm install react-error-boundary
```

Verificá que tu `package.json` tenga **React 19+** (`"react": "^19.0.0"` o superior).
Si tu Vite trae 18, actualizá:

```bash
npm install react@latest react-dom@latest
npm install -D @types/react@latest @types/react-dom@latest
```

> 💡 Si querés probar el **React Compiler** (opcional), ver "Reto opcional" al final.

---

## 📦 Ejercicios

Cada ejercicio tiene **criterios de aceptación**. Compilá con `npm run dev` y abrí la app para validar visualmente.

---

### Ejercicio 1 — `lazy` + `Suspense` + `ErrorBoundary` (calentamiento)

**Tiempo estimado:** 30 minutos.

Armá una mini-app con 3 páginas usando React Router:

- `Home` → bienvenida, no es lazy.
- `Productos` → lazy. Muestra una lista hardcodeada.
- `Acerca` → lazy. Texto simple.

**Requisitos:**

- [ ] Cada ruta lazy está envuelta en `<Suspense fallback={...}>`.
- [ ] Hay un `<ErrorBoundary>` global con un fallback amigable.
- [ ] **Verificá en Network**: al navegar a `/productos`, se baja un chunk separado.

**Reto extra:** simulá un error en `Acerca` (ej. `throw new Error("test")` en el render) y verificá que el ErrorBoundary lo captura.

---

### Ejercicio 2 — `use()` con una promesa cacheada

**Tiempo estimado:** 45 minutos.

Construí una página `DetalleProducto` que use `use()` para leer un producto de DummyJSON
(`https://dummyjson.com/products/:id`).

**Requisitos:**

- [ ] `interface Producto` tipada con los campos que necesitás (no todos).
- [ ] La promesa se crea **fuera del componente** que usa `use()` (puede ser en el componente padre, en un cache simple, o en un loader).
- [ ] `Suspense` muestra "Cargando…" mientras tanto.
- [ ] `ErrorBoundary` maneja el caso de error de red.
- [ ] Funciona con varios IDs (1, 2, 3) sin re-fetch infinito.

**Pista anti-trampa:** si tu componente re-fetcha en cada render, la promesa la estás creando adentro. Movela afuera o cachéala con un `Map<id, Promise>`.

**Defendé tu código:** ¿qué pasa si moviera la promesa dentro de `DetalleProducto`? ¿Por qué? Anotá la respuesta en un comentario en el archivo.

---

### Ejercicio 3 — Migración: form clásico → `useActionState`

**Tiempo estimado:** 45 minutos.

Te damos un componente **escrito como en React 18** y tu trabajo es **migrarlo** a React 19 con `useActionState`.

**Punto de partida (copialo a tu proyecto):**

```tsx
import { useState } from "react";

interface Tarea {
  id: number;
  texto: string;
}

const initial: Tarea[] = [{ id: 1, texto: "Aprender Suspense" }];

export function TareasViejo() {
  const [tareas, setTareas] = useState<Tarea[]>(initial);
  const [texto, setTexto] = useState("");
  const [isPending, setIsPending] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    if (!texto.trim()) {
      setError("El texto no puede estar vacío");
      return;
    }
    setIsPending(true);
    setError(null);
    try {
      await new Promise((r) => setTimeout(r, 800)); // simula red
      setTareas((prev) => [...prev, { id: Date.now(), texto }]);
      setTexto("");
    } catch {
      setError("Falló");
    } finally {
      setIsPending(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={texto} onChange={(e) => setTexto(e.target.value)} />
      <button disabled={isPending}>
        {isPending ? "Agregando…" : "Agregar"}
      </button>
      {error && <p className="error">{error}</p>}
      <ul>
        {tareas.map((t) => (
          <li key={t.id}>{t.texto}</li>
        ))}
      </ul>
    </form>
  );
}
```

**Tu tarea:** reescribilo como `TareasNuevo` usando `useActionState`.

**Requisitos:**

- [ ] Cero `useState` para `isPending` y `error` (vienen del action state).
- [ ] El input es uncontrolled (usá `name="..."` y leélo del `FormData`).
- [ ] La validación (texto no vacío) está dentro de la action.
- [ ] El estado del componente es un discriminated union tipado.
- [ ] Funciona igual que el original visualmente.

**Reflexión obligatoria (en el README):** ¿cuántas líneas tenía el original y cuántas tu versión? ¿Qué se ganó y qué se perdió?

---

### Ejercicio 4 — `useOptimistic` para "agregar al carrito"

**Tiempo estimado:** 45 minutos.

Tomá la lista de productos del Ejercicio 1 o 2 y agregale un botón **"Agregar al carrito"** que use `useOptimistic`.

**Requisitos:**

- [ ] Hay un estado `carrito: Producto[]` que muestra cantidad de items.
- [ ] Al clickear "Agregar", el contador del carrito sube **al instante**.
- [ ] La función `agregarAlServidor` simula una llamada (`await new Promise((r) => setTimeout(r, 1500))`).
- [ ] Si la simulación **falla** (random 20%), React debe revertir el optimistic.
- [ ] Mientras está pendiente, el item muestra una marca visual (opacity, "guardando…", etc.).

**Para probar el rollback:** dentro de `agregarAlServidor`, hacé `if (Math.random() < 0.2) throw new Error("falló")`.

**Defendé tu código:** ¿qué pasaría si en vez de `useOptimistic` usaras `useState` con `setCarrito` directo? Probalo (en una rama) con throttling Slow 3G y compará.

---

### Ejercicio 5 — `useFormStatus` en un `<SubmitButton>` reutilizable

**Tiempo estimado:** 20 minutos.

Creá un componente reutilizable:

```tsx
function SubmitButton({
  children,
  loadingText,
}: {
  children: React.ReactNode;
  loadingText?: string;
}) {
  // tu implementación con useFormStatus
}
```

Usalo en dos formularios distintos (el del Ejercicio 3 y otro nuevo de tu invención).

**Requisitos:**

- [ ] El componente NO recibe `isPending` como prop.
- [ ] Lee `pending` de `useFormStatus`.
- [ ] Funciona en cualquier `<form action={...}>`.

---

## 🏆 Reto opcional (no obligatorio, suma)

### A) Activar el React Compiler

```bash
npm install --save-dev babel-plugin-react-compiler
```

Configurá Vite con el plugin (ver `TEORIA.md` sección 12), remové **todos** los `useMemo` y `useCallback` de tus ejercicios, y verificá con React DevTools que no hay renders de más.

### B) `useEffectEvent` (React 19.2+)

Implementá un mini-chat falso (cada 2 segundos llega un mensaje random) donde:

- `salaId` es una prop que cambia.
- `onMensaje` también es una prop.
- El `useEffect` que "conecta a la sala" depende SOLO de `salaId`.
- `onMensaje` se accede vía `useEffectEvent` para que cambios en él no reconecten.

---

## 📤 Entrega

1. Repositorio en GitHub: `react19-practice-<tu-apellido>`.
2. Commits convencionales (`feat: ejercicio 1 — suspense + lazy`, etc.).
3. README del repo con:
   - Cómo correrlo (`npm install && npm run dev`).
   - **Sección `## Reflexión`**: respondé las 2 preguntas obligatorias (ejercicio 3 y 4).
   - **Sección `## Uso de IA`**: qué generaste con IA y qué corregiste.
4. Cero `any`. Cero warnings de consola.

---

## ✅ Checklist final antes de entregar

- [ ] Los 5 ejercicios compilan sin error y andan.
- [ ] Cada componente lazy tiene su Suspense + ErrorBoundary.
- [ ] `use()` no se rompe (no crea promesas dentro del render).
- [ ] El form migrado a `useActionState` no tiene `useState` para pending/error.
- [ ] El `useOptimistic` revierte cuando la action falla.
- [ ] El `SubmitButton` con `useFormStatus` no recibe props sobre el estado.
- [ ] README con reflexión y sección de uso de IA.
- [ ] Puedo abrir el repo y **defender cualquier archivo** sin notas.

---

## 🗣️ En la próxima clase

Al azar, vamos a abrir 2-3 repos y preguntar:

- _"¿Por qué la promesa de `use()` está fuera del componente?"_
- _"¿Qué pasa si `useOptimistic` falla?"_
- _"Diferencia entre `useActionState` y `useTransition` async, sin mirar."_

Esa es la vara: **no que funcione, que lo entiendas.**
