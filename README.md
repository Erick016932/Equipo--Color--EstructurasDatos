# Tricke Love
Integrantes:

Erick de Jesus Coxca Hernadez:| Líder de proyecto / Arquitectura base, flujo narrativo y estructuras | Matriz 2D, Lista enlazada simple, Lista doblemente enlazada, Lista circular, `List<T>`, `Stack<T>`, `Queue<T>`, `Dictionary<K,V>`, Grafo (lista de adyacencia), Árbol binario de búsqueda | `ProyectoEquipoNaranja/Models/`, `ProyectoEquipoNaranja/Services/`, `ProyectoEquipoNaranja/Program.cs`, `script.rpy`[cite: 2, 12] |

Guadalupe Michelle Mendoza Gomez:| *[Indicar estructuras asignadas]* | `ProyectoEquipoNaranja/Models/...` |

irvig jafet machorro leon:| *[Ej. Rutas, diálogos y pruebas]* | *[Indicar estructuras asignadas]* | `ProyectoEquipoNaranja/Services/...` |

Daniel Hernández May: | *[Implementador de imagenes]* |


1. **Arreglo o Matriz 2D (`char[,]`)**
   * **Para qué sirve:** Representa la cuadrícula del mapa/escenario del juego (cafetería, oficina y zonas interactivas).
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Services/MapaMatrizService.cs`[cite: 2, 9].
2. **Lista enlazada simple**
   * **Para qué sirve:** Almacena la secuencia lineal de diálogos y eventos ocurridos durante el día de Tony.
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Models/ListaSimple.cs` y `script.rpy`[cite: 2, 3].
3. **Lista doblemente enlazada**
   * **Para qué sirve:** Permite navegar hacia adelante y hacia atrás en el historial de escenas, recuerdos o pistas del personaje.
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Models/ListaDoble.cs`.
4. **Lista circular**
   * **Para qué sirve:** Gestiona el ciclo continuo de turnos y momentos del día (Mañana → Tarde → Noche).
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Models/ListaCircular.cs`[cite: 2].
5. **Lista dinámica (`List<T>`)**
   * **Para qué sirve:** Administra la colección general de ítems, personajes disponibles y opciones activas del jugador.
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Models/Producto.cs` y `Program.cs`[cite: 2, 8].
6. **Pila (`Stack<T>`)**
   * **Para qué sirve:** Permite deshacer la última acción o regresar al menú/decisión anterior (comportamiento LIFO).
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Services/HistorialAccionesService.cs`[cite: 2].
7. **Cola (`Queue<T>`)**
   * **Para qué sirve:** Gestiona los pedidos de café en la cafetería de Coral en orden de llegada (comportamiento FIFO).
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Services/PedidosCafeteriaService.cs`[cite: 2].
8. **Diccionario (`Dictionary<K,V>`)**
   * **Para qué sirve:** Busca de forma instantánea el menú de bebidas, estadísticas de afinidad (`valentia_tony`, `confianza_coral`) y descripciones por clave.
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Services/CatalogoService.cs`[cite: 2, 3].
9. **Grafo mediante lista de adyacencia**
   * **Para qué sirve:** Modela las conexiones y rutas de traslado entre ubicaciones del juego (Casa de Tony, Oficina, Cafetería, Parque).
   * **Dónde se utiliza:** `ProyectoEquipoNaranja/Services/GrafoUbicacionesService.cs`[cite: 2].
10. **Árbol binario de búsqueda (ABB)**
    * **Para qué sirve:** Ordena y busca rápidamente los puntajes de afinidad y los finales desbloqueados.
    * **Dónde se utiliza:** `ProyectoEquipoNaranja/Models/ArbolBinarioBusqueda.cs`[cite: 2].
    * ## Información Técnica y Ejecución

* **Motor y Entorno:** Ren'Py SDK (novela visual) y .NET 8.0 / 10.0 en C# (lógica de estructuras de datos en consola)[cite: 2, 10, 12].
* **Dependencias:** SDK de Ren'Py instalado para ejecutar `script.rpy` y .NET SDK para compilar `ProyectoEquipoNaranja.csproj`[cite: 2, 12].
* **Instrucciones para abrir y ejecutar:**
  1. Clonar el repositorio:
     ```bash
     git clone [https://github.com/Erick016932/Proyecto-Equipo-Naranja.git](https://github.com/Erick016932/Proyecto-Equipo-Naranja.git)
     ```
  2. **Ejecutar lógica en C#:** Entrar a la carpeta `ProyectoEquipoNaranja` y ejecutar `dotnet run` en la terminal[cite: 2, 12].
  3. **Ejecutar novela visual:** Abrir la carpeta raíz en el lanzador de Ren'Py y hacer clic en **Launch Project**[cite: 2, 12].
* **Controles:**
  * **Novela visual (Ren'Py):** Clic izquierdo o `Espacio` para avanzar diálogos; ratón para elegir opciones en los menús.
  * **Consola (C#):** Teclado numérico (`1-10`) y `Enter` para probar cada estructura de datos[cite: 2].
* **Errores conocidos:** Ninguno crítico tras la depuración de etiquetas y variables[cite: 2].

---

## Evidencias de Pruebas y Correcciones

* **Prueba 1 (Depuración de `script.rpy` en Ren'Py):** Se detectaron variables de estado sin inicializar (`valentia_tony`, `confianza_coral`, `ruta_coral`), bloques `elif` huérfanos y escenas no declaradas (`calle_noche`, `cafe_tarde`)[cite: 3]. **Corrección:** Se agregaron las declaraciones `default` al inicio del guion, se estructuró el `menu:` principal y se unificaron los nombres de escenas y etiquetas[cite: 3].
* **Prueba 2 (Flujo de Git y Pull Requests):** Se verificó que el código base compilara en `ProyectoEquipoNaranja` y que las ramas `feature/...` se integraran correctamente hacia `main`[cite: 2, 5].






