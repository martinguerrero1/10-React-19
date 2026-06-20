# 📘 React 19 + Suspense — Teoría Completa

> **Módulo 2 · Full Stack Developer** — Clase avanzada de React
> Documento de **referencia teórica**. Los ejemplos prácticos van en `EJEMPLOS.md`. La tarea para casa, en `TAREA.md`.

> 🕒 Estado al momento de esta clase: **React 19 es la versión estable** (lanzada en diciembre 2024), **React 19.2** trajo features adicionales (Activity, `useEffectEvent`, Performance Tracks), y el **React Compiler 1.0 es estable desde octubre 2025**.

---

## 📚 Índice

1. [Por qué React 19 importa](#1-por-qué-react-19-importa)
2. [Suspense: el modelo mental](#2-suspense-el-modelo-mental)
3. [`lazy` y code splitting](#3-lazy-y-code-splitting)
4. [`use`: el hook que rompe las reglas](#4-use-el-hook-que-rompe-las-reglas)
5. [Actions: el nuevo modelo de async](#5-actions-el-nuevo-modelo-de-async)
6. [`useActionState`](#6-useactionstate)
7. [`useFormStatus`](#7-useformstatus)
8. [`useOptimistic`](#8-useoptimistic)
9. [`useTransition` con funciones async](#9-usetransition-con-funciones-async)
10. [Refs como props y el nuevo `ref`](#10-refs-como-props-y-el-nuevo-ref)
11. [Context simplificado](#11-context-simplificado)
12. [React Compiler: el fin de `useMemo`/`useCallback` manuales](#12-react-compiler)
13. [`useEffectEvent` (React 19.2)](#13-useeffectevent)
14. [Tabla de cuándo usar cada cosa](#14-tabla-resumen)

---

## 1. Por qué React 19 importa

React 19 no es "más hooks". Es un **cambio de modelo mental** sobre cómo manejamos asincronía, formularios y rendimiento.

**Antes (React 18):** para una mutación simple (mandar un formulario), escribías esto:

```tsx
function Formulario() {
  const [isPending, setIsPending] = useState(false);
  const [error, setError] = useState(null);
  const [data, setData] = useState(null);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsPending(true);
    setError(null);
    try {
      const res = await crearUsuario(formData);
      setData(res);
    } catch (err) {
      setError(err);
    } finally {
      setIsPending(false);
    }
  };
  // ...
}
```

**Tres `useState` para una sola acción.** Y peor: lo escribías así en cada formulario.

**Con React 19:**

```tsx
function Formulario() {
  const [state, action, isPending] = useActionState(crearUsuario, null);
  return <form action={action}>...</form>;
}
```

Una línea. El framework maneja pending, error y data. Esto es lo que cambia.

**Los 4 conceptos centrales de la release:**

1. **Actions** → manejo automático de pending, error y reset en async.
2. **`use()`** → leer promesas y context directamente en render (rompe la regla de "hooks solo arriba").
3. **Suspense + lazy + `use`** → patrón unificado para data fetching declarativo.
4. **React Compiler** → memoización automática, `useMemo`/`useCallback` casi obsoletos.

---

## 2. Suspense: el modelo mental

Suspense **no es nuevo de React 19**, pero hasta ahora estaba subutilizado. Con `use()` y los frameworks modernos, finalmente cobra sentido.

### Qué hace Suspense

Permite que un componente diga _"todavía no tengo lo que necesito para renderizar"_ y React muestra un **fallback** mientras tanto. Cuando los datos llegan, renderiza el contenido real.

```tsx
<Suspense fallback={<Spinner />}>
  <PerfilUsuario />
</Suspense>
```

Mientras `PerfilUsuario` esté "suspendido" (cargando datos o código), se ve `<Spinner />`. Cuando termina, se ve el perfil.

### Modelo mental: "el componente está esperando algo"

```
Componente normal      → renderiza inmediatamente
Componente suspendido  → "esperá, todavía no puedo"
                          ↓
                       Suspense más cercano muestra fallback
```

Suspense puede **anidarse** para crear cascadas de carga (loading granular):

```tsx
<Suspense fallback={<SkeletonPagina />}>
  <Header />
  <Suspense fallback={<SkeletonLista />}>
    <ListaProductos />
  </Suspense>
</Suspense>
```

El `Header` aparece apenas está listo; la lista aparece cuando termina su carga. Ya no es "todo blanco hasta que termina todo".

### Qué hace que un componente se "suspenda"

Tres cosas pueden suspender un componente:

1. Un import con `lazy()` (el código aún no llegó).
2. Una llamada a `use(promesa)` (los datos aún no llegaron).
3. Una librería que sabe integrarse con Suspense (TanStack Query, Relay).

### ErrorBoundary: el complemento obligatorio

Suspense maneja "está cargando". **`ErrorBoundary` maneja "falló"**. Van juntos siempre:

```tsx
<ErrorBoundary fallback={<MensajeError />}>
  <Suspense fallback={<Spinner />}>
    <DatosDelServidor />
  </Suspense>
</ErrorBoundary>
```

> ⚠️ React no trae `ErrorBoundary` con hooks. Es un componente de clase. Se suele usar la librería `react-error-boundary` que da una API moderna.

> ⚠️ **Importante:** un `ErrorBoundary` **no captura errores asíncronos** que ocurran fuera del render (ej. dentro de un `onClick` con un `await`). Esos hay que manejarlos con try/catch.

---

## 3. `lazy` y code splitting

`React.lazy` divide tu bundle en partes que se cargan **cuando se necesitan**, no todas al inicio.

```tsx
import { lazy, Suspense } from "react";

const PaginaPesada = lazy(() => import("./PaginaPesada"));

function App() {
  return (
    <Suspense fallback={<div>Cargando página…</div>}>
      <PaginaPesada />
    </Suspense>
  );
}
```

### Qué pasa por debajo

1. Webpack/Vite ve el `import()` dinámico y separa `PaginaPesada` en un chunk aparte.
2. Cuando React renderiza `<PaginaPesada />`, dispara la carga del chunk.
3. Mientras el chunk viaja, el componente está "suspendido".
4. El `<Suspense>` más cercano muestra el fallback.
5. Chunk llega → componente renderiza.

### Patrón típico: lazy por ruta

Es el caso más común: cada página de tu app es un chunk distinto. El usuario solo descarga el código de la página que visita.

```tsx
const Catalogo = lazy(() => import("./pages/Catalogo"));
const Detalle = lazy(() => import("./pages/Detalle"));
const Carrito = lazy(() => import("./pages/Carrito"));

<Routes>
  <Route
    path="/"
    element={
      <Suspense fallback={<Spinner />}>
        <Catalogo />
      </Suspense>
    }
  />
  <Route
    path="/producto/:id"
    element={
      <Suspense fallback={<Spinner />}>
        <Detalle />
      </Suspense>
    }
  />
  <Route
    path="/carrito"
    element={
      <Suspense fallback={<Spinner />}>
        <Carrito />
      </Suspense>
    }
  />
</Routes>;
```

### Cuándo NO usar `lazy`

- Componentes que **siempre** se ven al inicio (header, layout).
- Componentes muy chicos: el overhead de un chunk extra puede ser peor que incluirlo en el bundle principal.

> 💡 **Regla práctica:** lazy por **ruta** casi siempre paga. Lazy por **componente** solo si es muy pesado (gráficos, editores, librerías grandes).

---

## 4. `use`: el hook que rompe las reglas

`use()` es **el cambio más conceptualmente grande** de React 19. Permite **leer una Promesa o un Context dentro del render**, y se integra con Suspense automáticamente.

### Antes (React 18)

```tsx
function Perfil() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchUsuario()
      .then(setUser)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <Spinner />;
  if (error) return <Error />;
  return <div>{user.nombre}</div>;
}
```

### Con `use` (React 19)

```tsx
function Perfil({ promesaUsuario }) {
  const user = use(promesaUsuario); // se suspende hasta que resuelva
  return <div>{user.nombre}</div>;
}

// Wrapper con Suspense + ErrorBoundary
<ErrorBoundary fallback={<Error />}>
  <Suspense fallback={<Spinner />}>
    <Perfil promesaUsuario={fetchUsuario()} />
  </Suspense>
</ErrorBoundary>;
```

El componente **lee la promesa como si fuera sincrónico**. React se encarga del loading (Suspense) y del error (ErrorBoundary).

### Por qué rompe las reglas

`use()` puede llamarse **dentro de `if`, loops, o después de early returns**. Los hooks normales no pueden:

```tsx
function Componente({ mostrarDetalle, promesaDetalle }) {
  if (mostrarDetalle) {
    const detalle = use(promesaDetalle); // ✅ permitido con use()
    return <Detalle data={detalle} />;
  }
  return <Resumen />;
}
```

### Leer Context con `use`

`use()` también reemplaza a `useContext` y se puede usar **condicionalmente**:

```tsx
function Saludo({ esUsuarioLogueado }) {
  if (!esUsuarioLogueado) return <p>Iniciá sesión</p>;
  const { nombre } = use(AuthContext); // ✅ después de early return
  return <p>Hola {nombre}</p>;
}
```

Antes esto no se podía: `useContext` tenía que ir siempre arriba.

### ⚠️ La trampa de `use` con promesas

**No crees promesas dentro del render** del componente:

```tsx
// ❌ MAL: cada render crea una promesa nueva → loop infinito
function Perfil() {
  const user = use(fetchUsuario()); // ⛔
  return <div>{user.nombre}</div>;
}
```

La promesa debe venir **de afuera** (de un padre, de un loader de framework, de un context, de una librería como TanStack Query que cachea). El día a día, las llamadas a `use` con fetch las vas a hacer **vía un framework (Next.js) o una librería (TanStack Query)**, no a mano.

---

## 5. Actions: el nuevo modelo de async

Una **Action** en React 19 es una **función async** que pasás a `action={...}` de un `<form>`, o que envolvés con `useActionState`/`useTransition`.

React maneja automáticamente:

- **Estado pending** (loading).
- **Reset del formulario** en éxito.
- **Errores** propagados a ErrorBoundary.
- Integración con **optimistic updates**.

```tsx
async function crearProducto(formData: FormData) {
  const nombre = formData.get("nombre") as string;
  await api.crearProducto({ nombre });
  // No hace falta resetear el form; React lo hace solo si es uncontrolled.
}

function FormProducto() {
  return (
    <form action={crearProducto}>
      <input name="nombre" />
      <button type="submit">Crear</button>
    </form>
  );
}
```

> 📌 La prop `action` del `<form>` ahora acepta una función. React la convierte en una Action.

---

## 6. `useActionState`

Centraliza el estado de una Action: **resultado, función envuelta y `isPending`** en una sola línea.

```tsx
const [state, action, isPending] = useActionState(actionFn, estadoInicial);
```

### Ejemplo completo

```tsx
async function login(
  _estadoPrevio: { error: string | null },
  formData: FormData,
) {
  const email = formData.get("email") as string;
  const pass = formData.get("pass") as string;
  try {
    await api.login(email, pass);
    return { error: null };
  } catch (e) {
    return { error: "Credenciales inválidas" };
  }
}

function LoginForm() {
  const [state, action, isPending] = useActionState(login, { error: null });
  return (
    <form action={action}>
      <input name="email" type="email" />
      <input name="pass" type="password" />
      <button disabled={isPending}>
        {isPending ? "Ingresando…" : "Ingresar"}
      </button>
      {state.error && <p className="error">{state.error}</p>}
    </form>
  );
}
```

**Lo que cambió:** ya no hay `useState` para el loading, ni `useState` para el error, ni `onSubmit` con try/catch. Una sola línea.

### Firma de la action function

```ts
type ActionFn<S> = (estadoPrevio: S, formData: FormData) => Promise<S>;
```

- Recibe el **estado previo** + el `FormData`.
- Devuelve el **nuevo estado**.
- React reemplaza el estado con lo que devuelvas.

---

## 7. `useFormStatus`

Este hook permite que un componente hijo de un `<form>` **lea el estado de submit del form padre sin prop drilling**.

```tsx
import { useFormStatus } from "react-dom"; // ojo: viene de react-dom

function BotonSubmit() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Enviando…" : "Enviar"}</button>;
}

function Form() {
  return (
    <form action={miAction}>
      <input name="email" />
      <BotonSubmit /> {/* lee el pending del form de arriba */}
    </form>
  );
}
```

### Cuándo usarlo

- **Design systems**: tu `<SubmitButton>` reutilizable necesita saber si el form está enviándose, sin que cada uso le pase la prop.
- Mostrar indicadores de carga en cualquier hijo del form.

> 📌 `useFormStatus` se importa de `"react-dom"`, no de `"react"`.

---

## 8. `useOptimistic`

UI optimista = mostrar el cambio **antes** de que el servidor responda. Si falla, React revierte solo.

```tsx
const [estadoOptimista, agregarOptimista] = useOptimistic(
  estadoReal,
  (estadoActual, valorNuevo) => /* nuevo estado optimista */
);
```

### Ejemplo: agregar mensaje a una lista

```tsx
function Chat({ mensajes, enviarMensaje }) {
  const [mensajesOptimistas, agregarOptimista] = useOptimistic(
    mensajes,
    (actuales, nuevoTexto: string) => [
      ...actuales,
      { id: "temp", texto: nuevoTexto, enviando: true },
    ],
  );

  async function action(formData: FormData) {
    const texto = formData.get("texto") as string;
    agregarOptimista(texto); // se ve YA en pantalla
    await enviarMensaje(texto); // viaje a la red
    // cuando termina, React reconcilia con `mensajes` real
  }

  return (
    <>
      {mensajesOptimistas.map((m) => (
        <p key={m.id} style={{ opacity: m.enviando ? 0.5 : 1 }}>
          {m.texto}
        </p>
      ))}
      <form action={action}>
        <input name="texto" />
        <button>Enviar</button>
      </form>
    </>
  );
}
```

### Lo importante

- El usuario ve el cambio **inmediato**, percibe la app como rápida.
- Si la action falla, React **revierte automáticamente** al estado original.
- Es para **mejorar UX percibida**, no para reemplazar el estado real.

---

## 9. `useTransition` con funciones async

`useTransition` existía en React 18, pero **ahora acepta funciones async**. Esto lo convierte en el equivalente de `useActionState` cuando **no hay un `<form>`**.

```tsx
const [isPending, startTransition] = useTransition();

function eliminarProducto(id: number) {
  startTransition(async () => {
    await api.eliminar(id);
    // setState aquí queda dentro de la transición
  });
}

<button onClick={() => eliminarProducto(1)} disabled={isPending}>
  {isPending ? "Eliminando…" : "Eliminar"}
</button>;
```

> 📌 Usá `useActionState` con formularios; `useTransition` con acciones de botón sueltas.

---

## 10. Refs como props y el nuevo `ref`

### Antes: `forwardRef`

```tsx
const Input = forwardRef<HTMLInputElement, Props>((props, ref) => (
  <input ref={ref} {...props} />
));
```

### Ahora: `ref` es una prop normal

```tsx
function Input({ ref, ...props }: Props & { ref?: Ref<HTMLInputElement> }) {
  return <input ref={ref} {...props} />;
}
```

`forwardRef` queda **obsoleto** para componentes funcionales nuevos. Sigue funcionando, pero ya no es necesario.

### `useRef` ahora pide initial value

Cambio menor pero rompe código viejo: `useRef()` sin argumentos ya no compila en TS. Hay que pasar `null`:

```ts
const ref = useRef<HTMLDivElement>(null); // ✅
```

### Cleanup function en refs como callback

Un ref-callback ahora puede devolver una función de cleanup, igual que `useEffect`:

```tsx
<div
  ref={(node) => {
    if (!node) return;
    const observer = new ResizeObserver(/* ... */);
    observer.observe(node);
    return () => observer.disconnect(); // cleanup automático
  }}
/>
```

---

## 11. Context simplificado

Antes:

```tsx
<MyContext.Provider value={algo}>{children}</MyContext.Provider>
```

Ahora podés usar el Context directamente como provider:

```tsx
<MyContext value={algo}>{children}</MyContext>
```

`.Provider` queda obsoleto pero sigue funcionando. Lo nuevo es más limpio.

---

## 12. React Compiler

> Estado: **estable (1.0, octubre 2025)**. Producción-ready, usado en Meta. Vite, Next.js, Expo, etc. ya lo soportan.

### Qué hace

Memoización **automática** en tiempo de build. Analiza tu código y agrega memoizaciones equivalentes a `useMemo`, `useCallback` y `React.memo` **donde realmente importan**, sin que vos las escribas.

### Antes

```tsx
function Lista({ items, filtro }) {
  const filtrados = useMemo(
    () => items.filter((i) => i.nombre.includes(filtro)),
    [items, filtro],
  );

  const handleClick = useCallback((id: number) => console.log(id), []);

  return <ListaItems items={filtrados} onClick={handleClick} />;
}
```

### Con React Compiler

```tsx
function Lista({ items, filtro }) {
  const filtrados = items.filter((i) => i.nombre.includes(filtro));
  const handleClick = (id: number) => console.log(id);
  return <ListaItems items={filtrados} onClick={handleClick} />;
}
```

El compilador agrega la memoización donde corresponde. **Tu código queda más limpio y a veces es más rápido**, porque el compiler memoiza con más precisión que un humano.

### Qué hace el compiler y qué NO

| Cubre                      | No cubre                                                                |
| -------------------------- | ----------------------------------------------------------------------- |
| Memoización de valores     | Side effects (sigue haciendo falta `useEffect`)                         |
| Memoización de funciones   | Lógica de tu app                                                        |
| Memoización de componentes | Reglas mal escritas (el compiler asume que respetás las Rules of React) |

### Qué significa en la práctica

- En proyectos **nuevos con el compiler activado**: rara vez vas a escribir `useMemo` o `useCallback` a mano.
- En proyectos **viejos** sin compiler: seguís escribiéndolos.
- `useMemo` y `useCallback` **no desaparecen**: quedan como "escape hatches" para casos especiales.

> 💡 **Regla práctica 2026:** si ves un `useMemo` o `useCallback` en código nuevo, preguntate si el compiler no lo haría por vos. Suele ser que sí.

### Cómo activarlo (Vite)

```bash
npm install --save-dev babel-plugin-react-compiler
```

```ts
// vite.config.ts
import react from "@vitejs/plugin-react";

export default {
  plugins: [
    react({
      babel: {
        plugins: [["babel-plugin-react-compiler", { target: "19" }]],
      },
    }),
  ],
};
```

---

## 13. `useEffectEvent`

> Disponible desde **React 19.2** (lanzado en octubre 2025).

Resuelve un dolor histórico: tener un valor "siempre fresco" dentro de un `useEffect` **sin que ese valor dispare el effect**.

### El problema

```tsx
function Sala({ salaId, onMensaje }) {
  useEffect(() => {
    const conn = conectar(salaId);
    conn.on("mensaje", (m) => onMensaje(m));
    return () => conn.desconectar();
  }, [salaId, onMensaje]); // 😞 si onMensaje cambia, reconecta
}
```

Si `onMensaje` cambia entre renders, el effect se vuelve a correr (reconecta la sala). Pero si lo sacás de las deps, ESLint protesta.

### La solución

```tsx
function Sala({ salaId, onMensaje }) {
  const onMensajeEvent = useEffectEvent(onMensaje);

  useEffect(() => {
    const conn = conectar(salaId);
    conn.on("mensaje", (m) => onMensajeEvent(m));
    return () => conn.desconectar();
  }, [salaId]); // ✅ onMensajeEvent es estable, no va en deps
}
```

`useEffectEvent` crea una función **estable** que siempre usa la versión **más reciente** del callback. Resuelve el "stale closure" sin sobre-reactivar el effect.

### Cuándo usarlo

- Tracking / analytics que necesitan el valor más fresco pero no deben re-correr.
- Conexiones (WebSocket, EventSource) donde el effect debe ser estable pero el handler debe ver el último estado.

---

## 14. Tabla resumen

### ¿Cuándo uso cada cosa?

| Necesito…                                      | Uso                                               |
| ---------------------------------------------- | ------------------------------------------------- |
| Cargar código de una ruta on demand            | `lazy` + `Suspense`                               |
| Mostrar fallback mientras cargo                | `Suspense`                                        |
| Manejar error de carga                         | `ErrorBoundary` (librería)                        |
| Leer una promesa en render                     | `use()`                                           |
| Leer context (incluso condicional)             | `use(MiContext)`                                  |
| Manejar un form async (pending + error + data) | `useActionState`                                  |
| Botón submit en design system                  | `useFormStatus`                                   |
| UX optimista en mutaciones                     | `useOptimistic`                                   |
| Acción async sin form                          | `useTransition` async                             |
| Pasar ref a un componente custom               | Prop `ref` (sin `forwardRef`)                     |
| Valor fresco en useEffect sin reactivarlo      | `useEffectEvent` (19.2)                           |
| Optimizar renders                              | Probablemente **nada**: el React Compiler lo hace |

### ¿Qué quedó obsoleto u opcional?

| Antes                                  | Ahora                                 |
| -------------------------------------- | ------------------------------------- |
| `forwardRef`                           | `ref` como prop                       |
| `MyContext.Provider`                   | `MyContext` directo                   |
| `useMemo`/`useCallback` masivos        | Confiá en el React Compiler           |
| `useFormState` (de `react-dom`)        | `useActionState` (de `react`)         |
| `useEffect` + `useState` para fetching | `use()` + `Suspense` o TanStack Query |

---

## 🧠 Modelo mental general

Si tenés que llevarte **una sola idea** de React 19:

> React 19 mueve la complejidad **de tu código al framework**. Lo que antes era boilerplate (3 `useState` para un form, memoización a mano, `forwardRef`) ahora lo hace React por vos.

Tu trabajo cambia: en vez de escribir **el cómo** (loading, error, memo), describís **el qué** (la action, los datos, el resultado), y React se encarga del resto.

---

## 📎 Para seguir

- Doc oficial: <https://react.dev>
- Blog de la release: <https://react.dev/blog/2024/12/05/react-19>
- React Compiler 1.0: <https://react.dev/blog/2025/10/07/react-compiler-1>
- React 19.2 (Activity, `useEffectEvent`): <https://react.dev/blog>

➡️ Pasá ahora a **`EJEMPLOS.md`** para ver código que corre, y **`TAREA.md`** para lo que te llevás a practicar a casa.
