### 1. Inicio

Bienvenido a la Wiki oficial de DEPOV 2, el sistema de alertas de emergencia desarrollado para mejorar la seguridad ciudadana en Medellín.
Aquí encontrarás información técnica, guías de usuario, instalación y mucho más.

### 2. Clonar el Proyecto

```bash
git clone https://github.com/TsantiG/Depov.git
cd Depov
 ````

### Instalación Web
- npm install
- npm run build

## Base de Datos
- Abrir PhpMyAdmin o MySQL.

- Crear la base de datos: emergency_alert_system2.

- Importar el archivo emergency_alert_system2.sql.

> [!WARNING]
>⚠️ Configura tus credenciales en lib/db.ts si son diferentes.


## Aplicación Móvil
- Abre android/ en Android Studio.

-Verifica que el archivo RetrofitClient.kt tenga tu IP local (ipconfig en terminal).

```bash
private const val BASE_URL = "http://192.168.1.X:3000/api/"
 ````

- Conecta un dispositivo o inicia un emulador y ejecuta el proyecto.

## Ejecuta el backend:
```bash
npm run dev

Abre en navegador: http://localhost:3000
 ````
---

### Usuarios de Prueba.<br/>
Rol          | Email           | Contraseña <br/>
Usuario | juan@example.com | password123  <br/>
Administrador | admin@example.com | admin123 <br/>
Policía | policia@example.com | policia123 <br/>

---

## 🛠️ Instalación y Ejecución en Entorno Local


### 1. Requisitos

- Node.js 18.18.0 o superior
- MySQL 8.0 o superior (XAMPP/WAMP)
- Android Studio (emulador o dispositivo físico)
- Git, Visual Studio Code

---

> [!NOTE]
> [[Depov- manual de usuario |https://drive.google.com/file/d/1xwpx-CkhcLKfRG-fZajqDa_7m-NS7VnK/view?usp=drive_link]] <br/>
> [[Depov- manual tecnico |https://drive.google.com/file/d/1Q6ecNZQ24-hNlJx6WTBoyh7dl2mvrc-N/view?usp=drive_link]] <br/>
> [[Depov- Presentación y diagramas |https://drive.google.com/file/d/138193i71aYEfeW6KVE47P_4-FHK21jN5/view?usp=drive_link]] <br/>
> [[Depov- Detalles |https://drive.google.com/file/d/1x97b-uu1xgjm10C6eSMOayfN3wdAkrib/view?usp=drive_link]] <br/>

### Posibles errores y soluciones.

1. Error de conexión con la API

Síntoma: La app móvil no puede obtener datos del servidor o enviar alertas.
Solución: <br/>
● Verifica que la API esté corriendo con npm run dev. <br/>
● Asegúrate de que la URL del servidor en RetrofitClient.kt tenga la IP
correcta de tu equipo.  <br/>
● Comprueba que el dispositivo (emulador o celular) esté en la misma red loca <br/>
2. Problemas con permiso de ubicación. <br/>
Síntoma: La app falla al acceder a la ubicación. <br/>
Solución:
● Para ubicación, asegúrate de que el GPS esté activado. <br/>
3. Timeout o lentitud al conectarse. <br/>

Síntoma: La app muestra errores de tiempo de espera. <br/>
Solución: <br/>
● Verifica la conexión a Internet del dispositivo. <br/>
● Aumenta el tiempo de espera (timeout) en la configuración de Retrofit si es
necesario. <br/>

4. Versionamiento de sdk. <br/>

Solución. Actualizar el sdk en el gradle a la versión 35. <br/>

