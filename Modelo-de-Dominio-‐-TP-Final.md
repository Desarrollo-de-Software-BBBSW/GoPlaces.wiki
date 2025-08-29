# Modelo de Dominio – TP Final

## 📌 Imagen final del diagrama de clases
URL: https://drive.google.com/file/d/15XI486Q5jfo8jwoWQ0jPL54ESljiSzTe/view?usp=drive_link

---

## 📌 Explicación de cada clase y su estereotipo DDD

### Aggregate Roots
- **Usuario**: agregado principal que identifica a cada persona registrada. Contiene su información básica y las **Preferencias de Notificación**.  
- **Destino**: representa un lugar turístico con datos básicos, coordenadas y fecha de última actualización.  
- **Calificación**: modela la opinión de un usuario sobre un destino (puntaje, comentario, fecha). Se relaciona con **Usuario** y **Destino**.  
- **Estadística**: almacena eventos de uso del sistema (búsquedas, llamadas a APIs, destinos guardados, etc.), que luego permiten generar métricas para el panel administrador.  
- **Notificación**: representa los avisos enviados a los usuarios, con atributos como título, cuerpo, fecha, estado de lectura y canal (app o email).  
- **ListaSeguimiento**: permite a un usuario mantener listas personalizadas de destinos. Cada lista tiene identidad propia y contiene destinos asociados.  

### Entities y Value Objects
- **PreferenciaNotificacion (Value Object)**: define los canales y frecuencia en que un usuario recibe notificaciones.  
- **Coordenadas (Value Object)**: encapsula latitud y longitud de un destino.  
- *(Nota: Si se incluyera más detalle en **ListaSeguimiento**, podrían existir Entities internas para los ítems de la lista, pero no es necesario en el alcance actual.)*  

### Repositorios
Cada agregado raíz cuenta con su repositorio (definido como interfaz en la capa de dominio):  
- `IUsuarioRepository`  
- `IDestinoRepository`  
- `ICalificacionRepository`  
- `IEstadisticaRepository`  
- `INotificacionRepository`  
- `IListaSeguimientoRepository`  

Estos repositorios abstraen la persistencia y evitan acoplar la capa de dominio a la infraestructura.  

### Domain Services
- **CalificacionDomainService**: garantiza la unicidad de calificaciones por usuario y destino, y valida la existencia del destino antes de crear/editar.  
- **NotificacionDomainService**: gestiona la creación y envío de notificaciones, respetando las preferencias de cada usuario.  
- **RecolectorMetricas**: registra eventos de uso (búsquedas, guardados, llamadas a API) en el agregado **Estadística**.  

---

## 📌 Justificación de decisiones de diseño
- Se eligió que **Usuario**, **Destino**, **Notificación**, **ListaSeguimiento**, **Calificación** y **Estadística** sean **Aggregate Roots**, ya que cada uno mantiene consistencia propia y no depende de otro agregado para existir.  
- **PreferenciaNotificacion** y **Coordenadas** se modelaron como **Value Objects**, ya que no requieren identidad y solo representan valores inmutables.  
- La separación en repositorios por agregado mantiene la independencia y favorece el principio de **Single Responsibility**.  
- Los **Domain Services** permiten encapsular reglas de negocio que involucran más de un agregado, manteniendo a las entidades libres de lógica transversal.  

---

## 📌 Relación entre clases y bounded contexts
- El **bounded context de Usuario** se relaciona con **Notificación** y **ListaSeguimiento**, ya que son funcionalidades asociadas directamente al usuario final.  
- El **bounded context de Turismo** incluye **Destino** y **Calificación**, ya que representan la interacción del usuario con los lugares turísticos.  
- El **bounded context Administrativo** incluye **Estadística**, que provee métricas y reportes al panel de administración.  

Estas divisiones permiten mantener el sistema modular y con responsabilidades claramente delimitadas.  

