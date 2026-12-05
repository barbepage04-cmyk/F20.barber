# F20 Barber Shop

Página web de **F20 Barber Shop** (Cartagena, Colombia): servicios, galería, reservas de turnos en línea y un panel privado para el barbero.

- **Página:** https://barbepage04-cmyk.github.io/F20.barber/
- **Panel del barbero:** https://barbepage04-cmyk.github.io/F20.barber/#barbero
- **Instagram:** [@f20barbershop](https://www.instagram.com/f20barbershop)

## Cómo está hecho

Es una sola página, `index.html`, con el HTML, el CSS y el JavaScript juntos y las imágenes incrustadas. No necesita instalar nada.

- **Hosting:** GitHub Pages (rama `main`, archivo `index.html` en la raíz del repositorio).
- **Base de datos y acceso:** Firebase (Cloud Firestore y Authentication con correo y contraseña).

> El archivo debe llamarse exactamente `index.html`. Si cambia el nombre, la página deja de cargar (error 404).

## Qué puede hacer

**Clientes**
- Ver los servicios y sus precios.
- Reservar un turno para hoy o mañana, eligiendo barbero, servicio y hora.
- Ver en vivo si hay turnos libres.
- Enviar el comprobante del adelanto por WhatsApp con un mensaje ya escrito.

**Barbero (panel privado)**
- Entrar con correo y clave.
- Marcar si está libre u ocupado, o si no hay turnos hoy.
- Ver y quitar reservas.
- **Editar los precios** de los servicios y el valor del adelanto.

## Datos en Firestore

| Colección | Para qué sirve | Quién puede leer | Quién puede escribir |
|---|---|---|---|
| `slots` | Turnos ocupados | Todos | Todos crean, solo el barbero borra |
| `reservas` | Nombre y servicio de cada reserva | Solo el barbero | Todos crean, solo el barbero borra |
| `status` | Estado del día (libre, ocupado, sin turnos) | Todos | Solo el barbero |
| `config` | Precios y adelanto (`config/precios`) | Todos | Solo el barbero |

### Reglas de Firestore

En Firebase: **Firestore → Reglas**. Cambia `CORREO_DEL_BARBERO` por el correo del usuario del barbero y toca **Publicar**.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isBarber() {
      return request.auth != null && request.auth.token.email == 'CORREO_DEL_BARBERO';
    }
    match /slots/{id} {
      allow read: if true;
      allow create: if request.resource.data.keys().hasOnly(['ts']) && request.resource.data.ts is number;
      allow delete: if isBarber();
    }
    match /reservas/{id} {
      allow create: if request.resource.data.keys().hasOnly(['name','serv','ts'])
        && request.resource.data.name is string && request.resource.data.name.size() <= 40;
      allow read, delete: if isBarber();
    }
    match /status/{doc} {
      allow read: if true;
      allow write: if isBarber();
    }
    match /config/{doc} {
      allow read: if true;
      allow write: if isBarber();
    }
  }
}
```

### Configuración de Firebase

1. **Authentication → Método de acceso:** activar *Correo electrónico/contraseña*.
2. **Authentication → Usuarios:** crear el usuario del barbero (el mismo correo de las reglas).
3. **Authentication → Configuración → Dominios autorizados:** agregar `barbepage04-cmyk.github.io`.

## Cómo cambiar cosas

Todo se cambia dentro de `index.html`. Para encontrar una línea, usa buscar (Ctrl+F) con el texto indicado.

| Qué | Dónde | Texto a buscar |
|---|---|---|
| **Precios y adelanto** | Desde el panel del barbero (sección *Precios*). No hace falta tocar el código | — |
| **Horas de los turnos** | Lista `SL` en el script | `var SL=` |
| **Nombres de los barberos** | Lista `BARBERS` en el script | `var BARBERS=` |
| **Número de WhatsApp** | Variable `WA` y el enlace del pie de página | `wa.me` |
| **Instagram** | Botón de ubicación y pie de página | `instagram.com` |
| **Dirección y botón de Maps** | Sección *Ubicación* | `Visítanos` |
| **Horario y descansos** | Sección de reservas y pie de página | `Descansos` |
| **Fotos** | Van incrustadas como `data:image/jpeg;base64,...` | `base64` |

Cada turno dura 40 minutos. La lista de horas usa formato de 24 horas (por ejemplo `'17:20'` es 5:20 p.m.).

## Cómo publicar un cambio

1. En el repositorio, toca **Add file → Upload files**.
2. Sube el nuevo `index.html` (reemplaza al anterior).
3. Toca **Commit changes**.
4. Espera uno o dos minutos y recarga la página.

## Probar que todo funciona

1. Abre la página y haz una reserva de prueba.
2. Entra a `#barbero` con el correo y la clave del barbero.
3. Confirma que la reserva aparece y bórrala desde el panel.
4. Cambia un precio, toca **Guardar precios** y recarga para ver que se mantiene.

## Errores comunes

- **"permission-denied":** las reglas de Firestore no están publicadas o están incompletas.
- **"unauthorized domain":** falta agregar el dominio en *Authentication → Configuración*.
- **"No se pudo guardar" al cambiar precios:** falta el bloque `/config` en las reglas.
- **La página no carga (404):** el archivo no se llama `index.html`.
- **El código se ve en español en GitHub:** es el traductor del navegador. Apágalo antes de copiar o editar código.

## Seguridad

- No compartas la clave del barbero.
- La clave de Firebase que aparece en el código es pública por diseño. La seguridad la dan las reglas de Firestore, por eso deben estar publicadas.
