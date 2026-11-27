# Seguridad Informática

## Datos del estudiante
* **Nombre y apellido:** Valentin Schoenfel
* **Curso:** 5A turno mañana
* **Materia:** Desarrollo De Soluciones
## Parte A. Investigación
1. **¿Qué es la seguridad informática y cuál es su importancia?**  
   La seguridad informática es el conjunto de herramientas, procedimientos y hábitos destinados a proteger los dispositivos, redes y datos digitales frente a robos, daños o accesos no autorizados. Su importancia radica en que resguarda nuestra privacidad, garantiza el correcto funcionamiento de los sistemas y evita pérdidas económicas o de información valiosa.

2. **¿Qué significan los principios de confidencialidad, integridad y disponibilidad?**  
   Son los tres pilares básicos de la protección de datos (conocidos como tríada CIA). La **confidencialidad** asegura que solo las personas autorizadas puedan ver la información; la **integridad** garantiza que los datos no sean alterados ni eliminados sin permiso; y la **disponibilidad** asegura que los sistemas e información estén accesibles siempre que los usuarios autorizados los necesiten.

3. **¿Cuál es la diferencia entre virus, malware y ransomware?**  
   El **malware** es el término general que engloba a cualquier software diseñado con fines maliciosos. Dentro de esta categoría, un **virus** es un programa específico que infecta archivos y se reproduce para dañar el sistema, mientras que el **ransomware** es un tipo de malware que cifra o bloquea los archivos de la víctima y exige el pago de un rescate para liberarlos.

4. **¿Qué es el phishing? ¿Cómo podemos reconocerlo?**  
   El phishing es una técnica de estafa digital en la que los atacantes se hacen pasar por entidades legítimas (bancos, redes sociales, empresas) mediante correos o mensajes para robar contraseñas y datos personales. Podemos reconocerlo prestando atención a remitentes sospechosos, errores de ortografía, enlaces con direcciones web falsas y mensajes que generan un falso sentido de urgencia.

5. **¿Qué es la ingeniería social?**  
   Es la manipulación psicológica de las personas para engañarlas y lograr que revelen información confidencial o realicen acciones que comprometan su seguridad. En lugar de atacar fallas técnicas de una computadora, aprovecha la confianza, el miedo o la distracción del usuario.

6. **¿Qué características debe tener una contraseña segura?**  
   Una contraseña segura debe ser larga (preferentemente de 14 caracteres o más) y combinar letras mayúsculas, minúsculas, números y símbolos. Además, debe ser única para cada servicio, no incluir datos personales fáciles de adivinar (como fechas o nombres) y complementarse siempre que sea posible con la autenticación en dos factores.

7. **¿Qué diferencia existe entre un hacker White Hat y un Black Hat?**  
   La diferencia principal está en la autorización y la intención detrás de sus acciones. Un hacker **White Hat** (sombrero blanco) trabaja de manera ética y con permiso para encontrar vulnerabilidades y fortalecer la seguridad de los sistemas, mientras que un **Black Hat** (sombrero negro) explota esas fallas sin autorización para robar información, dañar sistemas u obtener beneficios ilegales.

8. **¿Por qué es importante realizar copias de seguridad?**  
   Realizar copias de seguridad (backups) periódicas en un lugar seguro permite recuperar archivos importantes ante fallos técnicos, extravío de dispositivos, borrados accidentales o ataques como el ransomware. Garantiza que la información no se pierda de forma definitiva ante cualquier imprevisto.
## Parte B. Análisis de situaciones
### Situación 1: El correo sospechoso
* **a. ¿Qué amenaza informática podría estar presente?**  
  Está presente un ataque de **phishing** (apoyado en ingeniería social al generar miedo con el cierre inminente de la cuenta).
* **b. ¿Qué debería hacer el estudiante?**  
  No hacer clic en el enlace ni responder el correo. Debe verificar la dirección real del remitente, marcar el mensaje como correo no deseado (spam) y, si tiene dudas, ingresar a su cuenta de Google directamente desde el navegador oficial para revisar el estado de seguridad.
* **c. ¿Qué podría suceder si ingresa sus datos?**  
  Los atacantes obtendrían su contraseña y tomarían el control de su cuenta de Google, lo que les permitiría acceder a sus correos privados, archivos en la nube, fotos y otras cuentas vinculadas.
### Situación 2: La contraseña compartida
* **a. ¿Qué errores de seguridad está cometiendo?**  
  Comete dos errores graves: reutilizar la misma contraseña en múltiples servicios y compartir sus credenciales privadas con otra persona.
* **b. ¿Qué consecuencias podría tener?**  
  Si uno de esos servicios sufre una filtración de datos o si su compañero divulga la clave (intencionalmente o por descuido), cualquier persona podría acceder a todas sus cuentas, suplantar su identidad, robar información privada o alterar sus tareas escolares.
* **c. ¿Qué medidas debería implementar?**  
  Debe cambiar inmediatamente todas las contraseñas por claves diferentes, largas y complejas para cada plataforma, dejar de compartirlas y activar la verificación en dos pasos (2FA) en todas sus cuentas.
### Situación 3: Archivos bloqueados
* **a. ¿Qué tipo de amenaza podría ser?**  
  Se trata de un ataque de **ransomware**.
* **b. ¿Qué daños podría provocar?**  
  Provoca la pérdida de acceso a documentos escolares y administrativos importantes, la interrupción de las actividades educativas y el riesgo de que el malware se propague a otras computadoras conectadas a la misma red escolar.
* **c. ¿Qué medidas permitirían prevenir esta situación?**  
  Mantener copias de seguridad periódicas desconectadas de la red principal, contar con antivirus y sistemas operativos actualizados, evitar descargar archivos de origen dudoso y limitar los permisos de administrador en las computadoras de uso compartido.
## Parte C. Caso práctico: Seguridad en una escuela
### 1 y 2. Cinco riesgos institucionales y sus medidas preventivas
| # | Riesgo identificado | Medida preventiva propuesta |
| :--- | :--- | :--- |
| **1** | **Acceso no autorizado a la red Wi-Fi institucional** por personas externas o uso indebido de ancho de banda. | Configurar la red con cifrado seguro (WPA2/WPA3), cambiar la contraseña periódicamente y separar la red administrativa de la red de estudiantes. |
| **2** | **Infección por malware o ransomware** mediante memorias USB infectadas o descargas no seguras en las computadoras compartidas. | Instalar antivirus actualizados, mantener al día el sistema operativo y restringir los permisos de instalación de programas para usuarios estándar. |
| **3** | **Robo de cuentas en la plataforma educativa** por el uso de contraseñas débiles o sesiones dejadas abiertas en equipos compartidos. | Exigir contraseñas robustas, habilitar la verificación en dos pasos para docentes y configurar el cierre automático de sesión tras unos minutos de inactividad. |
| **4** | **Filtración o modificación indebida de notas y legajos** en los archivos administrativos. | Aplicar controles de acceso por roles para que solo el personal autorizado pueda ver o editar documentos sensibles y realizar backups periódicos cifrados. |
| **5** | **Ataques de phishing dirigidos a docentes y personal** para obtener credenciales de administración. | Realizar capacitaciones periódicas sobre ciberseguridad para el personal y activar filtros antispam en los correos institucionales. |
### 3. Protección de la información personal de los estudiantes
Para resguardar los datos personales (nombres, DNI, domicilios, contactos de emergencia y calificaciones), implementaría el principio de **mínimo privilegio**, asegurando que cada docente o administrativo acceda únicamente a la información necesaria para su función. Además, almacenaría las bases de datos en servidores o plataformas con cifrado, realizaría copias de seguridad periódicas en entornos protegidos y evitaría publicar listados con datos sensibles en carteleras públicas o sitios web abiertos.
### 4. Cinco reglas de seguridad informática para toda la institución
1. **Cerrar siempre la sesión** en todas las cuentas y plataformas antes de abandonar una computadora compartida.
2. **No compartir contraseñas** ni prestar usuarios personales a compañeros, docentes o terceros.
3. **No descargar ni ejecutar archivos** desconocidos, ni conectar dispositivos USB sin analizarlos previamente con el antivirus.
4. **Respetar la privacidad ajena**, evitando revisar archivos, carpetas o sesiones abiertas de otros usuarios.
5. **Reportar de inmediato** cualquier correo sospechoso, falla técnica o comportamiento extraño en los equipos al área informática de la escuela.
## Parte D. Producción propia
### Campaña de concientización
#  Navegar seguros también depende de nosotros
> *"Un clic pensado hoy protege tu identidad mañana."*
#### Cinco recomendaciones para navegar de forma segura
1. **Crea contraseñas únicas y robustas:** Usa combinaciones largas de letras, números y símbolos distintas para cada cuenta.
2. **Activa la verificación en dos pasos (2FA):** Añade una capa extra de protección para que nadie entre a tus perfiles aunque descubra tu clave.
3. **Desconfía de los mensajes urgentes o premios fáciles:** Verifica siempre el remitente y la dirección web antes de hacer clic o ingresar datos.
4. **Cuida lo que publicas en redes sociales:** Configura la privacidad de tus perfiles y evita compartir información sensible como tu dirección o rutinas.
5. **Mantén tus dispositivos actualizados:** Instala las actualizaciones de sistema y aplicaciones para corregir fallas de seguridad.
####  Alerta de amenaza Cuidado con el Phishing
Los estafadores digitales suelen enviar mensajes falsos imitando a tu banco, red social o plataforma escolar para pedirte que "verifiques tu cuenta" urgentemente. **Recuerda:** ninguna entidad legítima te pedirá tu contraseña por correo o mensaje. Ante la duda, nunca hagas clic en el enlace; ingresa directamente desde la página oficial.
####  Reflexión final
La tecnología nos brinda herramientas increíbles para aprender, comunicarnos y crear, pero también nos expone a riesgos constantes. Ningún antivirus ni sistema de seguridad es infalible si quienes usamos los dispositivos no actuamos con responsabilidad. Proteger nuestros datos y respetar la privacidad de los demás es un compromiso diario: la mejor barrera de defensa empieza por un usuario informado y atento.# Ultima-nota-desarrollo-valentin-schoenfel
