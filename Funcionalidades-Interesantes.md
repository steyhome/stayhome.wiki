# 1. Sistema de mensajes (chat) entre usuarios

El sistema de chat permite que un cliente se comunique directamente con el propietario de una propiedad, pero solo si tiene una reserva aprobada o una compra completada. Esto garantiza que el canal de comunicación sea exclusivo para transacciones reales.
Cómo funciona:

* El cliente hace clic en "Contact Owner" desde el detalle de la propiedad.
* Se crea o recupera una conversación única entre comprador y propietario.
* Los mensajes se marcan como leídos automáticamente al abrir la conversación.
* El inbox muestra todas las conversaciones con el conteo de mensajes no leídos.

Archivo | Línea | Descripción
-- | -- | --
comunication/models.py | 1 | Modelos Conversation y Message con QuerySets personalizados
comunication/models.py | 6 | ConversationQuerySet.for_user() — filtra conversaciones por participante
comunication/models.py | 40 | Conversation.is_participant() — verifica si un usuario pertenece a la conversación
comunication/views.py | 23 | start_conversation() — crea o recupera una conversación con validación de acceso
comunication/views.py | 55 | Validación de booking aprobado o compra completada antes de permitir el chat
comunication/views.py | 75 | Conversation.objects.get_or_create() — evita conversaciones duplicadas
comunication/views.py | 86 | inbox() — lista conversaciones con último mensaje y conteo de no leídos
comunication/views.py | 116 | conversation_detail() — marca mensajes como leídos al abrir la conversación
comunication/views.py | 193 | send_message() — crea un mensaje y actualiza updated_at de la conversación


# 2. Calendario de disponibilidad

El calendario permite al propietario bloquear fechas específicas en su propiedad. Los clientes ven el calendario con días disponibles en verde y bloqueados/reservados en rojo, y solo pueden seleccionar rangos de fechas válidos.
Cómo funciona:

* El propietario accede a "Edit calendar" desde su dashboard y selecciona las fechas a bloquear con Flatpickr.
* Las fechas bloqueadas se guardan en el modelo Availability como registros individuales.
* Al ver el detalle de la propiedad, el sistema genera un JSON con las fechas bloqueadas y reservadas.
* Flatpickr colorea los días en tiempo real: verde (disponible), rojo (bloqueado o reservado), gris (pasado).
* Al seleccionar un rango, los valores check_in y check_out se envían al backend como inputs hidden.


Archivo | Línea | Descripción
-- | -- | --
properties/views.py | 108 | edit_calendar() — vista que valida acceso del owner y actualiza el calendario
properties/views.py | 119 | PropertyService.update_availability_calendar() — guarda las fechas bloqueadas
properties/views.py | 124 | PropertyService.get_blocked_dates_json() — genera el JSON de fechas para Flatpickr
templates/properties/detail.html | 148 | Inicialización de Flatpickr con disable basado en blockedDates y reservedDates
templates/properties/detail.html | 160 | onDayCreate — colorea cada día según su disponibilidad
templates/properties/detail.html | 174 | onChange — captura el rango seleccionado y lo asigna a check_in y check_out

# 3. Internacionalización (i18n) — Inglés y Español

La aplicación soporta dos idiomas (inglés y español) con un selector en el navbar. Todos los textos visibles en los templates están marcados con {% trans %} o {% blocktrans %} y las traducciones están compiladas en archivos .po y .mo.
Cómo funciona:

* LocaleMiddleware detecta el idioma preferido del usuario y lo aplica a cada request.
* i18n_patterns en urls.py prefija las rutas con el código de idioma cuando es necesario.
* El selector de idioma en el navbar usa el endpoint set_language de Django para cambiar el idioma y redirigir a la misma página.
* Los textos con variables usan {% blocktrans with var=value %} para interpolar correctamente.
* Los archivos de traducción viven en locale/es/LC_MESSAGES/django.po y se compilan con compilemessages.

Archivo| Linea | Descripcíon
-- | -- | --
stayhome/settings.py | 8 | LANGUAGES — define inglés y español como idiomas disponibles
stayhome/settings.py | 11 | LOCALE_PATHS — indica dónde buscar los archivos de traducción
stayhome/settings.py | 22 | LocaleMiddleware — middleware que detecta y aplica el idioma por request
stayhome/urls.py | 1 | i18n_patterns — envuelve las rutas para soportar prefijos de idioma
stayhome/urls.py | 5 | path('i18n/', include('django.conf.urls.i18n')) — endpoint para cambiar idioma
templates/base.html | 168 | Selector de idioma con {% get_current_language %} y {% get_available_languages %}
locale/es/LC_MESSAGES/django.po | 1 | Archivo con todos los textos traducidos al español


# 4. Sistema de login con roles (Owner / Client)
El sistema de autenticación usa email como identificador único en lugar de username. Al registrarse, el usuario elige si quiere ser propietario (owner) o cliente, y se le asigna un perfil correspondiente. Las vistas y el navbar se adaptan dinámicamente según el rol.
Cómo funciona:

* El modelo User extiende AbstractUser eliminando username y usando email como campo de identificación.
* El mixin RoleCheckerMixin agrega las propiedades is_owner, is_client y role al modelo.
* Al registrarse, se crea un perfil Client u Owner vinculado al usuario.
* El dashboard en board() muestra contenido diferente según el rol detectado.
* En los templates, request.user.is_owner y request.user.is_client controlan qué elementos se muestran.

Archivo | Línea | Descripción
-- | -- | --
users/models.py | 1 | UsuarioManager — manager personalizado que usa email en lugar de username
users/models.py | 16 | RoleCheckerMixin — propiedades is_owner, is_client y role
users/models.py | 32 | User — modelo personalizado con USERNAME_FIELD = "email"
users/models.py | 47 | Client y Owner — perfiles vinculados al usuario con OneToOneField
users/views.py | 14 | login_view() — autenticación con AuthenticationForm y redirección por rol
users/views.py | 21 | register_view() — registro con asignación de rol Client u Owner
users/views.py | 34 | board() — dashboard que muestra propiedades si el usuario es owner




