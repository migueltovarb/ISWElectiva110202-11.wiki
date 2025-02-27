| ID    || Versión ||
|-------|-|----------|-|
| EC001 |          |
|-------|-|---------|
| Fuente         | Estímulo                     | Artefacto | Ambiente            |
|----------------|-------------------------------|-----------|---------------------|
| Usuario final  | El usuario realiza una solicitud | Sistema   | En operación normal |

| Respuesta                                             | Medida de respuesta             |
|-------------------------------------------------------|--------------------------------|
| El sistema procesa la solicitud y devuelve una respuesta | Tiempo de respuesta ≤ 2 segundos |

---

| ID    | Versión |
|-------|----------|
| EC002 |          |

| Fuente                    | Estímulo                              | Artefacto | Ambiente            |
|---------------------------|----------------------------------------|-----------|---------------------|
| Aumento en el número de usuarios | Se conectan 100 usuarios simultáneamente | Sistema   | En operación normal |

| Respuesta                                          | Medida de respuesta                                                  |
|----------------------------------------------------|---------------------------------------------------------------------|
| El sistema mantiene un rendimiento estable sin degradación | El tiempo de respuesta se mantiene dentro de los 2 segundos y no hay caídas del sistema. |

---

| ID    | Versión |
|-------|----------|
| EC003 |          |

| Fuente        | Estímulo                                  | Artefacto | Ambiente            |
|---------------|--------------------------------------------|-----------|---------------------|
| Usuario final | Realiza una acción que requiere notificación | Sistema   | En operación normal |

| Respuesta                                           | Medida de respuesta             |
|-----------------------------------------------------|--------------------------------|
| El sistema envía el correo electrónico o notificación | Tiempo de envío ≤ 10 segundos   |

---

| ID    | Versión |
|-------|----------|
| EC004 |          |

| Fuente                | Estímulo             | Artefacto | Ambiente            |
|-----------------------|----------------------|-----------|---------------------|
| Usuario no autorizado | Usuario no autorizado | Sistema   | En operación normal |

| Respuesta                                                  | Medida de respuesta             |
|------------------------------------------------------------|--------------------------------|
| El sistema deniega el acceso con un mensaje de error apropiado | Ningún acceso no autorizado permitido |

---

| ID    | Versión |
|-------|----------|
| EC005 |          |

| Fuente           | Estímulo                                   | Artefacto | Ambiente            |
|------------------|---------------------------------------------|-----------|---------------------|
| Usuario / Empresa | Accede a la plataforma desde diferentes dispositivos | Sistema   | En operación normal |

| Respuesta                                       | Medida de respuesta                       |
|-------------------------------------------------|------------------------------------------|
| La interfaz se adapta correctamente a navegadores | Diseño responsive y sin errores de visualización |

---

| ID    | Versión |
|-------|----------|
| EC006 |          |

| Fuente           | Estímulo                        | Artefacto | Ambiente            |
|------------------|----------------------------------|-----------|---------------------|
| Usuario / Empresa | Usa la interfaz por primera vez | Sistema   | En operación normal |

| Respuesta                                  | Medida de respuesta             |
|-------------------------------------------|--------------------------------|
| El usuario entiende cómo usar la plataforma | Tiempo de aprendizaje ≤ 10 minutos |

---

| ID    | Versión |
|-------|----------|
| EC007 |          |

| Fuente | Estímulo                | Artefacto | Ambiente            |
|--------|-------------------------|-----------|---------------------|
| Sistema | Ocurre una falla del servidor | Sistema   | En operación normal |

| Respuesta                                                              | Medida de respuesta                  |
|-----------------------------------------------------------------------|-------------------------------------|
| El sistema se recupera automáticamente y mantiene el tiempo de disponibilidad del 99.9% | Tiempo de inactividad ≤ 8.76 horas al año |

---

| ID    | Versión |
|-------|----------|
| EC008 |          |

| Fuente           | Estímulo                          | Artefacto | Ambiente            |
|------------------|------------------------------------|-----------|---------------------|
| Usuario / Empresa | Descarga un informe en formato PDF | Sistema   | En operación normal |

| Respuesta                                            | Medida de respuesta             |
|------------------------------------------------------|--------------------------------|
| El sistema genera y descarga correctamente el informe en formato PDF | Compatibilidad con herramientas de generación |

---

| ID    | Versión |
|-------|----------|
| EC009 |          |

| Fuente           | Estímulo                                      | Artefacto | Ambiente            |
|------------------|------------------------------------------------|-----------|---------------------|
| Usuario/Empresa | Realiza una acción sensible (inicio de sesión, envío de datos) | Sistema   | En operación normal |

| Respuesta                                                 | Medida de respuesta             |
|-----------------------------------------------------------|--------------------------------|
| La comunicación se realiza de manera segura a través de HTTPS | Certificado HTTPS válido y sin advertencias de seguridad |

---

| ID    | Versión |
|-------|----------|
| EC010 |          |

| Fuente | Estímulo                                   | Artefacto | Ambiente            |
|--------|---------------------------------------------|-----------|---------------------|
| Usuario | Solicita el envío de notificaciones a su correo Gmail | Sistema   | En operación normal |

| Respuesta                                                   | Medida de respuesta             |
|-------------------------------------------------------------|--------------------------------|
| El sistema envía correctamente las notificaciones al correo electrónico sin errores | Compatibilidad con servicios de correo como Gmail |

