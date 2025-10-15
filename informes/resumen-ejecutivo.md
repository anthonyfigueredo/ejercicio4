# RESULTADOS DE LA PRUEBA DE PERFORMANCE

# Estado del rendimiento: ROJO 

# Indicadores clave
 + Experiencia: P95 763 ms (objetivo < 1000 ms).
 + Fiabilidad: 19.66 % de errores (objetivo < 1–2 %).
 + Capacidad del sistema: ~91 RPS promedio.

 # Donde están concentrados los fallos.

  + Endpoints Públicos = 0% total en errores.
  + Endpoints de autenticación (login, perfil, carrito, orden y pago) = De 24 a 33% de error, mayoritariamente de 401 y 429.

# Impacto en el negocio
 + La latencia cumple dentro del objetivo, pero la tasa de error es inaceptable y puede impactar conversiones en picos. Lo que genera un alto riesgo.

# Acciones inmediatas
 + Bajar errores < 2 %: login una vez por hilo, propagar Authorization: Bearer<token> y usar Cookie Manager en pasos posteriores.
 + Manejar 401/429: backoff/reintentos y Response Timeout 5–10 s, también validar la expiración del token.
 + Monitoreo: métricas de Auth (éxito, 401/429/min) y tablero por endpoint.

# Requisitos de inversión
 + Infraestructura actual + observabilidad en Auth.
 + Ajustes de autenticación y manejo de errores.

# Calendario
 + Hotfix autenticación: 3–5 días.
 + Estabilidad y optimización: 1–2 semanas.

# Riesgos
 + Mantener este nivel de errores implica fallos intermitentes bajo carga. Priorizar el punto 1 en < 7 días.