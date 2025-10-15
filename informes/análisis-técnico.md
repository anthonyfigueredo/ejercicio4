# INFORME DE ANÁLISIS TÉCNICO

# Resultado del análisis estadístico
 + P50 = 47 ms, P90 = 524 ms, P95 = 763 ms, P99 = 959 ms, Media = 50 ms
 + Tasa de error ≈ 19.66 %
 + Throughput medio ≈ 91.35 RPS (60 169 requests realizadas totales en ~658.6 s)
 + Concurrencia (Little) = L = λ × W = 91.35 × 0.05 s = 4.57 de usuarios promedio.

# Percentiles de tiempo de respuesta
 Percentil	    Tiempo (ms)
 50%	              47
 90%	              524
 95%	              763
 99%	              959

 # Fallos y rendimiento por endpoint:

      Paso               Samples    Avg (ms)    P95 (ms)      Error % 

 User Login               8 679       75          107         **26.88%** 
 Get User Profile         8 653       25          53          **26.86%** 
 Browse Products          8 630       56          101         **0.02%** 
 Get Product Details      8 593       30          53          **0.00%** 
 Get Cart                 8 565       25          53          **26.88%** 
 Create Order             8 542       226         394         **26.86%** 
 Create Payment           8 507       555         973         **30.23%** 

# CARACTERÍSTICAS DE DISTRIBUCIÓN
 + Distribución: P95 y P99 < 1 s; cola larga moderada.
 + Variabilidad: baja a media; mayoría de respuestas < 100 ms.
 + Observación: picos localizados en payments bajo condiciones de error.

# ANÁLISIS DE RENDIMIENTO Y CAPACIDAD

 + Con ~91 RPS y P95 < 1 s, la velocidad es buena.
 + El limitante actual es la fiabilidad (≈20% errores), no la latencia ni la capacidad.
 + Públicos (browse/details): casi sin errores; autenticados (login/profile/cart/order/payment): concentran los fallos.

# TENDENCIAS DE RENDIMIENTO

 + RPS y P95 estables durante la ventana.
 + Los errores se concentran en momentos de autenticación (inicio/iteraciones nuevas).

# APLICACIÓN MÉTODO USE

 + Utilización: No medida (sin métricas de host).
 + Saturación: No evidente desde el cliente.
 + Errores: Altos en la capa de autenticación y flujos dependientes.

# APLICACIÓN MÉTODO RED

 + Rate vs Errors: Correlación clara con eventos de login (401/429).
 + Rate vs Duration (P95): Estable, no hay degradación generada por la carga.
 + Errors vs P95: Sin relación fuerte, los errores no vienen por tener latencia alta.


# Capacidad observada y objetivo

 + Capacidad actual: 91 RPS con P95 < 1s.
 + Limitantes: Poca fiabilidad, por el 19.66% de errores. Antes de escalar los RPS, sería recomendable bajar los errores.

# ANÁLISIS DE CUELLOS DE BOTELLA

* Hipótesis principales: 

 + Propagación de sesión/token inconsistente (header Authorization fuera del bloque post-login).
 + Exceso de logins (login por iteración) --> rate limit en Auth (401/429).
 + Reintentos simultáneos en orders/payments amplificando fallos.

* Acciones recomendadas (mínimas y directas):

 + Login una sola vez por hilo (Once Only Controller).
 + Header Manager post-login: Authorization: Bearer ${authToken} + Content-Type: application/json.
 + HTTP Cookie Manager en el Thread Group.
 + Ramp-up ≥ 300 s; si hay login por iteración, limitar a 80–90/min con Constant Throughput Timer.
 + Backoff en 401/429 y Timeouts 5–10 s; asserts de éxito por 2xx.