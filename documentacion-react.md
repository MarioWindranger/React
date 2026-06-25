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
JSX es una extensión de sintaxis que te permite escribir algo que parece HTML dentro de JavaScript. Como no es HTML puro, el navegador no lo entiende directamente — una herramienta llamada Babel lo transforma a JavaScript puro antes de ejecutarse:

```
// Lo que tú escribes (JSX)
const elemento = <h1> Hola </h1>;

// Lo que Babel genera (JS puro)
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
function Tarjeta(props) {  // "props" es como una arreglo que contiene los valores de los props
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
Los props son de solo lectura. **Un componente hijo nunca puede modificar los props que recibe:**, ni tampoco puede modificar variables dentro del componente hijo.
```
function Tarjeta({ nombre }) {
  nombre = "otro nombre"; // ❌ Nunca hagas esto
  return <h2>{nombre}</h2>;
}
```
Los datos fluyen en una sola dirección: de padre a hijo. Siempre. Si un hijo necesita cambiar algo, hay otros mecanismos para eso,
que es exactamente lo que veremos con useState.

## UseState


