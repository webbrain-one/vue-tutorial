

# vue-tutorial

> Un tutorial de Vue paso a paso, commit a commit. Realmente solo buscamos aprender a escribir una aplicación simple usando vue-cli. Las siguientes son las cosas que demostramos en cada commit.

1. Instalación de vue-cli
2. Creación de un proyecto Vue
3. Poniendo en marcha el controlador raíz o el controlador en la ruta `/` con una App.
4. Escribiendo un Componente simple y asignando una ruta a él.
5. Escribiendo dos componentes y usando composición (usando un componente dentro de otro).

## 1. Instalación de vue-cli
Primero, instalamos vue-cli globalmente de la siguiente manera:
> npm install -g vue-cli

Dependiendo de tu configuración de npm, es posible que necesites usar sudo en el comando anterior.

## 2. Crear un proyecto Vue
```
vue init webpack <project-name>
```

Aquí elegí la plantilla de webpack. Hay otras opciones disponibles. El comando init crea una aplicación Vue y un componente llamado Hello, con una ruta `/` asignada a él. Puedes ejecutar
> npm run dev

para verificar que la aplicación se está ejecutando. Asegúrate de ejecutar `npm install` antes de ejecutar la aplicación. Cambia el puerto en `config/index.js` si es necesario. Lo cambié a 18080.

## 3. Poniendo la aplicación en marcha

Para entender cómo funciona la aplicación, revisa los siguientes archivos en ese orden.
```
index.html => La página única de la aplicación SPA.
src/main.js => El archivo principal de JavaScript que crea un objeto Vue (App) y lo une a un div en la página. También define dónde encontrar las rutas (./router).
src/App.vue => El archivo Vue que define la plantilla y la lógica para inyectar contenido específico de la página basado en la ruta. El elemento `router-view` inyectará el contenido del componente Vue correspondiente.
src/router/index.js => Define las rutas que mapean los Controladores a las rutas
src/components/Hello.vue => El componente Hello que renderiza el mensaje de bienvenida y todos los enlaces.
```

Primero ejecuta `npm run dev`
Mantén `localhost:18080` abierto en un navegador.
Personalicemos un poco las cosas. Reemplacemos el mensaje de bienvenida en Hello.vue con:
>   Bienvenido a Mi Aplicación de Tutorial de Vue.js

Mágicamente, el navegador cambiará su mensaje de bienvenida en una fracción de segundo. Las herramientas de Vue se encargan de la actualización mientras `npm run dev` se esté ejecutando. La actualización es definitivamente mucho más rápida que en Angular.

## 4. Escribiendo un nuevo componente

  Ahora intentemos visitar la página `http://localhost:18080/#/about` en el navegador. Obviamente, no hay ninguna ruta asignada a ese path. Por lo tanto, todo lo que verás sería el logotipo de Vue. Esto se hace evidente a partir de la lista de archivos anterior. El router-view no puede renderizar nada para esta ruta, por lo que la página solo muestra el logotipo que es renderizado directamente por la App.

Ahora es momento de escribir un nuevo componente que renderice algo cuando accedamos a la url de about `/about`. Si examinaste los archivos de la lista anterior, es fácil adivinar qué cambiar. Los pasos son simples:

#### a. Asignar una ruta:

Agrega una nueva ruta en `src/route/index.js`
```
 {
   path: '/about',
   name: 'About',
   component: About
 }
```
 #### b. Escribir un nuevo componente:
 Obviamente, el enrutador no podrá encontrar el componente llamado About. Por lo tanto, escribimos un nuevo archivo llamado About.vue en `src/components` con el siguiente contenido.

 ```
 <template>
   <div class="about">
     <h1>{{ msg }}</h1>
   </div>
 </template>
 <script>
 export default {
   name: 'about',
   data () {
     return {
       msg: 'This is the About page. Really its just a fun experimental app'
     }
   }
 }
 </script>
 ```

Ahora la página `localhost:18080/#/about` muestra la línea sobre nuestra aplicación. ¿Por qué está ese horrible # en nuestra ruta? Espera, ¿no es posible obtener una ruta limpia antigua como `localhost:18080/about` para nuestra página?! Para eso, simplemente configura el enrutador para que use el [history mode](https://router.vuejs.org/en/essentials/history-mode.html). Pero el history mode viene con sus propias peculiaridades. Asegúrate de configurar las cosas para usar esas rutas. Continuaremos nuestro tutorial en el modo predeterminado (llamado hash mode por el horrible hash).

## 5. Componiendo Componentes
Vue ofrece formas increíblemente poderosas para componer componentes (usar un componente dentro de otro). Su simplicidad es como una bocanada de aire fresco viniendo del mundo de Angular. Aquí intentemos usar el componente About en nuestro componente de página principal (componente Hello). Todo lo que tenemos que hacer es decirle al componente Hello que vamos a usar el componente About desde tal archivo usando un elemento personalizado (similar a una directiva en Angular). Y simplemente usar el elemento personalizado en la plantilla del componente.

Así que en la sección script de Hello.vue, importamos About y lo incluimos en los componentes usados por Hello de la siguiente manera:
```
<script>
import About from './About'
export default {
  name: 'hello',
  components: { 'about': About },
  data () {
  ...
</script>
```
Ahora podemos usar el elemento <about> en la plantilla de Hello tantas veces como queramos:
```
<template>
  <div class="hello">
    ...
    <about></about>
    <about></about>
  </div>
</template>
```
Y ya podemos ver dos mensajes idénticos de `about`. Pero ambos muestran el mismo mensaje aburrido. ¿De qué sirve tener subcomponentes (llamados child components en la documentación) si solo pueden unirse a los mismos datos? Es como una clase cuyas instancias tienen todos los mismos datos. Por eso Vue proporciona props.

En un pequeño desvío, la filosofía de Vue es [props down, events up](https://vuejs.org/v2/guide/components.html#Composing-Components), lo que significa que los componentes hijos reciben props de los padres y luego emiten eventos de vuelta a los padres. ¡Eso es todo! Un hijo no puede (o más bien no debería) acceder a los datos del padre.

Así que ahora tenemos que hacer que nuestro componente padre Hello establezca los props de los componentes hijos About. Dos pasos:

a. Primero, el componente `About` debe declarar explícitamente los props que acepta. En About.vue, hagamos que `msg` sea un prop.
```
<script>
export default {
  name: 'about',
  props: ['msg'],
  data () {
  ...
}
</script>
```

b. El componente padre Hello debe pasar los valores de los props para cada componente hijo. En Hello.vue donde mostramos el componente about, pasa msg según sea necesario.
```
<template>
  <div class="hello">
    ...
    <about msg='This is about the first child component'></about>
    <about msg='This is about the second child'></about>
    <about></about>
  </div>
</template>
```

Eso es todo, hemos reutilizado un componente dentro de otro.


## Configuración de Build

``` bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev

# build for production with minification
npm run build

# build for production and view the bundle analyzer report
npm run build --report

# run unit tests
npm run unit

# run e2e tests
npm run e2e

# run all tests
npm test
```

Para una explicación detallada de cómo funcionan las cosas, consulta la [guía](http://vuejs-templates.github.io/webpack/) y la [documentación de vue-loader](http://vuejs.github.io/vue-loader).

## Una Nota sobre la Estructura de Archivos
Vue no necesita el cli y la estructura de archivos que este crea. Podríamos simplemente vincular vue.js desde el build o algún CDN y escribir nuestro propio javascript para instanciar objetos Vue con rutas. Es tan simple como:
```
<script src='http://some-cdn/vue.js'></script>
<script>
// some components
// some router code
new Vue({
    el: '#app',
    // router, template etc ...
})
</script>
```

Vue no es estricto sobre la organización de archivos (a diferencia de Angular donde es mejor colocar los componentes como sugieren los docs o enfrentar dificultades para conectarlos). `vue-cli` y por lo tanto este tutorial sí lo es.

## Nota Final
Recientemente intenté aprender Vue 2.0 y quería ver cómo el framework permite ciertas cosas muy específicas. Como, definir una ruta, crear un componente y usar composición. Aunque estoy satisfecho con el framework más allá de mis expectativas, enfrenté algunos signos de interrogación que bloquearon mi camino. Estas sorpresas probablemente no deberían desperdiciar el tiempo de otros. Este tutorial es para esos amigos que quieren explorar Vue rápidamente desde los básicos que ya conocen.
