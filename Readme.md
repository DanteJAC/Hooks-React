# Guía de Referencia: Los 10 Hooks Principales en React

Los Hooks revolucionaron la forma de construir componentes en React, permitiendo usar el estado y otras características de la biblioteca sin escribir clases. A continuación, se detallan los 10 hooks principales divididos según su propósito: gestión de estado, efectos, optimización y utilidades avanzadas.

---

## 📂 1. Gestión de Estado

### `useState`
Permite añadir estado local a un componente funcional. Devuelve un array con dos elementos: el valor del estado actual y una función para actualizarlo.
* **Caso de uso típico:** Manejo de formularios, interruptores (toggles) y contadores locales.

### `useReducer`
Gestiona estados complejos mediante una función reductora (*reducer*). Es ideal para lógicas de estado que involucran múltiples subvalores o cuando el próximo estado depende del anterior.
* **Caso de uso típico:** Formularios con muchos campos interdependientes o flujos de datos complejos que replican el patrón Redux.

---

## ⚙️ 2. Sincronización y Efectos

### `useEffect`
Sincroniza el componente con sistemas externos (APIs, suscripciones, temporizadores o manipulación directa del DOM). Se ejecuta de forma asíncrona después de que el renderizado se plasma en la pantalla.
* **Caso de uso típico:** Consumo de datos de una API (fetch), configuración de un *listener* de eventos.

### `useLayoutEffect`
Es idéntico a `useEffect` en su firma, pero se ejecuta de forma **síncrona** inmediatamente después de todas las mutaciones del DOM y *antes* de que el navegador pinte la pantalla.
* **Caso de uso típico:** Medición del tamaño o posición de elementos del DOM para realizar animaciones o ajustes visuales sin parpadeos (*flickering*).

---

## 🌐 3. Contexto y Referencias

### `useContext`
Permite acceder directamente al valor de un contexto creado previamente con `React.createContext`. Elimina la necesidad de pasar propiedades manualmente a través de múltiples niveles (*prop drilling*).
* **Caso de uso típico:** Temas de la aplicación (modo oscuro/claro), datos del usuario autenticado o configuraciones de idioma.

### `useRef`
Crea un objeto de referencia mutable cuya propiedad `.current` persiste durante todo el ciclo de vida del componente sin provocar un nuevo renderizado cuando cambia.
* **Caso de uso típico:** Acceder directamente a un nodo del DOM (como enfocar un *input*), o almacenar un identificador de un temporizador (`setInterval`).

---

## ⚡ 4. Optimización de Rendimiento

### `useMemo`
Memoriza el **resultado** de un cálculo costoso. Solo vuelve a calcular el valor cuando una de las dependencias especificadas ha cambiado.
* **Caso de uso típico:** Filtrado u ordenamiento de grandes volúmenes de datos en memoria.

### `useCallback`
Memoriza la **definición** de una función en lugar de su resultado. Evita que las funciones se recreen en cada renderizado, lo que ayuda a prevenir re-renderizados innecesarios en componentes hijos optimizados con `React.memo`.
* **Caso de uso típico:** Pasar funciones como *props* a componentes hijos altamente optimizados.

---

## 🛠️ 5. Hooks Especializados y Accesibilidad

### `useId`
Genera un identificador único e inmutable entre renderizados que es estable tanto en el lado del servidor (SSR) como en el cliente.
* **Caso de uso típico:** Generación de IDs para enlazar elementos HTML con atributos de accesibilidad como `aria-describedby` o elementos `<label>` con `<input>`.

### `useImperativeHandle`
Personaliza la instancia expuesta a un componente padre a través de una referencia (`ref`). Se utiliza obligatoriamente junto con `forwardRef`.
* **Caso de uso típico:** Exponer métodos específicos de un componente hijo (como `focus()` o `scrollIntoView()`) de forma controlada hacia el componente padre.

---

## 🌟 Hooks Adicionales de Concurrencia (React 18+)

Para mejorar la fluidez de la interfaz de usuario en aplicaciones exigentes, React incluye hooks específicos de concurrencia:
* **`useDeferredValue`:** Retrasa la actualización de una parte no crítica de la interfaz de usuario para dar prioridad a interacciones inmediatas (como la escritura en un buscador).
* **`useTransition`:** Permite marcar actualizaciones de estado específicas como "no urgentes" o transiciones, evitando que la interfaz se bloquee mientras se procesan cambios pesados.

---

## ⚠️ Reglas Fundamentales de los Hooks

Para asegurar el correcto funcionamiento de la aplicación, todos estos hooks deben cumplir estrictamente con las siguientes directrices:
1.  **Llamarse solo en el nivel superior:** Nunca debes invocar hooks dentro de bucles (`for`, `while`), condiciones (`if`) o funciones anidadas.
2.  **Llamarse solo en funciones de React:** Invoca los hooks únicamente desde componentes funcionales de React o desde tus propios hooks personalizados (*custom hooks*).