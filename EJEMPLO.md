# 💻 Ejemplos — React 19 + Suspense

> Acompañan al `TEORIA.md`. Son **código real** que podés copiar, pegar y ejecutar.
> Cada bloque está pensado para mostrarse en vivo durante la clase.

> Stack asumido: Vite + React 19 + TypeScript. Si en alguno hace falta una librería extra, está marcado.

---

## 📖 Índice de ejemplos

1. [Suspense + lazy: rutas con code splitting](#ejemplo-1-suspense--lazy-rutas-con-code-splitting)
2. [ErrorBoundary + Suspense (combo obligatorio)](#ejemplo-2-errorboundary--suspense)
3. [`use()` leyendo una promesa](#ejemplo-3-use-leyendo-una-promesa)
4. [`use()` leyendo Context condicional](#ejemplo-4-use-leyendo-context-condicional)
5. [Form clásico (React 18) vs Form con Action (React 19)](#ejemplo-5-form-clásico-vs-form-con-action)
6. [`useActionState` completo con TS](#ejemplo-6-useactionstate-completo)
7. [`useFormStatus` en un design system](#ejemplo-7-useformstatus-en-un-design-system)
8. [`useOptimistic` para likes](#ejemplo-8-useoptimistic-para-likes)
9. [`useTransition` async para eliminar](#ejemplo-9-usetransition-async-para-eliminar)
10. [Ref como prop (sin forwardRef)](#ejemplo-10-ref-como-prop)
11. [Antes y después del React Compiler](#ejemplo-11-antes-y-después-del-react-compiler)
12. [`useEffectEvent` para chat](#ejemplo-12-useeffectevent-para-chat)

---

## Ejemplo 1: Suspense + lazy (rutas con code splitting)

```tsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";

const Catalogo = lazy(() => import("./pages/Catalogo"));
const Detalle = lazy(() => import("./pages/Detalle"));
const Carrito = lazy(() => import("./pages/Carrito"));

function Spinner() {
  return <div className="spinner">Cargando…</div>;
}

export function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/" element={<Catalogo />} />
        <Route path="/producto/:id" element={<Detalle />} />
        <Route path="/carrito" element={<Carrito />} />
      </Routes>
    </Suspense>
  );
}
```

**👀 Mostrar en vivo:** abrir DevTools → Network → Disable cache. Navegar entre rutas y ver cómo cada chunk se descarga aparte. Solo se baja el código de la página que se visita.

---

## Ejemplo 2: ErrorBoundary + Suspense

```tsx
// npm install react-error-boundary
import { ErrorBoundary } from "react-error-boundary";
import { Suspense } from "react";

function FallbackError({
  error,
  resetErrorBoundary,
}: {
  error: Error;
  resetErrorBoundary: () => void;
}) {
  return (
    <div role="alert">
      <p>Algo falló: {error.message}</p>
      <button onClick={resetErrorBoundary}>Reintentar</button>
    </div>
  );
}

export function PaginaProductos() {
  return (
    <ErrorBoundary FallbackComponent={FallbackError}>
      <Suspense fallback={<p>Cargando productos…</p>}>
        <ListaProductos />
      </Suspense>
    </ErrorBoundary>
  );
}
```

**Punto clave:** Suspense maneja "está cargando", ErrorBoundary maneja "falló". **No hay una sin la otra** en producción.

---

## Ejemplo 3: `use()` leyendo una promesa

```tsx
import { use, Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";

interface Producto {
  id: number;
  title: string;
  price: number;
}

// La promesa se crea AFUERA del componente (importante)
function fetchProducto(id: number): Promise<Producto> {
  return fetch(`https://dummyjson.com/products/${id}`).then((r) => r.json());
}

function DetalleProducto({ promesa }: { promesa: Promise<Producto> }) {
  const producto = use(promesa); // se suspende hasta que resuelva
  return (
    <article>
      <h1>{producto.title}</h1>
      <p>${producto.price}</p>
    </article>
  );
}

export function Pagina() {
  const promesa = fetchProducto(1); // ⚠️ ver advertencia abajo

  return (
    <ErrorBoundary fallback={<p>No se pudo cargar el producto</p>}>
      <Suspense fallback={<p>Cargando…</p>}>
        <DetalleProducto promesa={promesa} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

**⚠️ Advertencia honesta para los alumnos:** crear la promesa así, en el render del componente padre, **es solo para demos**. En producción la promesa debe venir cacheada (de un loader de framework, de TanStack Query, etc.), si no se re-fetcha en cada render del padre.

---

## Ejemplo 4: `use()` leyendo Context condicional

```tsx
import { createContext, use } from "react";

const AuthContext = createContext<{ user: { nombre: string } | null }>({
  user: null,
});

function Saludo({ mostrar }: { mostrar: boolean }) {
  if (!mostrar) return null;

  // ✅ use() puede ir DESPUÉS de un early return
  // useContext NO podría — debería ir siempre al principio
  const { user } = use(AuthContext);

  if (!user) return <p>Iniciá sesión</p>;
  return <p>Hola, {user.nombre}</p>;
}
```

**Punto clave:** `use()` rompe la regla de "los hooks van siempre al principio del componente". Eso lo hace especial.

---

## Ejemplo 5: Form clásico vs Form con Action

### ❌ Antes (React 18) — 3 useState, mucho boilerplate

```tsx
function FormLoginViejo() {
  const [email, setEmail] = useState("");
  const [pass, setPass] = useState("");
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setIsLoading(true);
    setError(null);
    try {
      await api.login(email, pass);
    } catch (err) {
      setError("Credenciales inválidas");
    } finally {
      setIsLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <input
        value={pass}
        onChange={(e) => setPass(e.target.value)}
        type="password"
      />
      <button disabled={isLoading}>{isLoading ? "..." : "Ingresar"}</button>
      {error && <p>{error}</p>}
    </form>
  );
}
```

### ✅ Ahora (React 19) — una línea

```tsx
async function loginAction(
  _prev: { error: string | null },
  formData: FormData,
) {
  const email = formData.get("email") as string;
  const pass = formData.get("pass") as string;
  try {
    await api.login(email, pass);
    return { error: null };
  } catch {
    return { error: "Credenciales inválidas" };
  }
}

function FormLoginNuevo() {
  const [state, action, isPending] = useActionState(loginAction, {
    error: null,
  });
  return (
    <form action={action}>
      <input name="email" />
      <input name="pass" type="password" />
      <button disabled={isPending}>{isPending ? "..." : "Ingresar"}</button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

**👀 Mostrar en vivo:** los dos archivos lado a lado. Contar líneas. La diferencia es brutal.

---

## Ejemplo 6: `useActionState` completo

```tsx
import { useActionState } from "react";

type Estado =
  | { status: "idle" }
  | { status: "ok"; mensaje: string }
  | { status: "error"; mensaje: string };

async function crearProductoAction(
  _prev: Estado,
  formData: FormData,
): Promise<Estado> {
  const nombre = formData.get("nombre") as string;
  const precio = Number(formData.get("precio"));

  if (!nombre || precio <= 0) {
    return { status: "error", mensaje: "Datos inválidos" };
  }

  try {
    await fetch("/api/productos", {
      method: "POST",
      body: JSON.stringify({ nombre, precio }),
    });
    return { status: "ok", mensaje: `Producto "${nombre}" creado` };
  } catch {
    return { status: "error", mensaje: "Falló el servidor" };
  }
}

export function FormProducto() {
  const [estado, action, isPending] = useActionState<Estado, FormData>(
    crearProductoAction,
    { status: "idle" },
  );

  return (
    <form action={action}>
      <input name="nombre" placeholder="Nombre" required />
      <input name="precio" type="number" placeholder="Precio" required />
      <button disabled={isPending}>
        {isPending ? "Creando…" : "Crear producto"}
      </button>

      {estado.status === "ok" && <p className="success">✅ {estado.mensaje}</p>}
      {estado.status === "error" && (
        <p className="error">❌ {estado.mensaje}</p>
      )}
    </form>
  );
}
```

**Punto clave para alumnos:** el estado es un **discriminated union** (lo vimos en clase de TS). React 19 + TS estricto = código que se cuenta solo.

---

## Ejemplo 7: `useFormStatus` en un design system

```tsx
import { useFormStatus } from "react-dom";

// 👇 Componente reutilizable de tu UI library
export function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Enviando…" : children}
    </button>
  );
}

// 👇 Uso: el botón "sabe solo" si está pendiente
function FormContacto() {
  return (
    <form action={enviarContacto}>
      <input name="email" />
      <textarea name="mensaje" />
      <SubmitButton>Enviar mensaje</SubmitButton>
    </form>
  );
}
```

**Punto clave:** `SubmitButton` no recibe ninguna prop sobre el estado del form. Lo lee del form padre **automáticamente**. Esto es lo que hace que se pueda usar en una librería de UI sin acoplar.

---

## Ejemplo 8: `useOptimistic` para likes

```tsx
import { useOptimistic, useState } from "react";

interface Post {
  id: number;
  texto: string;
  likes: number;
}

export function Publicacion({
  post,
  darLikeServidor,
}: {
  post: Post;
  darLikeServidor: (id: number) => Promise<void>;
}) {
  const [likesOptimistas, setLikesOptimistas] = useOptimistic(
    post.likes,
    (actual) => actual + 1,
  );

  async function handleLike() {
    setLikesOptimistas(post.likes); // dispara el optimistic
    await darLikeServidor(post.id); // viaje a la red
    // Si falla, React revierte solo
  }

  return (
    <div>
      <p>{post.texto}</p>
      <button onClick={handleLike}>❤️ {likesOptimistas}</button>
    </div>
  );
}
```

**👀 Mostrar en vivo:** abrir DevTools → Network → throttle a "Slow 3G". El like se ve **instantáneo**, aunque la red tarde segundos. Si simulás un fallo, vuelve solo al valor anterior.

---

## Ejemplo 9: `useTransition` async para eliminar

```tsx
import { useTransition, useState } from "react";

export function ListaProductos({
  productos: inicial,
}: {
  productos: Producto[];
}) {
  const [productos, setProductos] = useState(inicial);
  const [isPending, startTransition] = useTransition();

  function eliminar(id: number) {
    startTransition(async () => {
      await fetch(`/api/productos/${id}`, { method: "DELETE" });
      setProductos((prev) => prev.filter((p) => p.id !== id));
    });
  }

  return (
    <ul>
      {productos.map((p) => (
        <li key={p.id} style={{ opacity: isPending ? 0.5 : 1 }}>
          {p.title}
          <button onClick={() => eliminar(p.id)} disabled={isPending}>
            Eliminar
          </button>
        </li>
      ))}
    </ul>
  );
}
```

**Cuándo elegir esto vs `useActionState`:** si **no hay form**, este es tu hook. Action en botón suelto = `useTransition` async.

---

## Ejemplo 10: Ref como prop

### ❌ Antes (React 18 / 19 todavía soporta)

```tsx
import { forwardRef } from "react";

interface Props {
  placeholder: string;
}

export const Input = forwardRef<HTMLInputElement, Props>((props, ref) => (
  <input ref={ref} {...props} />
));
```

### ✅ Ahora (React 19)

```tsx
import { Ref } from "react";

interface Props {
  placeholder: string;
  ref?: Ref<HTMLInputElement>;
}

export function Input({ ref, ...props }: Props) {
  return <input ref={ref} {...props} />;
}
```

**Punto clave:** ya no hace falta envolver con `forwardRef`. `ref` es una prop común.

---

## Ejemplo 11: Antes y después del React Compiler

### ❌ Antes — memoización a mano

```tsx
function Catalogo({
  productos,
  filtro,
}: {
  productos: Producto[];
  filtro: string;
}) {
  const filtrados = useMemo(
    () => productos.filter((p) => p.title.includes(filtro)),
    [productos, filtro],
  );

  const onComprar = useCallback((id: number) => {
    console.log("comprar", id);
  }, []);

  return <Grid items={filtrados} onComprar={onComprar} />;
}

const Grid = memo(function Grid({ items, onComprar }) {
  return items.map((item) => (
    <Card key={item.id} producto={item} onComprar={onComprar} />
  ));
});
```

### ✅ Con React Compiler activado

```tsx
function Catalogo({
  productos,
  filtro,
}: {
  productos: Producto[];
  filtro: string;
}) {
  const filtrados = productos.filter((p) => p.title.includes(filtro));
  const onComprar = (id: number) => console.log("comprar", id);

  return <Grid items={filtrados} onComprar={onComprar} />;
}

function Grid({ items, onComprar }) {
  return items.map((item) => (
    <Card key={item.id} producto={item} onComprar={onComprar} />
  ));
}
```

**Mismo resultado, código más limpio.** El compiler agrega la memoización equivalente en build time.

**👀 Mostrar en vivo:** activar el plugin en Vite, abrir DevTools → Profiler, ver que **no hay más renders innecesarios** aunque no haya `useMemo`/`useCallback`.

---

## Ejemplo 12: `useEffectEvent` para chat (React 19.2)

```tsx
import { useEffect } from "react";
import { useEffectEvent } from "react"; // React 19.2+

interface Props {
  salaId: string;
  onMensaje: (m: string) => void;
}

export function Sala({ salaId, onMensaje }: Props) {
  // Esta función será siempre "fresca" pero estable como referencia
  const onMensajeFresco = useEffectEvent((m: string) => {
    onMensaje(m);
  });

  useEffect(() => {
    const conn = conectarSala(salaId);
    conn.on("mensaje", (m) => onMensajeFresco(m));
    return () => conn.desconectar();
    // ✅ onMensajeFresco NO va en las deps — es estable
    // Si lo pusiéramos en deps, ESLint nos pegaría;
    // useEffectEvent es la excepción legítima.
  }, [salaId]);

  return <div>Sala: {salaId}</div>;
}
```

**El problema que resuelve:** si `onMensaje` cambia entre renders (porque el padre lo recrea), el effect viejo se reconectaba a la sala cada vez. Con `useEffectEvent`, **el effect solo depende de `salaId`**, pero el callback siempre usa la versión más reciente.

---

## 🎬 Orden sugerido para mostrar en clase

1. **Suspense + lazy** (Ejemplos 1, 2) — base mental
2. **`use()`** (Ejemplos 3, 4) — el cambio conceptual
3. **Forms: antes vs ahora** (Ejemplo 5) — el "wow" de la clase
4. **`useActionState`** (Ejemplo 6) — el patrón completo
5. **`useFormStatus`** (Ejemplo 7) — design system
6. **`useOptimistic`** (Ejemplo 8) — UX percibida
7. **`useTransition` async** (Ejemplo 9) — el equivalente sin form
8. **Ref como prop, Context simplificado** (Ejemplo 10) — quality of life
9. **React Compiler** (Ejemplo 11) — el cierre conceptual
10. **`useEffectEvent`** (Ejemplo 12) — bonus si queda tiempo

➡️ Para llevarse a casa: **`TAREA.md`**.
