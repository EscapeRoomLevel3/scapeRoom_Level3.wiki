<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Épica: Nivel 3 — Los Servidores</h1><h2>Descripción</h2><p>El <strong>Nivel 3 — Los Servidores</strong> es una etapa de la historia de <strong>NEXUS-9</strong> en la que el jugador debe explorar una sala de servidores, encontrar tres cables, conectarlos correctamente y ejecutar una secuencia de reinicio para restaurar el sistema.</p><p>El flujo obligatorio del nivel es:</p><pre><code class="language-text">Nivel 2 completado
        ↓
     Llave 2
        ↓
      Nivel 3
        ↓
Explorar sala de servidores
        ↓
    Recoger cables
        ↓
   Conectar cables
        ↓
 Ejecutar reinicio
        ↓
Servidor restaurado
        ↓
     Llave 3
        ↓
   Nivel 4 desbloqueado
</code></pre><hr><h1>HU-01 — Acceder al Nivel 3</h1><h2>Historia de usuario</h2><p><strong>Como jugador</strong>, quiero acceder al Nivel 3 después de completar el Nivel 2, para continuar de forma correcta la historia de NEXUS-9.</p><h2>Criterios de aceptación</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> El Nivel 3 solo está disponible si el Nivel 2 fue completado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El jugador debe haber obtenido la <strong>Llave 2</strong>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Al ingresar se carga la <strong>sala de servidores</strong>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se muestra el mensaje:</p></li></ul><blockquote><p><strong>ERROR 404 — CONEXIÓN DEL SERVIDOR INTERRUMPIDA</strong></p></blockquote><h2>Regla de progresión</h2><pre><code class="language-text">Nivel 2 → Llave 2 → Nivel 3
</code></pre><hr><h1>HU-02 — Explorar la sala de servidores</h1><h2>Historia de usuario</h2><p><strong>Como jugador</strong>, quiero explorar la sala de servidores, para encontrar los elementos necesarios para reparar la conexión.</p><h2>Criterios de aceptación</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> El jugador puede desplazarse por el escenario.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Existen objetos interactivos dentro de la sala.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los elementos interactivos proporcionan feedback al jugador.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los tres cables necesarios se encuentran distribuidos en el escenario.</p></li></ul><hr><h1>HU-03 — Recoger los cables</h1><h2>Historia de usuario</h2><p><strong>Como jugador</strong>, quiero recoger los cables rojo, azul y verde, para utilizarlos posteriormente en la reparación del servidor.</p><h2>Criterios de aceptación</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Existen exactamente tres cables necesarios:</p><ul><li><p><strong>Rojo</strong></p></li><li><p><strong>Azul</strong></p></li><li><p><strong>Verde</strong></p></li></ul></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Cada cable puede ser recogido.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Un cable recogido desaparece de su ubicación original.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El cable pasa al inventario.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> No se puede recoger dos veces el mismo cable.</p></li></ul><h2>Cables requeridos</h2>
Cable | Función
-- | --
Rojo | Energía
Azul | Datos
Verde | Seguridad

<hr><h1>Condiciones de finalización</h1><p>El <strong>Nivel 3 — Los Servidores</strong> se considera completado cuando se cumplen todas las siguientes condiciones:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> El Nivel 2 está completado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> La Llave 2 fue obtenida.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los tres cables fueron recogidos.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los cables fueron conectados correctamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> La secuencia de reinicio fue ejecutada correctamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El servidor fue restaurado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se mostró el mensaje <strong>SISTEMA RESTAURADO</strong>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> La Llave 3 fue obtenida.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se registró <code inline="">level3Completed = true</code>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El progreso fue guardado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El Nivel 4 fue desbloqueado.</p></li></ul><hr><h2>Regla final de progresión</h2><pre><code class="language-text">Nivel 2
   ↓
Llave 2
   ↓
Nivel 3
   ↓
Servidor restaurado
   ↓
Ll
</code></pre></body></html><!--EndFragment-->
</body>
</html>
