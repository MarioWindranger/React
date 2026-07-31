# Documentación de React para Junior

## ¿Qué es React y por qué existe?
React es una librería de JavaScript creada por Meta (Facebook) en 2013, diseñada para construir interfaces de usuario, específicamente lo que el usuario ve e interactúa en el navegador. Para entender porque existe, primero hay que entender que problema resuelve.

### El problema que React soluciona
Con JavaScript vanilla (JavaScript puro, como el que usaste en Mokepon), cuando el estado de tu app cambia, tú tienes que actualizar el DOM manualmente: **(¿Cómo funciona el DOM? El navegador lee el HTML como texto, lo analiza con un parser, crea una red de objetos y clases, basadas en las etiquetas HTML, en memoria (el DOM) y luego expone esos objetos y clases a JavaScript mediante la API del DOM.)**

```
document.getElementById('contador').textContent = nuevoValor
document.getElementById('boton').disabled = true
document.querySelector('.mensaje').classList.add('visible')
```

Esto funciona bien en apps pequeñas. Pero cuando la interfaz de usuario (UI) se vuelve compleja (ejemplo: muchos elementos que dependen del mismo dato, datos que cambian frecuentemente, múltiples vistas) ese enfoque se convierte en un caos difícil de mantener.

React resuelve esto con una idea simple pero poderosa: **tú describes cómo debería verse la UI según el estado, y React se encarga de actualizar el DOM automáticamente.**

```
// React — tú describes, React actualiza. Algunos comandos son propios de React ya los veremos más adelante
function Contador() {
  const [valor, setValor] = useState(0); 

  return (
    <div>
      <p> {valor} </p>
      <button onClick = {() => setValor(valor + 1)}> Sumar </button>
    </div>
  );
}
```

No hay `.getElementById`, no hay `.textContent`, no hay `.classList`. Es decir, no estás accediendo a ninguno de los métodos que están contenidos en las clases del DOM. Solo: "si valor cambia, este es el HTML que quiero".

## Componentes y JSX
### ¿Qué es un componente?
Un componente en React es simplemente una función de JavaScript que devuelve HTML. Eso es todo. Ejemplo:
```
function Saludo() {
  return <h1> Hola mundo </h1>;
}
```

Esa función `Saludo` es un componente. Y ese "HTML" que devuelve — `<h1>Hola, mundo</h1>` — no es HTML real, es JSX.

### ¿Qué es JSX?
JSX es una extensión de sintaxis que te permite escribir algo que parece HTML dentro de JavaScript. Como no es HTML puro, el navegador no lo entiende directamente — un compilador (que puede ser babel) lo transforma a JavaScript puro antes de ejecutarse:

```
// Lo que tú escribes (JSX)
const elemento = <h1> Hola </h1>;

// Lo que el compilador genera (JS puro)
const elemento = React.createElement("h1", null, "Hola");
```
Nunca vas a escribir `React.createElement` a mano porque JSX existe precisamente para evitarlo. Pero es útil saber qué hay debajo.

### Las reglas de JSX
JSX parece HTML pero tiene diferencias importantes:

1. Un solo elemento raíz. Cada componente debe retornar un solo elemento contenedor.
```
// ❌ Error — dos elementos raíz
return (
  <h1>Título</h1>
  <p>Texto</p>
);

// ✅ Correcto — envuelto en un div
return (
  <div>
    <h1>Título</h1>
    <p>Texto</p>
  </div>
);

// ✅ También correcto — Fragment (no genera nodo en el DOM)
return (
  <>
    <h1>Título</h1>
    <p>Texto</p>
  </>
);
```
2. Las etiquetas siempre se cierran.
```
// ❌ En HTML esto funciona, en JSX no
<input type="text">
<img src="foto.jpg">

// ✅ En JSX siempre se cierran
<input type="text" />
<img src="foto.jpg" />
```

3.  Los atributos cambian de nombre. Porque class y for son palabras reservadas en JavaScript.
```
// ❌
<div class="caja">
<label for="nombre">

// ✅
<div className="caja">
<label htmlFor="nombre">
```

4. JavaScript dentro de JSX va entre llaves `{}`.
```
const nombre = "Mario";

return <h1> Hola, {nombre} </h1>;
// Resultado: <h1> Hola, Mario </h1>
```
Las llaves son una "ventana" a JavaScript. Adentro puedes poner cualquier expresión: variables, operaciones, llamadas a funciones — pero no sentencias como if o for.
```
const precio = 100;

return (
  <p>Total: {precio * 1.15} USD</p>
);
```

### Componentes dentro de componentes
Aquí es donde React empieza a volverse poderoso. Los componentes se pueden usar como si fueran etiquetas HTML:
```
function Avatar() {
  return <img src="perfil.jpg" className="avatar" />;
}

function Tarjeta() {
  return (
    <div className="tarjeta">
      <Avatar />  // se usa el componente Avatar() en forma de etiqueta para que se convierta en piezas de HTML reutilizable.
      <p>Mario Ramírez</p>
    </div>
  );
}
```
`<Avatar />` dentro de Tarjeta es exactamente igual a usar `<div>` o `<h1>` — excepto que tú lo definiste. Esta capacidad de componer componentes es la idea central de React. Dicho esto, el ejemplo que ves en el código todavía tiene un problema: Tarjeta siempre muestra "Mario Ramírez". Para que sea verdaderamente reutilizable, necesita poder recibir datos distintos cada vez. Eso es exactamente lo que resuelven las props, que veremos en la siguiente sección.

### Una regla que nunca se rompe
Los componentes siempre empiezan con mayúscula. React usa esto para distinguir entre una etiqueta HTML nativa y un componente tuyo:
```
<div>    // etiqueta HTML nativa
<Avatar> // componente de React
```

Si escribes `<avatar>` en minúscula, React lo interpreta como una etiqueta HTML desconocida y no funciona.

## Props
Props es la abreviación de properties. Son la forma de pasarle datos a un componente desde afuera, igual que los argumentos de una función. Veamos dos ejemplos analógicos:

```
// Función normal JavaScript puro
function saludar(nombre) {
  return "Hola, " + nombre
}

saludar("Mario")
```

```
// Componente React — mismo concepto
function Saludo(props) {
  return <h1> Hola, {props.nombre} </h1>;
}

<Saludo nombre="Mario" />
```
Los props se escriben igual que atributos HTML en el lugar donde usas el componente, y llegan dentro de la función como un objeto.

### Cómo fluyen los props
```
// Componente padre — envía los datos
function App() {
  return (
    <Tarjeta
      nombre="Mario Ramírez"
      foto="mario.jpg"
      rol="Developer"
    />
  );
}

// Componente hijo — los recibe
function Tarjeta(props) {  // "props" es como un objeto que contiene los valores de los props
  return (
    <div className="tarjeta">
      <img src={props.foto} />
      <h2>{props.nombre}</h2>
      <p>{props.rol}</p>
    </div>
  );
}
```
Ahora Tarjeta puede mostrar cualquier persona, no solo Mario. **El componente es el molde, los props son los datos que lo llenan.**

### Desestructuración: la forma en la que vas a escribir los props
En la práctica casi nadie escribe `props.nombre`, `props.foto`, etc. Mejor se aplica el destructuring. Se desestructura directamente en los parámetros:
```
// En vez de esto:
function Tarjeta(props) {
  return <h2> {props.nombre} </h2>;
}

// Se escribe así:
function Tarjeta({ nombre, foto, rol }) { // nombre, foto, rol vienen del componente App
  return (
    <div className="tarjeta">
      <img src={foto} />
      <h2>{nombre}</h2>
      <p>{rol}</p>
    </div>
  );
}
```
Es exactamente la misma desestructuración de objetos de JavaScript que ya conoces. React ya sabe que el parámetro de un componente es un prop. Con `{ }` accedes directamente al nombre del prop (foto, rol, etc). El resultado es más limpio y es el estilo estándar.

### Props con valores por defecto
Si un prop puede no venir, puedes definir un valor por defecto directamente en la desestructuración:
```
function Tarjeta({ nombre, foto, rol = "Sin rol asignado" }) {
  return (
    <div className="tarjeta">
      <img src={foto} />
      <h2>{nombre}</h2>
      <p>{rol}</p>
    </div>
  );
}

// Si no le pasas rol, usa "Sin rol asignado"
<Tarjeta nombre="Ana" foto="ana.jpg" />
```

### Reutilización real
Ahora sí el componente es verdaderamente reutilizable, puedes renderizar (tomar el código y convertirlo en una página web interactiva dentro del navegador) una lista entera pasando datos distintos.
```
function App() {
  return (
    <div>
      <Tarjeta nombre="Mario Ramírez" foto="mario.jpg" rol="Backend Dev" />
      <Tarjeta nombre="Ana García"    foto="ana.jpg"   rol="Designer" />
      <Tarjeta nombre="Luis Torres"   foto="luis.jpg"  rol="Frontend Dev" />
    </div>
  );
}

function Tarjeta({ nombre, foto, rol }) { 
  return (
    <div className="tarjeta">
      <img src={foto} />
      <h2>{nombre}</h2>
      <p>{rol}</p>
    </div>
  );
}
```
Tres instancias del mismo componente, tres resultados distintos. Y si mañana cambias el diseño de `Tarjeta`, las tres se actualizan solas.

### La regla más importante de los props
Los props son de solo lectura. **Un componente hijo nunca puede modificar los props que recibe**, ni tampoco puede modificar variables dentro del componente hijo.
```
function Tarjeta({ nombre }) {
  nombre = "otro nombre"; // ❌ Nunca hagas esto
  return <h2>{nombre}</h2>;
}
```
Los datos fluyen en una sola dirección: de padre a hijo. Siempre. Si un hijo necesita cambiar algo, hay otros mecanismos para eso,
que es exactamente lo que veremos con `useState`.

## UseState
Con lo que sabes hasta ahora, tus componentes son estáticos — muestran datos, pero no cambian. Si el usuario hace clic en algo, no pasa nada.
El problema es que JavaScript normal no funciona para esto:
```
function Contador() {
  let cuenta = 0; // ❌ variable normal

  return (
    <div>
      <p>{cuenta}</p>
      <button onClick={() => cuenta++}>Sumar</button>
    </div>
  );
}
```
Esto no funciona. `cuenta` cambia en memoria, pero React no se entera — nunca vuelve a dibujar el componente. Las variables normales en JavaScript (como let cuenta = 0) son "mudas". Cuando tú haces `cuenta++`, el procesador de la computadora cambia un número en la memoria RAM, pero nadie le avisa a React.

JavaScript puro no tiene un sistema automático que diga: "Oigan todos, ¡la variable `cuenta` acaba de cambiar!". Como no hay ninguna alarma, React no tiene idea de que algo ocurrió y, por lo tanto, no vuelve a ejecutar la función para redibujar la pantalla.

Además, hay otro problema: las funciones en JavaScript se limpian al terminar. Si por alguna otra razón el componente se volviera a dibujar, la línea `let cuenta = 0`; se ejecutaría otra vez, reiniciando tu contador a cero. ¡Perderías el progreso!

React no puede adivinar cuándo cambias una variable común de JavaScript. Necesita que uses sus propias herramientas (useState) para poder enterarse de los cambios y activar el proceso de redibujo.

### useState es la solución
`useState` es básicamente un arreglo que tiene dos valores: el que defines dentro de su paréntesis y una función
```
import { useState } from "react";

function Contador() {
  const [cuenta, setCuenta] = useState(0); // el estado es el numero de la cuenta

  return (
    <div>
      <p>{cuenta}</p>
      <button onClick={() => setCuenta(cuenta + 1)}>Sumar</button>
    </div>
  );
}
```
Ahora cuando el usuario hace clic, la pantalla se actualiza. Analicemos la línea clave:
```
const [cuenta, setCuenta] = useState(0);
```

Lo que estás viendo ahí es un concepto de JavaScript llamado desestructuración de arreglos (array destructuring).
Cuando tú ejecutas `useState(0)`, React te devuelve un arreglo con exactamente dos elementos. En lugar de acceder a ellos por su posición (como arreglo[0] y arreglo[1]), JavaScript te permite guardarlos directamente en variables usando los corchetes `[ ]` a la izquierda.

#### ¿Cómo se divide ese arreglo?
El orden aquí es sagrado. `useState` siempre te va a devolver la estructura de la siguiente manera:

- El primer elemento (`cuenta`): Es la variable que guarda el valor actual del estado. Como le pasaste un 0 entre los paréntesis de `useState(0)`, el valor inicial de `cuenta` será 0.

- El segundo elemento (`setCuenta`): Es una función especial que React te da para que puedas modificar el valor de la variable anterior y, al mismo tiempo, le avise a la pantalla que debe actualizarse (renderizarse) con el nuevo número.

#### Para verlo de forma más clara:
Si no existiera la desestructuración de arreglos, tendrías que escribir el mismo código de una manera mucho más larga y aburrida, que se vería así:
```
// Esto es exactamente lo mismo que tienes en tu imagen:
const miEstado = useState(0); // Devuelve un arreglo: [0, function]

const cuenta = miEstado[0];    // Primer elemento (el valor)
const setCuenta = miEstado[1]; // Segundo elemento (la función)
```

### La regla fundamental
Nunca modificas el estado directamente. Siempre usas la función setter:
```
// ❌ Nunca así
cuenta = cuenta + 1;
cuenta++;

// ✅ Siempre así
setCuenta(cuenta + 1);
```
Cuando llamas a `setCuenta`, React sabe que el estado cambió, re-ejecuta la función del componente, y actualiza solo lo que cambió en el DOM. Eso es el ciclo de vida básico de React.

### ¿Cómo opera React con el navegador y JavaScript?
Para entender cómo cooperan, imagínalos como tres departamentos en una empresa de construcción:

- El Navegador (El Terreno Real / El DOM): Es la pantalla que ve el usuario. Modificar el navegador directamente (con comandos viejos de JavaScript como `document.appendChild`) es una operación muy "pesada" y lenta para la computadora.

- JavaScript (El Arquitecto): Es el lenguaje de programación plano. Calcula los números, maneja los clics, pero por sí solo no sabe cómo dibujar interfaces de forma eficiente.

- React (El Contratista Inteligente): Se mete en el medio de los dos para hacer el trabajo eficiente.

#### El proceso paso a paso:
1. El renderizado inicial: Cuando tu aplicación arranca, React ejecuta la función `Contador()`. Al ver el código que pusiste dentro del `return`, React crea un plano digital llamado Virtual DOM (una copia exacta de la pantalla pero en la memoria de React, que es ultrarrápida).

2. La entrega al Navegador: React toma ese plano digital y traza, de una sola vez, el HTML real en el navegador.

3. El "Anclaje" del Estado: Cuando usas `useState(0)`, le estás diciendo a React: "Por favor, guarda este 0 en tu caja fuerte personal, fuera de mi función". React te devuelve la variable y una función especial, que lo nombramos como `setCuenta` en el destructuring.

#### ¿Por qué `setCuenta` si funciona?
La función `setCuenta` no es una simple asignación. **Es un disparador de eventos interno**. Cuando tú ejecutas `setCuenta(cuenta + 1)`, ocurren dos cosas de inmediato:

- Paso A: React va a su "caja fuerte" y cambia el 0 por un 1.

- Paso B (La Alarma): `setCuenta` activa una alerta interna que le dice al motor de React: "¡El componente `Contador` tiene datos nuevos! Por favor, vuelve a ejecutarlo inmediatamente".

**Al recibir la alarma, React vuelve a correr la función, genera un nuevo plano digital (Virtual DOM), lo compara con el anterior y actualiza el navegador real en milisegundos.**

En conclusión: React no puede adivinar cuándo cambias una variable común de JavaScript. Necesita que uses sus propias herramientas (useState) para poder enterarse de los cambios y activar el proceso de redibujo.

### El estado puede ser cualquier tipo de dato
```
// Número
const [edad, setEdad] = useState(25);

// String
const [nombre, setNombre] = useState("Mario");

// Booleano — muy común para mostrar/ocultar cosas
const [visible, setVisible] = useState(false);

// Objeto
const [usuario, setUsuario] = useState({ nombre: "Mario", rol: "Dev" });

// Array
const [tareas, setTareas] = useState([]);
```

### Ejemplo más realista: un toggle
Un patrón que vas a usar constantemente: mostrar u ocultar algo.

```
function Panel() {
  const [abierto, setAbierto] = useState(false);

  return (
    <div>
      <button onClick={() => setAbierto(!abierto)}>  // La función setter cambia el estado en el virtual DOM.
        {abierto ? "Cerrar" : "Abrir"} // Si abierto es true entonces muestra un texto en el botón que diga "Cerrar"
      </button> 

      {abierto && <p>Contenido del panel</p>}  // Hace cálculo usando lógica matemática 1 ^ p = p en caso de true
    </div>
  );
}
```

### Estado con objetos — cuidado importante
Cuando el estado es un objeto, no puedes mutar solo una propiedad. Tienes que crear un objeto nuevo con el spread operator:
```
const [usuario, setUsuario] = useState({ nombre: "Mario", rol: "Dev" });

// ❌ Esto no funciona — React no detecta el cambio
usuario.nombre = "Ana"; // No puedes ejecutar cambios sin que react se entere. Para eso se usa el useState
setUsuario(usuario);

// ✅ Esto sí — creas un objeto nuevo
setUsuario({ ...usuario, nombre: "Ana" });
```
`{ ...usuario, nombre: "Ana" }` copia todas las propiedades de `usuario` y sobreescribe solo `nombre`. React compara el objeto anterior con el nuevo y detecta que cambió.

### Ejemplo completo — los tres conceptos juntos
Aquí componentes, props y `useState` trabajando en conjunto:
```
import { useState } from "react";

function BotonLike({ etiqueta }) {
  const [likes, setLikes] = useState(0);

  return (
    <button onClick={() => setLikes(likes + 1)}>
      {etiqueta} : {likes} ❤️ // Construyes tres botones en pantalla (React, Node.js, PostgreSQL) con su primer estado (0)
    </button>
  );
}

function App() {
  return (
    <div>
      <BotonLike etiqueta="React" />
      <BotonLike etiqueta="Node.js" />
      <BotonLike etiqueta="PostgreSQL" />
    </div>
  );
}
```

Cada `BotonLike` tiene su propio estado independiente. **Darle like a React no afecta el contador de Node.js**. Eso es importante: **el estado vive dentro del componente, no es compartido entre instancias.**

Si cambia el estado, React vuelve a ejecutar la función del componente y recalcula cómo debería verse la interfaz de usuario. Luego actualiza únicamente las partes de la pantalla que realmente cambiaron.

## useEffect
Todo lo que has visto hasta ahora pasa dentro de React: props que llegan, estado que cambia, la UI que se redibuja. Pero en una app real necesitas conectarte con cosas que están fuera de React: pedir datos a una API, guardar algo en localStorage, iniciar un timer, suscribirte a un evento del navegador. A eso se le llama efecto secundario (side effect), cualquier cosa que tu componente hace además de simplemente renderizar.
```
function Perfil() {
  // ❌ Esto es un problema: Si ya le entregaste una vez datos al cliente no vas a querer hacerlo varias veces sin que lo solicite.
  fetch("https://api.com/usuario") 
    .then(res => res.json())
    .then(data => console.log(data));

  return <div>...</div>;
}
```
Si haces el `fetch` directamente en el cuerpo del componente, se ejecuta en cada render. Si ejecutas en el `return` un `useState`, cada vez que cambia cualquier estado, vuelve a pedir los datos, infinitamente. Necesitas una forma de decir "ejecuta esto, pero no en cada render, solo cuando corresponda". Eso es `useEffect`.

### La sintaxis básica
```
import { useState, useEffect } from "react";

function Perfil() {
  const [usuario, setUsuario] = useState(null);

  useEffect(() => {
    fetch("https://api.com/usuario")
      .then(res => res.json())
      .then(data => setUsuario(data));
  }, []);

  return <div>{usuario ? usuario.nombre : "Cargando..."}</div>;
}
```
`useEffect` recibe dos argumentos:

1. Una función — el código que quieres ejecutar
2. Un array de dependencias — `[]` en este caso

Ese segundo argumento es la parte más importante de todo el hook.

### El array de dependencias — controla cuándo se ejecuta
Hay tres formas de usarlo, y cada una tiene un comportamiento completamente distinto:
```
// 1. Sin array — se ejecuta en CADA render
useEffect(() => {
  console.log("Me ejecuto siempre");
});

// 2. Array vacío — se ejecuta UNA SOLA VEZ, al montar el componente
useEffect(() => {
  console.log("Me ejecuto solo al inicio");
}, []);

// 3. Array con valores — se ejecuta cuando ESOS valores cambian
useEffect(() => {
  console.log("El id cambió, vuelvo a pedir datos");
}, [id]);
```

El caso más común en la práctica es el número 2 y el número 3. El caso 1 (sin array) casi nunca es lo que quieres — normalmente causa loops o renders innecesarios.

### Ejemplo con dependencia real
Digamos que tienes un componente que muestra el detalle de un usuario según su `id`, y ese `id` puede cambiar (por ejemplo, el usuario navega a otro perfil):

```
function Perfil({ id }) {
  const [usuario, setUsuario] = useState(null);

  useEffect(() => {
    setUsuario(null); // opcional: limpiar mientras carga el nuevo
    fetch(`https://api.com/usuario/${id}`)
      .then(res => res.json())
      .then(data => setUsuario(data));
  }, [id]);

  return <div>{usuario ? usuario.nombre : "Cargando..."}</div>;
}
```
**Cada vez que `id` cambia, useEffect se vuelve a ejecutar y trae los datos del nuevo usuario**. Si `id` no cambia, aunque el componente se re-renderice por otra razón, el efecto no se repite.

### La función de limpieza (cleanup)
Algunos efectos necesitan "deshacerse" cuando el componente desaparece o antes de volver a ejecutarse. Para eso, `useEffect` puede retornar una función:
```
useEffect(() => {
  const timer = setInterval(() => {
    console.log("tick");
  }, 1000);

  return () => clearInterval(timer); // cleanup
}, []);
```
**El código dentro de `useEffect` se ejecuta después de que React renderiza el componente.**

React ejecuta esa función de limpieza automáticamente cuando el componente se desmonta (desaparece de la pantalla), o justo antes de volver a correr el efecto si las dependencias cambian.
Esto es crítico para evitar fugas de memoria: si no limpias un `setInterval` o una suscripción, sigue corriendo aunque el componente ya no exista.

### El error más común: el loop infinito
```
function Contador() {
  const [cuenta, setCuenta] = useState(0);

  // ❌ Loop infinito
  useEffect(() => {
    setCuenta(cuenta + 1);
  }); // sin array de dependencias

  return <p>{cuenta}</p>;
}
```
Qué pasa aquí: el componente renderiza → el efecto corre → `setCuenta` cambia el estado → React vuelve a renderizar → el efecto corre otra vez → y así infinitamente. Esta es la razón número uno por la que principiantes rompen su app con `useEffect`. La regla mental: si dentro del efecto estás llamando a un setter que depende de una dependencia mal puesta (o ausente), revisa el array.

### Conectando con tu experiencia backend
Ya que tu stack es Node/Express/Prisma, el patrón que más vas a usar en la práctica es exactamente el del segundo ejemplo: `useEffect` con array vacío `[]` para hacer un `fetch` a tu propia API REST apenas se monta el componente — es el equivalente frontend de "cuando arranca esta pantalla, pide los datos".
```
function ListaTareas() {
  const [tareas, setTareas] = useState([]);
  const [cargando, setCargando] = useState(true);

  useEffect(() => {
    fetch("http://localhost:3000/api/tareas")
      .then(res => res.json())
      .then(data => {
        setTareas(data);
        setCargando(false);
      });
  }, []);

  if (cargando) return <p>Cargando...</p>;

  return (
    <ul>
      {tareas.map(t => <li key={t.id}> {t.nombre} </li>)}
    </ul>
  );
}
```
Este patrón — estado para los datos, estado para el loading, useEffect para el fetch — es prácticamente el "hola mundo" de conectar React con un backend como el tuyo.

## ¿Qué es Vite?
Es una herramienta que arma y sirve tu proyecto de React durante el desarrollo. No es un framework, es mas como un "motor" que corre detrás de escena mientras programas. Para entender porque existe hay que ver que problema resuelve.

Cuando escribes esto: 
```
function Saludo() {
  return <h1>Hola</h1>;
}
```
El navegador no puede ejecutar ese código directamente. `<h1> Hola </h1>` dentro de JavaScript no es válido para él. Como vimos antes, esto es JSX, y necesita transformarse a `React.createElement(...)` antes de poder correr.

Además, en tu proyecto real vas a tener docenas de archivos `.jsx` separados (App.jsx, ListaUsuarios.jsx, TarjetaUsuario.jsx), y el navegador necesita recibir un solo archivo JavaScript final, no veinte archivos sueltos importándose entre sí a su manera. 
Entonces alguien tiene que:

1. Transformar todo el JSX a JavaScript normal.
2. Juntar todos tus archivos en uno (o unos pocos) optimizados.
3. Servir eso en un servidor local mientras programas.
4. Actualizar el navegador automáticamente cada vez que guardas un cambio.

Eso es exactamente lo que hace Vite.

### ¿Cómo usar Vite para crear un proyecto de React?
1. Abrimos una cmd y vamos a nuestro proyecto donde queremos correr Vite y lo instalamos desde ahí:
```
npm create vite@latest mi-frontend -- --template react
```

Esto te genera una carpeta dentro de tu carpeta raiz, con una estructura ya armada:
```
mi-frontend/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx
    └── main.jsx
```
Y cuando corres:
```
npm run dev
```

Vite levanta un servidor local (típicamente http://localhost:5173) que:

- Sirve tu app en el navegador.
- Transforma tu JSX en tiempo real.
- Detecta cambios en tus archivos y actualiza la pantalla sola, sin que tengas que refrescar manualmente (a esto se le llama Hot Reload).

### ¿ Por qué el navegador necesita que Vite le sirva un servidor ?
Si tienes un archivo `index.html` normal, y haces doble clic sobre él, el navegador lo abre directamente desde tu disco duro. No necesitas ningún servidor. Si tienes por ejemplo: 
```
<!DOCTYPE html>
<html>
<body>
    <h1>Hola</h1>
</body>
</html>
```
El navegador entiende ese HTML perfectamente.

Ahora supongamos que con React tienes:
```
import ListaUsuarios from "./ListaUsuarios";

function App() {
  return (
    <div>
      <ListaUsuarios />
    </div>
  );
}

export default App;
``` 

El navegador no entiende jsx, `export`, `import`, la estructura del proyecto, módulos de React, dependencias de `node_modules`.
Entonces el navegador va a necesitar que Vite prepare todo eso antes.

Cuando escribes `npm run dev` Vite crea un pequeño servidor web en tu computador. Cuando el navegador pide: `http://localhost:5173`, Vite responde: 
```
Aquí tienes el HTML.

Aquí tienes el JavaScript.

Ya convertí el JSX.

Ya resolví los imports.

Aquí están los archivos de React.
```
Es decir, Vite actúa como un intermediario.

### ¿Por qué usar un servidor y no otro programa?
Porque los navegadores están diseñados para pedir recursos mediante HTTP.
Por ejemplo:
```
Navegador
      │
      │ GET /
      ▼
Servidor (Vite)
      │
      │ index.html
      ▼
Navegador
```
Luego el navegador pide `GET /src/main.jsx`, Vite responde: Aquí está el JavaScript convertido.
Después el navegador pide `GET /src/App.jsx`, Vite responde: Ya transformé el JSX.

### ¿Y cuándo la aplicación esté terminada?
Cuando ejecutas el comando `npm run build` Vite genera una carpeta donde van a estar todos los archivos listos para que los pongas en producción en un servidor web. Ejemplo de carpeta que genera Vite:
```
dist/
    index.html
    assets/
        index-3F8A2.js
        index.css
```
En ese momento ya no necesitas Vite. Puedes subir esos archivos a cualquier servidor web (Apache, Nginx, Vercel, etc). Los usuarios nunca ejecutan Vite. 




















