# Manual de usuario: CiberEscudo

Para colaboradores y analistas de DS Intelligence. Aquí aprendes a entrar, resolver los retos y entender el escudo, la racha y los puntos. Cada reto toma de 3 a 5 minutos.

> Todo el contenido es de práctica: los correos, archivos y dominios son inventados. Nada de lo que hagas afecta sistemas reales.

## 1. Entrar a la plataforma

Hay dos formas de tener tu cuenta:

- **Te invitaron.** Tu administrador te da tu correo y una contraseña inicial. Entra en la página de acceso (`/login`), escríbelos y pulsa **Entrar**. Al terminar, cambia la contraseña (sección 7).
- **Te registras tú.** Si el registro está abierto, en la página de acceso pulsa **Crea tu cuenta** (`/registro`).

### Crear tu cuenta

1. Escribe tu **nombre completo** y tu **correo corporativo**. Si el administrador definió un dominio, el correo debe terminar en él.
2. Elige tu **departamento**.
3. Escribe tu **contraseña** y repítela. Debe tener **de 8 a 12 caracteres** y no contener tu nombre de usuario (la parte del correo antes de la arroba). Una lista te muestra qué requisitos ya cumples; marca **Mostrar contraseñas** si quieres verla.
4. Si te pidieron un **código de registro**, escríbelo (te lo da tu administrador).
5. Pulsa **Crear cuenta**. Entras directo a tus retos.

Si olvidas tu contraseña, pide a tu administrador que te genere una nueva.

> Las cuentas de administración no entran por aquí: tienen su propio portal.

![Centro de retos](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/hub.png)

## 2. Tu pantalla principal

Arriba siempre ves tu estado:

| Indicador | Qué significa |
| --- | --- |
| **Escudo (5/5)** | Tus vidas. Cada fallo quita una capa. |
| **Racha (días)** | Cuántos días seguidos has practicado. |
| **XP y rango** | Tus puntos y tu nivel actual. |

En **Tus retos** eliges una de las dos rutas:

- **Ruta corporativa:** 15 retos para reconocer phishing y tomar buenas decisiones (correos sospechosos, una memoria USB desconocida, una llamada de falso soporte, claves en el chat, códigos de verificación).
- **Ruta técnica:** 5 retos de análisis forense (orden de la evidencia y una terminal de práctica).

Los retos van en orden. Un candado indica que primero debes resolver el anterior. El reto disponible tiene el botón **Iniciar reto**. A la derecha ves cuántos XP te faltan para el siguiente rango y la clasificación de tu departamento.

## 3. Cómo resolver cada tipo de reto

### Cazador de phishing

Ves un correo simulado y una barra con cuatro banderas: **Remitente suplantado**, **Enlace engañoso**, **Adjunto peligroso** y **Pretexto de urgencia**.

1. Revisa con calma el remitente, el asunto, el texto, los enlaces (el destino real aparece debajo) y los adjuntos.
2. **Arrastra** cada bandera al elemento sospechoso, o pulsa el botón **Marcar: …** que está junto a cada elemento. También puedes hacerlo con el teclado: pulsa espacio sobre la bandera, muévete con las flechas y vuelve a pulsar espacio.
3. Pulsa **Analizar y mitigar correo**.
4. Si crees que el correo es legítimo, pulsa **Es un correo legítimo**.

Para acertar debes marcar **exactamente** las señales que sí tiene el correo: dejar una sin marcar o marcar una de más cuenta como error.

![Cazador de phishing](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/phishing.png)

### Decisión rápida

Lees un escenario corto (por ejemplo, encuentras una memoria USB en el estacionamiento), eliges una opción y pulsas **Responder**.

### Cadena de custodia

Ordena las fuentes de evidencia de la **más volátil a la menos volátil** (memoria RAM, tráfico de red, procesos del sistema y almacenamiento local). Arrastra las tarjetas o usa los botones **Subir** y **Bajar**, y pulsa **Confirmar orden**.

### Terminal forense

Es una terminal de práctica que corre en tu navegador sobre archivos ficticios: **no toca ningún sistema real**. Haz clic en ella y escribe comandos:

| Comando | Para qué sirve |
| --- | --- |
| `help` | Muestra los comandos disponibles |
| `ls` (o `ls -l`) | Lista los archivos del caso |
| `cat ARCHIVO` | Muestra un archivo de texto |
| `grep PATRÓN ARCHIVO` | Busca líneas (admite `-i`, `-n` y `-E`) |
| `sha256sum ARCHIVO` | Calcula la huella SHA-256 de un archivo |
| `whois DOMINIO` | Consulta los datos de un dominio ficticio |
| `clear` | Limpia la pantalla |

Lee **El caso** y **Tu objetivo**, investiga con los comandos y elige tu **veredicto** (por ejemplo, **Compromiso confirmado** o **Falso positivo**). Pulsa **Emitir veredicto**. Para salir de la terminal con el teclado, usa la tecla Tab.

![Terminal forense](https://raw.githubusercontent.com/Thezone1606/ciberescudo/main/docs/screenshots/terminal.png)

## 4. Después de contestar

Después de cada intento ves **¡Correcto!** o **Aún no**, con una explicación de por qué la respuesta correcta lo es. Lee la explicación: es lo que más enseña. Luego puedes:

- **Siguiente reto**, si acertaste.
- **Intentar de nuevo**, si fallaste.
- **Volver a los retos**.

## 5. Escudo, racha y puntos

**Escudo.** Empiezas con 5 capas (100 %). Cada fallo resta una capa (20 %). Si llegas a 0 %, aparece un aviso con un repaso breve y debes esperar **2 minutos** antes de intentar de nuevo. Pasada la espera, tu escudo vuelve a 100 %.

**Racha.** Sube un día cada vez que resuelves un reto en un día distinto y consecutivo. Se cuenta por día calendario en hora de la Ciudad de México. Si te saltas un día, vuelve a 1.

**XP.** Ganas puntos solo la primera vez que resuelves cada reto (repetirlo para practicar no suma):

| Dificultad | XP base |
| --- | --- |
| Básico | 10 |
| Intermedio | 25 |
| Avanzado | 50 |

Con una racha de **7 días o más**, tus XP se multiplican por **1.2**, y con **30 días o más**, por **1.5**.

**Rangos** (los umbrales pueden ajustarse):

| Rango | XP necesarios |
| --- | --- |
| Recluta | 0 |
| Centinela | 50 |
| Defensor | 150 |
| Especialista SOC | 300 |
| Guardián Forense | 450 |

## 6. Clasificación

En **Clasificación** ves cómo van los departamentos, ordenados por el XP promedio de cada área. Se compite como equipo: nunca se muestran personas.

## 7. Tu cuenta

Pulsa el círculo con tus iniciales (arriba a la derecha):

- **Cambiar contraseña:** escribe la actual y la nueva (de 8 a 12 caracteres, distinta de la actual y sin tu nombre de usuario). Al cambiarla se cierran todas tus sesiones y vuelves a entrar con la nueva.
- **Cerrar sesión.**

## 8. Si participas en el piloto

Durante el piloto verás avisos en la pantalla principal:

1. **Diagnóstico inicial.** Son 8 correos que marcas como sospechosos o legítimos. **No verás si acertaste**, no suman puntos y no se puede volver a un correo ya contestado. Hasta terminarlo no puedes practicar los retos. Responde con tu criterio de hoy, sin buscar ayuda: sirve para medir cuánto mejoras.
2. **Práctica.** Resuelves los retos con normalidad.
3. **Evaluación final.** Contestas de nuevo el diagnóstico.
4. **Cuestionario de usabilidad.** Son 10 afirmaciones que calificas de 1 (totalmente en desacuerdo) a 5 (totalmente de acuerdo). Toma unos 3 minutos y se analiza en conjunto.

## 9. Preguntas frecuentes

**No puedo entrar.** Revisa el correo y la contraseña (distingue mayúsculas). Tras varios intentos fallidos debes esperar un minuto. Si tu cuenta fue desactivada, habla con tu administrador.

**Estoy en pausa de 2 minutos.** Se acabó tu escudo. Lee la explicación y espera; tu escudo se restaura solo.

**Un reto aparece con candado.** Resuelve primero el anterior.

**Marqué algo por error en el correo.** Pulsa de nuevo el elemento o el botón **Marcar** para quitar la bandera antes de analizar.

**¿Quién ve mi avance?** El administrador puede ver tu avance en los retos. La clasificación y los reportes del piloto son solo por grupo.

**La página dice que no tengo acceso.** Las cuentas de administración entran por su propio portal y las de usuario por la página de acceso.
