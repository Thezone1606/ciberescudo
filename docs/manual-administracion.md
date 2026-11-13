# Manual de administración: CiberEscudo

Para el equipo de seguridad (SecOps) de DS Intelligence. Explica cómo gestionar los retos, las personas usuarias y el piloto desde el portal de administración.

## 1. Entrar al portal

Las cuentas de administración tienen su **propia entrada**: `https://SERVIDOR/admin/login`. No entran por la página de usuarios, ni las cuentas de usuario por esta.

1. Escribe tu correo de administración y tu contraseña.
2. Pulsa **Entrar a administración**.

El portal no muestra escudo, racha ni XP: son del jugador. Arriba están las pestañas **Panel**, **Retos**, **Usuarios** y **Piloto**. El círculo con tus iniciales abre **Cambiar contraseña** y **Cerrar sesión**.

> La contraseña debe tener de 8 a 12 caracteres, distinta de la actual y sin tu nombre de usuario. Al cambiarla se cierran todas tus sesiones.

El primer administrador se crea con el script de la sección 8 del [manual técnico](manual-tecnico.md).

## 2. Panel: indicadores y mapa de calor

![Panel de administración](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/admin-panel.png)

Filtros: **Periodo**, **Departamento**, **Ruta** y **Categoría**.

| Indicador | Qué mide |
| --- | --- |
| Adopción semanal | Colaboradores que resolvieron al menos un reto en 7 días. |
| Racha vigente de 7 días o más | Colaboradores con constancia diaria. |
| Tiempo medio de detección | Promedio de segundos hasta resolver bien un correo de phishing. |
| Tasa de fallo | Porcentaje de intentos fallidos y escudo promedio. |

**Mapa de calor** (departamento por categoría): muestra dónde falla más el personal.

| Color | Tasa de fallo |
| --- | --- |
| Verde | menos de 10 % |
| Amarillo | de 10 % a 25 % |
| Rojo | más de 25 % |

Las celdas con **menos de 5 intentos** no muestran porcentaje, para no señalar a personas con muy pocos datos. Con **Exportar CSV** o **Exportar JSON** descargas los datos del filtro actual; son siempre colectivos.

## 3. Retos

La pestaña **Retos** lista todos los retos con su ruta, tipo, categoría, dificultad, XP, intentos y tasa de fallo, y permite filtrar por ruta y estado.

- **Nuevo reto:** elige el tipo y llena el formulario.
- **Editar:** abre el reto con sus datos.
- **Retirar / Reactivar:** un reto retirado deja de aparecer a los jugadores, pero conserva su historial. No se borran retos con intentos.

### Datos generales de todo reto

| Campo | Descripción |
| --- | --- |
| Título | Nombre del reto. |
| Categoría | Typosquatting, enlaces ocultos, adjuntos peligrosos, ingeniería social, manipulación de credenciales o preservación forense. |
| Dificultad | Básico, intermedio o avanzado. |
| XP | Si lo dejas vacío se usa el de la dificultad (10, 25 o 50). |
| Posición en la ruta | Si lo dejas vacío queda al final. |
| Explicación para el jugador | Se muestra tras cada intento: por qué la respuesta correcta lo es. Escríbela bien: es lo que enseña. |
| Reto del diagnóstico del piloto | Solo para correos de phishing y decisión rápida (ver sección 5). |

### Tipos de reto

- **Correo de phishing:** remitente, destinatario, asunto, fecha, cuerpo (texto y enlaces con destino real), adjuntos, los indicadores que sí tiene y si es legítimo.
- **Decisión rápida:** escenario, pregunta, opciones y cuál es la correcta.
- **Cadena de custodia:** escenario y el orden correcto de las tarjetas.
- **Terminal forense:** anfitrión, directorio, escenario, objetivo, archivos (texto o binarios con su SHA-256), registros `whois` y el veredicto correcto.

El servidor valida los datos y te muestra los errores junto a cada campo. **Todo contenido debe ser sintético:** no escribas correos, registros, direcciones ni datos reales de la empresa o de clientes.

## 4. Usuarios

![Usuarios](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/admin-usuarios.png)

La pestaña **Usuarios** tiene dos listas:

- **Existentes:** quienes ya iniciaron sesión, con su avance (retos resueltos por ruta, XP y racha, intentos y aciertos, último intento y último acceso, y estado del piloto si está activo).
- **Invitados:** cuentas creadas que todavía no han entrado.

Quienes se registran solos entran directo a **Existentes**. Puedes filtrar por departamento y buscar por nombre o correo.

### Invitar personas

Pulsa **Invitar** y elige:

- **Una persona:** nombre, correo, departamento y rol (colaborador o analista).
- **Varias a la vez:** una persona por línea con el formato `nombre, correo, departamento, rol` (el rol es opcional; máximo 200 personas). Ejemplo: `Ana Pérez, ana.perez@dsintelligence.com, Finanzas, COLABORADOR`.

Si cualquier línea tiene un error, se indica cuál y **no se crea ninguna cuenta**. Si una cuenta ya existía, no se modifica.

Al crear las cuentas, la plataforma muestra **una sola vez** la contraseña inicial de cada persona. Puedes copiarlas o descargar un CSV. Entrégalas por un canal seguro y bórralas después. No se envía ningún correo.

### Editar una cuenta

Con **Editar** en la tarjeta de la persona puedes cambiar nombre, departamento y rol, y activar o desactivar la cuenta:

- **Desactivar** cierra sus sesiones y le impide entrar; su avance se conserva. Puedes reactivarla.
- **Restablecer contraseña** genera una nueva (se muestra una sola vez), cierra sus sesiones y la cuenta vuelve a figurar como invitada hasta que entre.
- No puedes desactivarte ni quitarte el rol de administrador a ti mismo.
- Desde aquí no se crean administradores; se hace con el script del manual técnico.

### Registro propio de las personas

Las personas pueden crear su cuenta en `/registro` si el registro está abierto. Se configura con dos variables (ver el manual técnico):

- `SIGNUP_ALLOWED_DOMAINS`: dominios de correo permitidos. `*` acepta cualquiera (útil para pruebas con correos ficticios). **Vacío cierra el registro.**
- `SIGNUP_CODE`: código opcional que debe escribir quien se registra.

Quien se registra siempre es colaborador. Como la plataforma no envía correos, **no se verifica que el correo sea de la persona**: en producción limita el dominio y usa el código.

## 5. Piloto

![Piloto](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/admin-piloto.png)

El piloto mide cuánto mejora la detección de phishing con la práctica. Se maneja en **Piloto**.

### Antes de empezar

1. Da de alta a los participantes (de 10 a 20) con **Invitar** o con el archivo CSV (manual técnico, sección 8).
2. Verifica que existan retos de diagnóstico activos. Vienen 8 correos (6 maliciosos y 2 legítimos), marcados como **Diagnóstico**; son distintos de los de práctica.
3. Avisa a los participantes que el administrador puede ver su avance.

### Fases

Se cambian en orden con la confirmación de la pantalla:

| Fase | Qué pasa |
| --- | --- |
| Apagado | No hay piloto; la plataforma funciona normal. |
| Diagnóstico inicial | Cada persona contesta los 8 correos sin ver si acertó. **La práctica queda bloqueada hasta terminarlo.** |
| Práctica | Las personas practican los retos y acumulan rachas. |
| Evaluación final | Se contesta de nuevo el diagnóstico y el cuestionario de usabilidad (SUS). |
| Cerrado | El diagnóstico deja de aceptar respuestas; el SUS sigue abierto. |

Los intentos del diagnóstico no dan XP ni cambian el escudo o la racha, y no cuentan en el panel de práctica.

### Avance y resultados

La sección **Avance** muestra cuántas personas completaron el diagnóstico inicial, el final y el cuestionario. **Resultados** muestra, solo con quienes hicieron los dos diagnósticos:

| Indicador | Cómo se calcula |
| --- | --- |
| Detección de phishing | Aciertos en los correos maliciosos; se compara inicial contra final. |
| Falsos positivos | Errores en los correos legítimos. |
| Tiempo medio de detección | Segundos promedio hasta resolver bien un correo malicioso. |
| Variación porcentual | (final − inicial) / inicial × 100; sin dato si la base es 0. |
| Adherencia | Personas con 4 o más días consecutivos de práctica. |
| SUS | Promedio de 0 a 100 del cuestionario; la meta es mayor a 80. |

Exporta con **Exportar CSV** o **Exportar JSON**. Los reportes son siempre agregados, sin personas.

**Cómo leer las cifras.** El diagnóstico inicial y el final usan los mismos correos, así que parte de la mejora puede deberse a recordarlos. Con pocos participantes interpreta las variaciones con cautela, y con menos de 10 respuestas el SUS es orientativo.

## 6. Buenas prácticas de seguridad

- Usa tu cuenta de administración solo para administrar; para ver la experiencia de usuario entra con una cuenta de colaborador.
- Desactiva las cuentas de quien deja la empresa.
- No compartas contraseñas iniciales por chat abierto; bórralas tras entregarlas.
- Mantén el registro propio cerrado o limitado al dominio corporativo con código.
- Toda la información de los retos debe seguir siendo sintética.

## 7. Problemas frecuentes

| Problema | Qué hacer |
| --- | --- |
| Una persona no puede entrar | Revisa que la cuenta esté activa; restablece su contraseña si hace falta. Tras varios intentos fallidos debe esperar un minuto. |
| «No tiene acceso a administración» | La cuenta no es de administración. Debe entrar por la página de usuarios. |
| No puedo pasar a Diagnóstico inicial | Debe haber retos de diagnóstico activos. |
| No aparece el botón de registro | El registro está cerrado (`SIGNUP_ALLOWED_DOMAINS` vacío). |
| Un reto no deja guardarse | Revisa los errores marcados junto a cada campo. |
