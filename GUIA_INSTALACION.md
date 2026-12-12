# REYMAR Studio · Cómo instalarlo en otra PC

Requisitos: Windows 10/11, Photoshop 2024 o más nuevo con su licencia, unos 12 GB libres (unos 8 GB son para la IA local: Ollama, Qwen y Gemma). Se recomienda una tarjeta gráfica NVIDIA.

1. Descomprime `REYMAR_Instalar.zip` y abre `REYMAR_Instalar.exe`. Responde **Sí**. No necesita administrador.
2. REYMAR se instala en `%LOCALAPPDATA%\Programs\REYMAR Studio`, crea accesos en el Escritorio y en el menú Inicio, y se abre.
3. Si falta algo, aparece **Puesta a punto** con una lista:
   - **Instalar plugin**: lo instala en Photoshop con el instalador oficial de Adobe.
   - **Instalar Ollama**: lo descarga de ollama.com y lo instala sin preguntas.
   - **Descargar modelo**: baja Qwen (unos 3 GB) con barra de progreso.
   - **Descargar IA de control**: baja Gemma 3 (unos 3 GB), que revisa cada foto editada.
   - Photoshop y los plugins de pago (Retouch4me) se instalan con la licencia de cada uno. REYMAR da el enlace y usa los que encuentre.
4. Cuando todo está en ✅, abre Photoshop y ya puedes editar. El botón ✓ de arriba vuelve a abrir la puesta a punto.

Lo personal no viaja en el instalador: presets, estilo y memoria. Cada fotógrafo usa sus propios presets de Camera Raw y enseña su estilo con **Aprender de mis fotos**.

## Si "Instalar Ollama" falla (por ejemplo "código 5")
1. Si ves el icono de la llama junto al reloj, haz clic derecho sobre él → Quit.
2. Descarga Ollama a mano desde https://ollama.com/download e instálalo con doble clic. Si el antivirus pregunta, permítelo.
3. Si aún falla, reinicia la PC y repite el paso 2.
4. Vuelve a REYMAR → botón ✓ → **Revisar de nuevo** → **Descargar modelo**.
Si sigue fallando, envía el archivo `reymar_puesta_a_punto.log`. Está en `%LOCALAPPDATA%\Programs\REYMAR Studio`.

## Si dice "Photoshop + plugin REYMAR: Desconectado"
No hace falta UXP Developer Tools. REYMAR abre Photoshop solo cuando pulsas Editar, o con el botón **Abrir Photoshop** de la barra amarilla.
1. Primera vez en esta PC: en REYMAR, pestaña **Equipo**, pulsa **Instalar plugin** y luego **Reiniciar Photoshop**.
2. Si Photoshop está abierto pero no conecta: en Photoshop, menú **Plugins → REYMAR Studio**. Se abre un panel pequeño: déjalo abierto o acoplado y Photoshop lo recordará.
3. Plan B: doble clic en `REYMAR_Studio_plugin_<versión>.ccx` (por ejemplo `REYMAR_Studio_plugin_1.15.1.ccx`), que está junto a REYMAR.

## Elegir la foto
- Pulsa **Elegir carpeta de fotos…**, elige la carpeta y REYMAR muestra cuántas fotos hay, con miniaturas. Pulsa la foto que quieras y luego **Procesar foto**.
- También puedes pegar la ruta de la carpeta en el campo de texto: sale la misma galería.
- Si la ventana de Windows para elegir no se ve, mira la barra de tareas (Alt+Tab).

## Foto de referencia (nuevo en 1.14)
- En «Foto de referencia» pulsa **Elegir referencia…**, o en la galería pulsa **☆ referencia** debajo de una foto. REYMAR copia su luz y su color con capas editables (R1 y R2). Si te parece fuerte, baja la opacidad de esas capas en Photoshop.

## Ver el proceso (nuevo en 1.14)
- Con «Ver el proceso en Photoshop» marcado, las capas aparecen una a una, REYMAR muestra cada fase y, al terminar, el PSD queda abierto con sus capas, además del antes/después.
- Si escribes un encargo largo (o pegas un prompt), REYMAR muestra «Lo que pediste»: qué hizo y qué no pudo hacer, y por qué.

## Si no usa tus presets o filtros
- Pulsa ✓ (Puesta a punto). Ahí se ve cuántos presets de Camera Raw puede usar y qué filtros de Retouch4me encontró. Los presets deben estar importados en Camera Raw, y los que tienen máscaras o perfiles creativos no se aplican automáticamente.

## Nuevo en 1.15
- Tras instalar, abre REYMAR, pulsa ✓ → **Instalar plugin** y luego **Reiniciar Photoshop** (el botón aparece cuando hay una versión nueva del plugin). REYMAR borra las versiones viejas del plugin.
- Herramientas nuevas: enfoque suave (paso alto en Superponer), Retouch4me Clean Backdrop (fondo) y Portrait Volumes (volumen del rostro), si están instalados.
- Si Photoshop está en su pantalla de Inicio, REYMAR abre una imagen pequeña (REYMAR_listo.jpg) para salir de ella y la cierra solo.

## Tus acciones de Photoshop (nuevo en 1.16)
- En «Tu acción base» pulsa **Leer mis acciones** y elige una (por ejemplo tu limpieza de siempre). REYMAR la ejecuta primero, en su propia capa, y trabaja encima.
- También puedes nombrarla en el encargo: «usa mi acción REYMARS - Heal».
- Si no eliges ninguna, al pulsar Procesar REYMAR te pregunta si quieres usar una. Puedes marcar «No volver a preguntar».
- REYMAR no muestra las acciones que guardan, exportan o cambian el tamaño.

## Ojos y labios (nuevo en 1.17)
En los retratos, o si escribes «ojos» o «labios» en las indicaciones, REYMAR busca la cara, localiza el iris de cada ojo y la boca, y crea dos capas suaves dentro del grupo REYMAR, cada una con su máscara difuminada:
- **O1 Ojos: brillo y claridad**: una curva ligera, solo en los ojos.
- **L1 Labios: color**: un poco más de intensidad, solo en los labios.

No usa «Seleccionar sujeto». Si los ojos están cerrados, la cara es muy pequeña o la marca no cuadra con la cara, REYMAR no toca nada y lo dice en el informe. En `trabajo\zonas_ojos_labios.jpg` se ve dónde trabajó. Para bajar el efecto, baja la opacidad de la capa en Photoshop.

## Órdenes para la IA y botón Detener (nuevo en 1.18)
- Debajo de **Procesar foto** (y en el panel REYMAR dentro de Photoshop) hay una casilla **Órdenes para la IA**. Escribe, por ejemplo, «un poco más cálida», «más clara», «más contraste», «aclara los ojos», «labios con más color», «blanco y negro», «más nitidez» o «deshaz lo último».
- Cada orden crea capas nuevas con nombre «P1…», «P2…» dentro del grupo REYMAR, y guarda una versión nueva: `_EDITED_v2.psd`, `_FINAL_v2.jpg`, `_v3`… Lo anterior no se toca.
- Si no escribes nada, REYMAR termina la foto igual que siempre.
- Si escribes mientras REYMAR está editando, tu orden queda **en cola** y se aplica cuando termina esa foto.
- Quitar o añadir objetos, cambiar el fondo o la ropa todavía no se hace por orden: REYMAR lo dice y no toca nada.
- **⏹ Detener** aparece mientras se edita. Termina el paso en curso, se salta lo que falta y guarda el PSD y el JPEG con lo hecho hasta ese momento. En un lote, las fotos que faltan quedan como omitidas.

## Lo que REYMAR aprende de tus correcciones (nuevo en 1.19)
- Cada corrección (una orden como «más cálida» o «Corregir» en palabras) se guarda con su contexto: el tipo de foto (retrato, paisaje…), su luz (oscura, normal, clara) y lo que cambiaste.
- Si pides lo mismo al menos dos veces en el mismo tipo de foto, y casi siempre en la misma dirección, REYMAR lo aplica de antemano en las fotos siguientes de ese tipo, a algo más de la mitad de fuerza y con un tope. El resultado de cada foto lo dice («🧠 Aprendido de tus correcciones…»).
- **Ver informe**, en el recuadro «🧠 Lo que REYMAR aprendió de ti», enseña cada tendencia, de dónde viene y las últimas correcciones.
- Lo que deshaces con «deshaz lo último» se olvida. Para editar una foto sin lo aprendido, marca «No aplicar lo aprendido en la próxima foto».
- Todo queda en tu PC, en `reymar_memoria.json`. No viaja en el instalador.

## Organizar sesión (nuevo en 1.20)
1. En el recuadro **🗂 Organizar sesión**, escribe la carpeta (o pulsa «Usar la carpeta de arriba») y pulsa **Ver plan**. No se mueve nada todavía.
2. El plan dice cuántas fotos quedan seleccionadas y cuántas descartadas, con el motivo de cada descarte: movida o desenfocada frente a una casi igual más nítida, repetida, casi negra o quemada.
3. **Organizar** mueve los archivos a carpetas por mes según la fecha de la cámara: `2027 Enero\Seleccionadas\RAW`, `\JPG`, `\PSD` y `2027 Enero\Descartadas\…`. Los .xmp viajan con su RAW, y el PSD editado va con su foto.
4. Nunca borra ni sobrescribe nada. Cada movimiento queda en `REYMAR_organizacion_<fecha>.json`, y **Deshacer** lo devuelve todo a su sitio.
5. Las fotos sin fecha de cámara usan la fecha del archivo, y el plan lo avisa. Las subcarpetas que ya existían y los archivos que no son fotos no se tocan.

## Copias por plataforma (nuevo en 1.21)

1. Antes de editar, marca en "¿Para dónde es la foto?" los formatos que quieres (Instagram 4:5, 1:1, Historia 9:16, impresión 4x6, 5x7, 8x10 o web).
2. Al terminar la foto verás un encuadre de muestra con cada recorte numerado. Revísalo.
3. Si te gusta, pulsa "Crear copias". Se guardan en la carpeta ENTREGAS, al lado del resultado.

Reglas de seguridad:
- Nunca toca el PSD ni el JPG final: las copias son archivos nuevos y nunca sobrescribe.
- Nunca corta cabezas: deja aire arriba de la cabeza (y del gorro o gafas).
- No corta en articulaciones (cuello, codos, cintura, rodillas, tobillos).
- Si no hay un recorte seguro, la copia se hace con márgenes (blanco para impresión, oscuro para redes) y el nombre termina en "_con_margen".

## Novedades de la 1.23

- Pantalla nueva y más simple: pestañas arriba (Editar foto, Sesión completa, Organizar, Marca de agua, Mi equipo). Para editar, solo dos pasos: elige la foto y escribe cómo la quieres, o toca los botones rápidos («cálida», «negros lavados»…). Lo avanzado está en «Opciones avanzadas».
- Comparador antes/después: pasa el ratón sobre la foto terminada.
- Botones rápidos para corregir: más luz, más cálida, más contraste, deshacer…
- Control de color: REYMAR mide la foto editada y quita las dominantes (cielos verdosos, fotos frías cuando pediste cálida, fotos oscuras sin pedirlo).
- Lo que escribes se aplica de verdad: negros lavados, neblina, grano de película, luces cremosas.
- Marca de agua: crea una marca con tu nombre o sube tu logo (PNG, JPG o PSD). Se pone en copias, en la carpeta CON_MARCA. También puedes ponerla en las copias para redes («Con mi marca de agua»).
- REYMAR se actualiza solo cuando hay una versión nueva en su carpeta.

## Novedades de la 1.24
- REYMAR abre Photoshop solo si está cerrado y espera a que el plugin conecte (unos 15–60 s).
- Si algo falla, te dice en pantalla qué hacer, paso a paso.
- Si Photoshop está ocupado (una ventana abierta o una herramienta en uso), REYMAR espera y reintenta en vez de fallar.
- Al abrir REYMAR, arriba aparece «Prepara REYMAR» con 2 pasos (Photoshop e IA local) y un botón azul en cada uno. Desaparece cuando todo está listo.
- El plugin se carga solo al abrir Photoshop. Si no conecta: en Photoshop, menú Plugins → REYMAR Studio, una sola vez.
- REYMAR ya no borra nada pegado a la persona (sombreros, cadenas, sombras).
- Photoshop ya no salta a su pantalla de Inicio mientras edita.

## REYMAR aprende de sus errores (nuevo en 1.25)
- Cuando REYMAR quita un objeto, compara esa zona antes y después con la IA local. Si ve que estropeó algo (una cadena, un sombrero, la ropa), deshace ese paso solo y te lo dice en el resultado («🧠 Aprendido»).
- Si tú ves un error, escríbelo con tus palabras en **Corregir** o en el chat. Por ejemplo: «le hiciste algo raro a la cadena del sombrero». REYMAR quita lo que lo causó y lo apunta.
- Cada error queda guardado. En las fotos siguientes, la IA lo tiene en cuenta, rechaza propuestas parecidas y pide más seguridad antes de quitar nada. Lo ves en ⚙︎ → Aprendizaje → «Errores que no repetirá».

## Estilo base beauty en retratos (nuevo en 1.26)
- En cada retrato, REYMAR aplica un retoque base: limpieza de piel (Heal), luces y sombras de la piel igualadas (Dodge Burn), rostro esculpido (Portrait Volumes) y una capa de Camera Raw. Esa capa deja el tono de piel uniforme y luminoso, controla los brillos y conserva la textura de la piel.
- En retratos no oscurece la foto, no sube la saturación y evita los looks oscuros, salvo que lo pidas.
- Puedes quitarlo en Opciones avanzadas → «Estilo base beauty en retratos».
- Las composiciones (nieve, cambiar la ropa o el fondo) no forman parte del retoque base.

## Novedades 1.27

- Retoque de piel más fino en retratos: conserva la textura, suaviza manchas y da luz suave (estilo high-end). Se puede apagar en Avanzado («sin retoque de belleza»).
- Ojos y labios: si la IA no los ubica bien en la cara, hace un segundo intento con zoom.
- Tu estilo por escena: pon tus fotos terminadas en la carpeta `reymar_estilos` (junto a REYMAR_Studio.exe) o usa «Aprender mi estilo». REYMAR elige la que más se parece a la foto nueva (estudio, urbano, exterior) y la usa de referencia. Se puede apagar en Avanzado.
- No automatiza todavía: cambio de cielo, bokeh añadido, destellos de sol, limpieza de pelo ni separación de frecuencias.
- 1.27.1: en «🧠 Lo que REYMAR aprendió de ti» hay un interruptor «Usar lo aprendido al editar» (se recuerda) y cada cosa aprendida tiene su botón «Borrar». También «Borrar todo lo aprendido».
- Instalador 1.27.1 (nuevo): al abrirlo puedes instalar en la carpeta recomendada (Sí) o elegir otra carpeta u otro disco (No). Si lo ejecutas junto a una carpeta de REYMAR antigua, ofrece copiar tus estilos, marca de agua y lo aprendido a la nueva instalación. Crea acceso directo en el escritorio y en el menú Inicio.
- 1.28: los retratos sin indicaciones reciben solo el retoque de piel, ojos y labios (sin cambiar color ni luz). Puedes escribir una orden nombrando capas, por ejemplo «de R3 para arriba no sirve» o «C1 Camera Raw no sirve», y REYMAR las quita. En la carpeta de resultados queda solo la foto final, el PSD y el informe; las pruebas internas se borran al terminar.
- 1.28.1: un retrato con indicaciones como «natural» o «piel limpia sin exagerar» también recibe solo el retoque de piel.
- 1.29: «Editar como esta»: en el campo de foto de referencia pon (o elige con «Elegir…», tipo «Edición de REYMAR») el archivo _REPORT.json de una edición que te gustó, y REYMAR edita la foto nueva igual, sin usar la IA.
- 1.30: nueva pestaña «📐 Tamaños»: elige una foto JPG o una carpeta, marca los tamaños (Instagram 4:5, 1:1, historias, 4x6, 5x7, 8x10, web) y REYMAR hace las copias sin cortar cabezas en REYMAR_TAMANOS. La carpeta de resultados queda con la foto final, el PSD y el informe; los archivos internos quedan ocultos.
- 1.31: REYMAR se abre en su propia ventana (sin Chrome), busca actualizaciones en GitHub y se actualiza con un clic (Mi equipo › Buscar actualización), tiene el botón «Copiar informe de error» y el icono nuevo.
