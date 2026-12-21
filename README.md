# Horáculo · Mockup de los cuatro roles · versión verde

Prototipo navegable de Horáculo con la **identidad verde (guía versión D)**. Mismas pantallas, mismos textos y mismos roles que la versión violeta: **sólo cambian el isotipo y la paleta**.

HTML, CSS y JS planos. Sin build, sin dependencias, sin backend. Material de diseño para implementación, no código de producción.

## Correr

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000`. Con servidor, no con `file://`.

Entra con **cualquier correo y cualquier contraseña**. Caes en Colaborador; desde ahí se cambia de rol con el avatar de abajo a la izquierda.

También se entra directo a cualquier rol: `/billing/`, `/administracion/`, `/supervision/`, `/colaborador/`.

## Estructura

```
index.html            Pantalla de acceso. Es la puerta del repo.
acceso.css
acceso.js

assets/app.css        Sistema compartido: tokens de marca, barra lateral,
                      cards, tablas, modales, controles, gráficas
assets/core.js        Núcleo: navegación, motor de modales, avisos,
                      cambio de rol
assets/img/

billing/              index.html + billing.js + billing.css
administracion/       index.html + administracion.js + administracion.css
supervision/          index.html + supervision.js + supervision.css
colaborador/          index.html + colaborador.js
```

El flujo lo imponen los enlaces, no un router: `index.html` → `colaborador/?u=<correo>`.

Las rutas de cada rol se escriben como `../<rol>/<rol>.js` a propósito: resuelven igual con barra final y sin ella. Netlify quita la barra de `/colaborador/`, y con una ruta relativa simple el script daría 404.

### Por qué hay una capa compartida

Las cuatro vistas son el mismo producto. Duplicar el sistema de diseño en cuatro carpetas significa arreglar cada ajuste de espaciado cuatro veces, y que se desincronicen a la primera prisa. `assets/app.css` y `assets/core.js` son lo común; cada carpeta de rol sólo tiene lo que es suyo.

Colaborador no tiene CSS propio porque fue el primero y su vocabulario se volvió el sistema. La regla: si una clase la usan dos o más roles, vive en `assets/app.css`; si la usa uno, va en su carpeta.

Un rol se agrega en tres pasos: una entrada en `ROLES` dentro de `core.js`, una carpeta con su `index.html`, y un archivo `<rol>.js` que registre su módulo.

## Qué ve cada rol

| Rol | Persona | Secciones | Lo primero que ve |
|---|---|---|---|
| **Billing** | Ricardo Fuentes | 3 | Su plan, lugares usados y próximo cargo |
| **Administración** | Mariana Ortiz | 7 | El panorama de toda la empresa |
| **Supervisión** | Luis Herrera | 4 | Quién de su equipo está hoy y qué falta autorizar |
| **Colaborador** | Ana Ruiz | 3 | Su reloj, listo para registrar entrada |

El reparto de permisos es el de la matriz del documento de roles: Billing no ve horas ni personas, Administración no ve pagos, Supervisión ve sólo a su equipo, y el Colaborador sólo lo suyo.

## La marca vive en un solo bloque

Todo el color sale de variables CSS declaradas al principio de `assets/app.css`. No hay un solo hex suelto en el resto del CSS ni en el JS: los tintes se arman con `color-mix()` sobre esas variables, y los colores de rol y de persona son tokens (`--rol-*`, `--acento-*`).

Cambiar de marca es cambiar ese bloque. Las dos versiones salen de la misma fuente.

| Token | Verde | Violeta |
|---|---|---|
| `--bosque` | `#0A2825` | `#0B0B0F` |
| `--verde` | `#0BBEA3` | `#6C3BDB` |
| `--verde-osc` | `#0A6E60` | `#4A22A0` |
| `--menta` | `#5FD9C4` | `#9B7BEA` |
| `--gris` | `#4A5F5B` | `#5B5B66` |
| `--gris-claro` | `#8CACA6` | `#A8A8B3` |
| `--coral` | `#D6455F` | `#D6409F` |
| `--exito` | `#0A6E60` | `#2E8A5B` |
| `--fondo` | `#F5F8F7` | `#F7F7F8` |
| `--linea` | `#E9ECEC` | `#EDEDF0` |

Tres tokens existen sólo por contraste, y conviene respetarlos al agregar componentes:

- **`--sobre-verde`** — el color del texto encima de un relleno verde sólido. Aquí es Bosque, como el lockup "monocromo oscuro" de la guía. Blanco sobre `#0BBEA3` da 2.2:1 y no pasa WCAG; Bosque da 6.6:1.
- **`--verde-texto`** — el verde que sí funciona como texto sobre fondo claro: `#0A6E60`, una de las tintas de apoyo. 5.8:1.
- **`--verde-hover`** — el verde del estado hover, elegido para que `--sobre-verde` siga siendo legible encima.

Medido: todos los pares de texto pasan AA; los acentos de estado (coral, ámbar) pasan AA para texto grande, que es como se usan.

## Assets de marca

`assets/img/` trae los seis archivos de la guía: isotipo y logotipo en blanco, verde y verde profundo. El prototipo usa el isotipo como máscara CSS, así que se tiñe con `currentColor` y sirve igual en la barra oscura y sobre fondo claro.


## Para quien lo implemente

### Nada de esto es real

El login **no autentica**. El parámetro `?u=` sólo sirve para saludar por nombre. Cualquiera puede abrir cualquier carpeta directamente: no hay sesión ni protección, y en un sitio estático no puede haberla. El cambio de rol desde el avatar existe para revisar el prototipo, **no es una función del producto**: en la aplicación real cada cuenta tiene un rol y no lo escoge.

Todo el estado vive en memoria y se reinicia al recargar. No hay `localStorage`.

### Datos de ejemplo, a reemplazar

Cada archivo de rol empieza con sus datos en constantes a la vista: `EQUIPOS`, `NOMBRES`, `HORARIOS`, `POLITICAS` y `DATOS` en Administración; `equipo`, `estado.autorizaciones` y `REPORTE` en Supervisión; `estado.facturas` y `estado.admins` en Billing; `historial` y `base()` en Colaborador.

Las cifras del panorama (94 % de asistencia, 912 h, 7 retardos) están escritas a mano por rango de tiempo. No se calculan.

### Lógica que sí está resuelta

- **Días hábiles** entre dos fechas, excluyendo sábados y domingos. No contempla festivos: eso necesita un calendario del servidor.
- **Validación de saldo** de vacaciones contra lo ya solicitado y en trámite.
- **Máquina de estados del reloj**: `fuera → trabajando ⇄ pausa → terminada`, con la pausa descontada del total. Está en Colaborador y repetida en Supervisión: **al implementar, unifíquenla en un solo componente.**
- **Acumulado semanal** desde el lunes.
- **Bloqueo del cierre de quincena** mientras queden solicitudes escaladas sin resolver.

### Lo que haría falta del servidor

| Acción | Qué necesita |
|---|---|
| Entrada / salida / pausa | Marca con **hora del servidor**. La UI dice "hora verificada por el servidor"; hoy es mentira, usa el reloj del navegador |
| Panorama y reportes | Agregados por rango, calculados en backend, no en el cliente |
| Autorizar o rechazar | Notificar a la persona y escribir en su historial |
| Cierre de quincena | Transacción irreversible con archivo para nómina |
| Facturas | Timbrado y descarga de PDF y XML reales |
| Delegar administrador | Invitación por correo y alta de permisos |

Ninguna pantalla debe confiar en que el cliente respete los permisos: **el servidor filtra**. Que la UI de Supervisión no pinte a gente de otros equipos no impide que alguien pida esos datos por su cuenta.

### Detalles que vale la pena conservar

- El isotipo se pinta como `mask` con `currentColor`, no como `<img>`, así que se tiñe solo según el fondo.
- Los selectores de dos opciones son radios nativos ocultos con labels en forma de control segmentado: funcionan con flechas del teclado y `FormData` lee el valor.
- Los menús desplegables cierran con Esc, con clic fuera y al elegir; se navegan con ↑↓ y devuelven el foco al botón.
- Los botones **no dependen del evento `submit`**: dentro de un iframe en sandbox sin `allow-forms` ese evento nunca se dispara.
- Hay `@media (prefers-reduced-motion: reduce)`.

## Referencia de diseño

Documento *Horáculo · Comparativa de roles, diciembre 2026*, frames 03 a 06.

Identidad: *Horáculo · guía de marca, versión D*.
