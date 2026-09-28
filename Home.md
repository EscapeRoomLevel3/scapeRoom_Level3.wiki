<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🖥️ NEXUS-9 — Nivel 3: Los Servidores</h1><h1>🏡 <a href="https://chatgpt.com/c/home">Home</a></h1><hr><h2>🔐 1. Acceso al Nivel 3</h2><p>📌 Condiciones necesarias para acceder al tercer nivel.</p><h3>📋 HU-01 — Acceder al Nivel 3</h3><p><strong>Como jugador</strong>, quiero acceder al Nivel 3 después de completar el Nivel 2, para continuar de forma correcta la historia de NEXUS-9.</p><h3>✅ Criterios de aceptación</h3><ul><li><p>El Nivel 3 solo está disponible si el Nivel 2 fue completado.</p></li><li><p>El jugador debe haber obtenido la <strong>Llave 2</strong>.</p></li><li><p>Al ingresar se carga la <strong>sala de servidores</strong>.</p></li><li><p>Se muestra el mensaje:</p></li></ul><blockquote><p><strong>ERROR 404 — CONEXIÓN DEL SERVIDOR INTERRUMPIDA</strong></p></blockquote><h3>🔄 Flujo obligatorio</h3><pre><code class="language-text">Nivel 2 → Llave 2 → Nivel 3
</code></pre><hr><h2>🖥️ 2. Exploración de la Sala de Servidores</h2><p>📌 Exploración del escenario y localización de los elementos necesarios para resolver el puzzle.</p><h3>🔎 HU-02 — Explorar la sala de servidores</h3><p><strong>Como jugador</strong>, quiero explorar la sala de servidores, para encontrar los elementos necesarios para reparar la conexión.</p><h3>✅ Criterios de aceptación</h3><ul><li><p>El jugador puede desplazarse por el escenario.</p></li><li><p>Existen objetos interactivos dentro de la sala.</p></li><li><p>Los elementos interactivos proporcionan feedback al jugador.</p></li><li><p>Los tres cables necesarios se encuentran distribuidos en el escenario.</p></li></ul><hr><h2>🔌 3. Recolección de Cables</h2><p>📌 Obtención de los tres cables necesarios para reparar el servidor.</p><h3>🧰 HU-03 — Recoger los cables</h3><p><strong>Como jugador</strong>, quiero recoger los cables rojo, azul y verde, para utilizarlos posteriormente en la reparación del servidor.</p><h3>✅ Criterios de aceptación</h3><ul><li><p>Existen exactamente tres cables necesarios:</p><ul><li><p>🔴 Rojo</p></li><li><p>🔵 Azul</p></li><li><p>🟢 Verde</p></li></ul></li><li><p>Cada cable puede ser recogido.</p></li><li><p>Un cable recogido desaparece de su ubicación original.</p></li><li><p>El cable pasa al inventario.</p></li><li><p>No se puede recoger dos veces el mismo cable.</p></li></ul><h3>📊 Cables requeridos</h3>
Cable | Conexión
-- | --
🔴 Rojo | Energía
🔵 Azul | Datos
🟢 Verde | Seguridad

<hr><h2>🏁 13. Condiciones de Finalización</h2><p>El <strong>Nivel 3 — Los Servidores</strong> se considera completado cuando se cumplen todas las condiciones:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Nivel 2 completado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Llave 2 obtenida.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Tres cables recogidos.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Cables conectados correctamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Secuencia de reinicio ejecutada correctamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Servidor restaurado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Mensaje <strong>SISTEMA RESTAURADO</strong> mostrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Llave 3 obtenida.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">level3Completed = true</code>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Progreso guardado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Nivel 4 desbloqueado.</p></li></ul><h3>🔗 Regla final de progresión</h3><pre><code class="language-text">Nivel 2
   ↓
Llave 2
   ↓
Nivel 3
   ↓
Servidor restaurado
   ↓
Llave 3
   ↓
Nivel 4
</code></pre><hr></body></html><!--EndFragment-->
</body>
</html># 🖥️ NEXUS-9 — Nivel 3: Los Servidores

# 🏡 [[Home](https://chatgpt.com/c/home)](home)

---

## 🔐 1. Acceso al Nivel 3

📌 Condiciones necesarias para acceder al tercer nivel.

### 📋 HU-01 — Acceder al Nivel 3

**Como jugador**, quiero acceder al Nivel 3 después de completar el Nivel 2, para continuar de forma correcta la historia de NEXUS-9.

### ✅ Criterios de aceptación

* El Nivel 3 solo está disponible si el Nivel 2 fue completado.
* El jugador debe haber obtenido la **Llave 2**.
* Al ingresar se carga la **sala de servidores**.
* Se muestra el mensaje:

> **ERROR 404 — CONEXIÓN DEL SERVIDOR INTERRUMPIDA**

### 🔄 Flujo obligatorio

```text
Nivel 2 → Llave 2 → Nivel 3
```

---

## 🖥️ 2. Exploración de la Sala de Servidores

📌 Exploración del escenario y localización de los elementos necesarios para resolver el puzzle.

### 🔎 HU-02 — Explorar la sala de servidores

**Como jugador**, quiero explorar la sala de servidores, para encontrar los elementos necesarios para reparar la conexión.

### ✅ Criterios de aceptación

* El jugador puede desplazarse por el escenario.
* Existen objetos interactivos dentro de la sala.
* Los elementos interactivos proporcionan feedback al jugador.
* Los tres cables necesarios se encuentran distribuidos en el escenario.

---

## 🔌 3. Recolección de Cables

📌 Obtención de los tres cables necesarios para reparar el servidor.

### 🧰 HU-03 — Recoger los cables

**Como jugador**, quiero recoger los cables rojo, azul y verde, para utilizarlos posteriormente en la reparación del servidor.

### ✅ Criterios de aceptación

* Existen exactamente tres cables necesarios:

  * 🔴 Rojo
  * 🔵 Azul
  * 🟢 Verde
* Cada cable puede ser recogido.
* Un cable recogido desaparece de su ubicación original.
* El cable pasa al inventario.
* No se puede recoger dos veces el mismo cable.

### 📊 Cables requeridos

| Cable    | Conexión  |
| -------- | --------- |
| 🔴 Rojo  | Energía   |
| 🔵 Azul  | Datos     |
| 🟢 Verde | Seguridad |

---

## 🎒 4. Gestión del Inventario

📌 Control de los cables obtenidos durante el Nivel 3.

### 📦 HU-04 — Gestionar los cables en el inventario

**Como jugador**, quiero visualizar los cables que he encontrado en mi inventario, para saber cuáles tengo disponibles para reparar el servidor.

### ✅ Criterios de aceptación

* El inventario muestra únicamente los cables recogidos.
* Cada cable puede identificarse por su color.
* El estado del inventario se mantiene durante el Nivel 3.
* Un cable utilizado correctamente debe reflejar su nuevo estado.

### 🔄 Estado del cable

```text
No encontrado
      ↓
   Recogido
      ↓
Disponible
      ↓
  Conectado
```

---

## 📖 5. Guía de Conexiones

📌 Referencia para identificar dónde debe conectarse cada cable.

### 📘 HU-05 — Consultar la guía de conexiones

**Como jugador**, quiero consultar una guía de conexiones, para descubrir dónde debe conectarse cada cable.

### ✅ Criterios de aceptación

* La guía puede encontrarse o consultarse dentro del nivel.
* La información indica dónde debe conectarse cada cable.
* El jugador puede consultar la guía antes de realizar las conexiones.

### 🔌 Tabla de conexiones

| Cable    | Puerto    |
| -------- | --------- |
| 🔴 Rojo  | Energía   |
| 🔵 Azul  | Datos     |
| 🟢 Verde | Seguridad |

Estas asociaciones corresponden específicamente al puzzle del **Nivel 3**.

---

## 🔧 6. Reparación del Servidor

📌 Conexión de los cables a los puertos correspondientes del servidor.

### 🛠️ HU-06 — Conectar los cables al servidor

**Como jugador**, quiero conectar los cables encontrados a los puertos correspondientes, para restaurar las conexiones del servidor.

### ✅ Criterios de aceptación

* El cable rojo debe conectarse a **Energía**.
* El cable azul debe conectarse a **Datos**.
* El cable verde debe conectarse a **Seguridad**.
* El sistema valida cada conexión.
* Una conexión correcta proporciona feedback de éxito.
* Una conexión incorrecta proporciona feedback de error.
* El servidor no puede considerarse reparado mientras existan conexiones incorrectas o faltantes.

### 🔌 Mapa de conexiones

```text
🔴 ROJO  ───────→ ENERGÍA
🔵 AZUL  ───────→ DATOS
🟢 VERDE ───────→ SEGURIDAD
```

### ✔️ Validación

```text
        ¿Conexión correcta?
               │
        ┌──────┴──────┐
        ↓             ↓
       Sí             No
        │             │
        ↓             ↓
      Éxito          Error
```

---

## 🔄 7. Secuencia de Reinicio

📌 Restauración de los sistemas mediante la secuencia correcta.

### ⚙️ HU-07 — Ejecutar la secuencia de reinicio

**Como jugador**, quiero reiniciar los sistemas del servidor en el orden correcto, para restaurar completamente NEXUS-9.

### ✅ Criterios de aceptación

* El panel de reinicio se habilita cuando corresponda.
* La secuencia correcta debe ejecutarse en el orden establecido.
* Una secuencia incorrecta muestra feedback de error.
* La secuencia correcta restaura el servidor.
* Al finalizar aparece:

> **SISTEMA RESTAURADO**

### 🔢 Secuencia correcta

| Paso | Sistema   | Cable    |
| ---: | --------- | -------- |
|    1 | Energía   | 🔴 Rojo  |
|    2 | Datos     | 🔵 Azul  |
|    3 | Seguridad | 🟢 Verde |

### 🔗 Secuencia equivalente

```text
Energía → Datos → Seguridad
   ↓         ↓         ↓
 Rojo      Azul      Verde
```

---

## 🔑 8. Obtención de la Llave 3

📌 Recompensa obtenida después de completar correctamente el puzzle.

### 🗝️ HU-08 — Obtener la Llave 3

**Como jugador**, quiero recibir la Llave 3 después de restaurar el servidor, para poder continuar hacia el siguiente sector.

### ✅ Criterios de aceptación

* La Llave 3 solo se entrega después de resolver correctamente el puzzle.
* El jugador no puede obtenerla dos veces.
* El sistema registra que la Llave 3 fue obtenida.
* Se informa visualmente al jugador de la recompensa.

### 🔄 Flujo de obtención

```text
Conexiones correctas
        ↓
Secuencia correcta
        ↓
Servidor restaurado
        ↓
     Llave 3
```

---

## 💾 9. Guardado del Progreso

📌 Persistencia del progreso del jugador al completar el Nivel 3.

### 💾 HU-09 — Guardar el progreso del Nivel 3

**Como jugador**, quiero que mi progreso sea guardado automáticamente al completar el nivel, para no perder mi avance.

### ✅ Criterios de aceptación

* Al completar el nivel se registra que el Nivel 3 fue superado.
* Se registra la obtención de la **Llave 3**.
* Se conservan los datos necesarios para continuar.
* El progreso queda disponible para la transición al Nivel 4.

### 📊 Información almacenada

El sistema **Smart Autosave** debe conservar:

```text
Nivel
Dificultad
Llaves obtenidas
Progreso del jugador
Estado de los niveles
```

### 💾 Momentos de guardado

El progreso debe guardarse especialmente al:

* Completar un nivel.
* Obtener una llave.
* Cambiar de escena.
* Realizar una transición hacia el siguiente nivel.

---

## 🚪 10. Desbloqueo del Nivel 4

📌 Transición hacia el siguiente sector de NEXUS-9.

### 🔓 HU-10 — Desbloquear el Nivel 4

**Como jugador**, quiero que el Nivel 4 se desbloquee después de completar Los Servidores, para continuar mi escape de NEXUS-9.

### ✅ Criterios de aceptación

* El Nivel 4 permanece bloqueado mientras el Nivel 3 no esté completado.
* Para completar el Nivel 3 debe haberse restaurado el servidor.
* El jugador debe haber obtenido la **Llave 3**.
* El sistema registra:

```text
level3Completed = true
```

* Se habilita la transición hacia el Nivel 4.

### 🔄 Regla de integración

```text
Nivel 3 completado
        ↓
     Llave 3
        ↓
Nivel 4 desbloqueado
```

---

## 🗺️ 11. Flujo Completo del Nivel 3

📌 Secuencia general de progresión del nivel.

```text
┌──────────────────────────┐
│     NIVEL 2 COMPLETADO   │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│         LLAVE 2          │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│         NIVEL 3          │
│    SALA DE SERVIDORES    │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│        EXPLORAR          │
│        ESCENARIO         │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│      RECOGER CABLES      │
│    ROJO / AZUL / VERDE   │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│        INVENTARIO        │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│      CONSULTAR GUÍA      │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│     CONECTAR CABLES      │
│ R → ENERGÍA              │
│ A → DATOS                │
│ V → SEGURIDAD            │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│    SECUENCIA REINICIO    │
│      ROJO → AZUL → VERDE │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│    SISTEMA RESTAURADO    │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│         LLAVE 3          │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│       SMART AUTOSAVE     │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│   NIVEL 4 DESBLOQUEADO   │
└──────────────────────────┘
```

---

## 📋 12. Resumen de Historias de Usuario

| ID        | Historia de usuario               | Resultado               |
| --------- | --------------------------------- | ----------------------- |
| **HU-01** | Acceder al Nivel 3                | Entrada al nivel        |
| **HU-02** | Explorar la sala de servidores    | Encontrar elementos     |
| **HU-03** | Recoger los cables                | Obtener los tres cables |
| **HU-04** | Gestionar los cables              | Controlar el inventario |
| **HU-05** | Consultar la guía                 | Identificar conexiones  |
| **HU-06** | Conectar los cables               | Restaurar conexiones    |
| **HU-07** | Ejecutar la secuencia de reinicio | Restaurar servidor      |
| **HU-08** | Obtener la Llave 3                | Conseguir recompensa    |
| **HU-09** | Guardar el progreso               | Mantener avance         |
| **HU-10** | Desbloquear el Nivel 4            | Continuar la historia   |

---

## 🏁 13. Condiciones de Finalización

El **Nivel 3 — Los Servidores** se considera completado cuando se cumplen todas las condiciones:

* [ ] Nivel 2 completado.
* [ ] Llave 2 obtenida.
* [ ] Tres cables recogidos.
* [ ] Cables conectados correctamente.
* [ ] Secuencia de reinicio ejecutada correctamente.
* [ ] Servidor restaurado.
* [ ] Mensaje **SISTEMA RESTAURADO** mostrado.
* [ ] Llave 3 obtenida.
* [ ] `level3Completed = true`.
* [ ] Progreso guardado.
* [ ] Nivel 4 desbloqueado.

### 🔗 Regla final de progresión

```text
Nivel 2
   ↓
Llave 2
   ↓
Nivel 3
   ↓
Servidor restaurado
   ↓
Llave 3
   ↓
Nivel 4
```

---
