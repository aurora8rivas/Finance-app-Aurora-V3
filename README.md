# Mis Finanzas

App sencilla para el móvil para controlar tus finanzas de un vistazo:

- **Gastos**: subes el extracto (PDF de Revolut o CSV de cualquier banco) y se clasifica solo por conceptos. Ves la evolución mes a mes, por concepto y con aviso cuando te acercas a tu límite.
- **Ahorro**: ingresos menos gastos de cada mes, y una meta para ir moviendo bloques de dinero a tu inversión.
- **Inversiones**, **Inmuebles** y **Deuda**, con su evolución.

**Privacidad:** los datos se guardan **solo en el móvil de cada persona**. No hay servidor ni cuentas de usuario, y nadie más los ve (tampoco quien publica la app). Por eso conviene descargar una copia de seguridad cada mes desde Ajustes (⚙️).

---

## Publicarla (solo una vez, unos 10 minutos)

No necesitas programar. Solo hacen falta dos cuentas gratuitas: GitHub y Vercel.

### 1. Sube el proyecto a GitHub
1. Crea una cuenta en https://github.com si no la tienes.
2. Arriba a la derecha pulsa **+** → **New repository**.
3. Ponle de nombre `mis-finanzas` y deja marcado **Public** o **Private** (las dos opciones valen). Pulsa **Create repository**.
4. En la página del repositorio vacío, pulsa el enlace **uploading an existing file**.
5. Descomprime el ZIP en tu ordenador y **arrastra todo el contenido de la carpeta** (el archivo `index.html` y las carpetas `icons` y `vendor`, etc.), no la carpeta en sí.
6. Pulsa **Commit changes**.

### 2. Publícala con Vercel
1. Entra en https://vercel.com y pulsa **Sign up** → **Continue with GitHub**.
2. Pulsa **Add New…** → **Project**.
3. Elige el repositorio `mis-finanzas` y pulsa **Import**.
4. No cambies nada (Framework Preset: **Other**) y pulsa **Deploy**.
5. En un minuto tendrás una dirección del tipo `https://mis-finanzas-xxxx.vercel.app`. Ese es el enlace que envías a tu familia y amigos.

> Si algún día cambias algo en GitHub, Vercel publica la nueva versión automáticamente.

---

## Instrucciones para tus familiares y amigos

1. Abre el enlace en el móvil, **en Safari** (iPhone) o **Chrome** (Android).
2. Instálala como app:
   - **iPhone:** botón **Compartir** (en Safari, en la barra de la dirección o en el menú ≡ / •••) → **Añadir a pantalla de inicio**.
   - **Android:** menú ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio**.
3. Ábrela siempre desde el icono y sigue los 3 pasos de bienvenida:
   1. Pon tu **límite de gasto mensual**.
   2. Añade tus **cuentas** (ahorro, fondos, inversiones) en la pestaña Inversiones.
   3. Sube tu **primer extracto**.
4. **El día 1 de cada mes**, pulsa **Actualizar mes**: subes el extracto, pones tus ingresos, tus gastos fijos fuera de la tarjeta (alquiler, hipoteca…) y los saldos de tus cuentas.
5. Toca cualquier movimiento para cambiarle la categoría. Si marcas **Aplicar siempre**, la app lo recuerda para los próximos meses.
6. **Copia de seguridad:** ⚙️ Ajustes → **Descargar copia de seguridad** y guárdala en Archivos, iCloud o Drive. Si cambias de móvil, la recuperas con **Restaurar desde una copia**.

### Qué extractos lee
- **Revolut (PDF)**: cuenta y tarjeta de crédito, en inglés o en español.
- **Cualquier banco (CSV)**: la mayoría permiten descargar los movimientos en CSV o Excel → "guardar como CSV". La app busca las columnas de fecha, descripción e importe.

### Categorías especiales
- **Excepciones**: compras puntuales grandes (un móvil, un mueble). Se ven aparte y no cuentan para el límite.
- **Negocio** y **Formación**: tampoco cuentan para el límite, pero sí para el gasto total y el ahorro.
- **Ingreso**: dinero que entra por la tarjeta o la cuenta (regalos, ventas). Se suma a los ingresos del mes.
- **Traspaso**: movimientos entre tus propias cuentas o pagos de la tarjeta. No cuentan como gasto.

---

## Detalles técnicos

- Web estática: HTML, CSS y JavaScript sin dependencias ni paso de build. Funciona en cualquier hosting estático (Vercel, Netlify, GitHub Pages).
- Datos en `localStorage` del navegador. Copia de seguridad y restauración en JSON.
- Lectura de PDF en el propio dispositivo con [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla, licencia Apache 2.0, incluido en `vendor/`).
- Funciona sin conexión gracias al service worker (`sw.js`). Si cambias `index.html`, sube también el número de `CACHE` en `sw.js` para que los móviles cojan la versión nueva.
