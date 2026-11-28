# motherbabys

App móvil materno-infantil alineada al **ODS 3: Salud y Bienestar**.
Desarrollada en **MIT App Inventor 2** (versión 4.2).

## Problema
En zonas rurales de Huánuco, las embarazadas tienen poco acceso a controles
prenatales, información clara y centros de atención cercanos, y a menudo no
cuentan con internet.

## Solución
Una app que funciona **sin internet**, guarda los datos en el dispositivo y
permite: evaluar el riesgo con protocolo OMS/ACOG, calcular la fecha probable
de parto, registrar controles y encontrar hospitales reales con GPS, llamada
y ruta en Google Maps.

## Funciones por pestaña

- **Inicio**: resumen de signos vitales, GPS con hospital más cercano, alertas
  automáticas, calculadoras de FPP e IMC, registro de peso, checklist prenatal,
  agenda de controles, perfil editable, exportar historial, imprimir ficha,
  tema y tamaño de texto.
- **Control**: signos vitales, síntomas de alerta, guardado rápido, gráfico de
  tendencia de presión, historial y recordatorio de próxima cita.
- **Triaje IA**: nivel de riesgo con puntaje 0-100, comparación con evaluaciones
  anteriores, línea de tiempo, recomendación por voz, SMS SBAR con GPS,
  WhatsApp y llamada al SAMU 106.
- **Centros**: hospitales reales de Huánuco con direcciones y teléfonos,
  buscador, filtros, vista mapa/lista, GPS, distancias reales, llamada,
  "cómo llegar" y copiar dirección.

Idiomas **español / inglés** completos.

## Tecnología
- MIT App Inventor 2: `Screen1` con un WebViewer que carga `motherbaby.html`.
- HTML + CSS + JavaScript autocontenidos (sin dependencias externas ni internet).
- Permisos de ubicación habilitados en la APK.

## Archivos del repositorio
- `motherbabys.aia` → proyecto fuente (importar en App Inventor).
- `app_icon.png` → icono cuadrado con el logo.
- `demo/maternaai.html` → vista previa del diseño en navegador.
- `docs/como_funciona.txt` → guía corta de funciones.
- `docs/requisitos_ods3.txt` → planteamiento ODS 3 y requisitos.

## Cómo compilar
1. Entrar a https://ai2.appinventor.mit.edu y abrir un proyecto.
2. **Projects → Import project (.aia)** y elegir `motherbabys.aia`.
3. **Build → Android App (.apk)** y descargar el instalador.
4. Instalar en el celular y aceptar el permiso de ubicación.

> El QR de App Inventor abre el Companion y sirve solo para pruebas; la voz y
> el GPS pueden no funcionar ahí. Para la presentación usar el `.apk`.

## Para la entrega del hackathon
Subir a este repositorio **el `.aia` (código fuente) y el `.apk` compilado**.
El `.aia` permite a los jueces importar, revisar y modificar el proyecto; el
`.apk` les permite instalar y probar sin App Inventor. Se recomienda además
un video corto de demostración (1-2 min) enlazado aquí.

## Créditos
ODS 3: Brayan Yorhs Silva Basilio. Repositorio: alcides18huerto-svg.
