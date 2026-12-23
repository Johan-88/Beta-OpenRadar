<p align="center"><img src="docs/img/inicio.jpg" width="230"> <img src="docs/img/mapa_52.jpg" width="230"> <img src="docs/img/widget_52.jpg" width="230"></p>

<p align="center"><a href="https://t.me/ElJineteDelVientoDev"><img src="https://img.shields.io/badge/Soporte_en_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" height="36" alt="Soporte en Telegram"></a></p>

# Open Radar Detector · versión beta

> **Es una versión de prueba**: puede tener fallos. Si encuentras uno, cuéntalo en el [grupo de Telegram](https://t.me/ElJineteDelVientoDev): di qué estabas haciendo, el modelo de móvil y su versión de Android, y añade una captura si puedes.

**Descargar:** [OpenRadar-beta-97.apk](OpenRadar-beta-97.apk) · 23/12/2026

**Novedades:**

- Cono de detección ajustable: solo avisan los radares que entran en él, y se puede ver en el mapa.
- No repite el primer aviso al hacer una rotonda.
- "Has pasado el radar" suena antes, una sola vez y solo con radares.
- El primer aviso ya no dice los metros: "Atención, radar fijo".
- Radares de tramo: dice tu velocidad media y avisa si superas el límite.
- Nuevos ajustes: margen sobre el límite, silenciar si vas bien de velocidad y silenciar en llamadas.
- El radar ya no desaparece al frenar si la distancia de aviso depende de la velocidad.
- Viajes: lista de los radares pasados, con la hora y tu velocidad.

Aplicación Android que avisa de los radares mientras conduces: con voz y sonidos, en un mapa que gira contigo y en un widget flotante que se ve encima de cualquier otra app.

**No detecta señales de radar.** Compara tu posición GPS con bases de datos de radares que tú descargas o importas. Ninguna base está siempre completa, así que respeta siempre los límites. La normativa sobre avisadores cambia según el país: compruébala antes de viajar.

¿La quieres más sencilla? Hay una versión con un solo botón y casi sin ajustes: [Open Radar Detector Lite](https://github.com/Johan-88/Beta-OpenRadarLite). Las dos se pueden tener instaladas a la vez.

## Índice

1. [Qué hace](#qué-hace)
2. [Instalación](#instalación)
3. [Primeros pasos](#primeros-pasos)
4. [Permisos](#permisos)
5. [Pantalla de inicio](#pantalla-de-inicio)
6. [Bases de datos](#bases-de-datos)
7. [El mapa](#el-mapa)
8. [El widget flotante](#el-widget-flotante)
9. [Cómo avisa](#cómo-avisa)
10. [Viajes](#viajes)
11. [Ajustes, uno por uno](#ajustes-uno-por-uno)
12. [Iconos](#iconos)
13. [Privacidad, datos y batería](#privacidad-datos-y-batería)
14. [Limitaciones](#limitaciones)
15. [Problemas frecuentes](#problemas-frecuentes)
16. [Créditos y licencias de los datos](#créditos-y-licencias-de-los-datos)

## Qué hace

- Avisa por voz del tipo de radar y su límite, solo si entra en el [cono](#cono-de-detección) que hay delante de ti. Tú eliges lo ancho que es.
- Da un segundo aviso al acercarte y dice cuándo lo has pasado.
- Avisa si superas el límite del radar, del tramo o de la vía.
- Muestra la señal con el límite de la vía por la que circulas, sin conexión.
- Calcula y dice tu velocidad media en los radares de tramo (con bases que indiquen el inicio y el final).
- Avisa al entrar en tramos vigilados con radar móvil y los dibuja sobre la carretera.
- Usa varias bases a la vez y evita repetir el mismo radar.
- Descarga Radares Open Source y Radares BBS con un botón, y te pregunta cuándo ponerlas al día.
- Deja elegir la distancia de aviso, en general o por velocidad y tipo de radar.
- Guarda un resumen de cada viaje, con los radares que has pasado y a qué velocidad.
- Baja la música mientras suena un aviso.
- Arranca solo al conectar un Bluetooth o al ir en vehículo.
- Avisa si se pierde la señal GPS y cuando vuelve.

## Instalación

Necesitas **Android 8.0 o superior**.

1. Abre [OpenRadar-beta-97.apk](OpenRadar-beta-97.apk) y pulsa el botón de descarga (**Download raw file**).
2. Abre el `.apk` en el móvil y acepta instalar apps de origen desconocido.

Las versiones nuevas se instalan encima y conservan tus bases y ajustes. Si vienes de una versión anterior al 21/12/2026, desinstálala antes: la firma era distinta.

## Primeros pasos

1. Abre la app y acepta los permisos.
2. Entra en **Bases de datos** y descarga **Radares BBS**, **Radares Open Source** o las dos. También puedes importar tu propia base o la de otras comunidades.
3. Pulsa **Iniciar**.
4. Abre el **Mapa** o usa tu navegador habitual: el widget flotante queda encima.

## Permisos

<p><img src="docs/img/permisos.jpg" width="230"></p>

La app los pide uno a uno al abrirla. Todos se pueden rechazar con **Ahora no**; volverá a recordarte los que falten la próxima vez.

| Permiso | Para qué sirve |
|---|---|
| Ubicación precisa | Saber dónde estás y a qué velocidad vas. Imprescindible |
| Ubicación todo el tiempo | Arrancar sola sin abrir la app |
| Notificaciones | Mostrar que el detector está en marcha, el botón Apagar y el resumen del viaje |
| Mostrar sobre otras apps | El widget flotante |
| Dispositivos cercanos (Bluetooth) | Arrancar al conectar el casco o el coche |
| Batería sin restricciones | Que Android no corte los avisos |

Bluetooth solo hace falta si usas el inicio automático.

### Si Android no te deja activar "Mostrar sobre otras apps"

Pasa sobre todo en Android 15 o superior, porque la app no se instala desde una tienda. La app te lo explica si ocurre:

1. Intenta activar el permiso. Android dirá que está restringido: toca **Aceptar**. Sin este paso, la opción del paso 3 no aparece.
2. Abre la **información de la app**: mantén pulsado su icono y toca **ⓘ**, o ve a **Ajustes > Aplicaciones**.
3. Toca los **tres puntos ⋮** de arriba, elige **Permitir ajustes restringidos** y confirma con tu huella o PIN. En algunos móviles la opción está más abajo, en esa misma pantalla.
4. Vuelve a la app y activa el permiso otra vez.

<p><img src="docs/img/tutorial_permiso.jpg" width="520"></p>

## Pantalla de inicio

<p><img src="docs/img/inicio.jpg" width="230"></p>

| Botón | Qué hace |
|---|---|
| **Iniciar / Apagar** | Pone en marcha o para el detector. Verde: parado. Rojo: en marcha |
| **Mapa** | Abre el mapa |
| **Viajes** | Abre el historial de viajes |
| **Ajustes** | Abre todas las opciones |
| **Bases de datos** | Descargar, importar e información. En azul si aún no tienes ninguna |

Bajo el título salen las bases instaladas, por orden de prioridad, y de qué día son. Si el archivo no trae fecha, se indica cuándo la descargaste o importaste.

Debajo se ve cuántos radares hay cargados. Ese número puede ser mayor que el que sale al descargar, porque suma los tramos de Cataluña que lleva la app.

Con el detector en marcha hay una notificación fija con el botón **Apagar**. Si la deslizas, vuelve a aparecer.

<p><img src="docs/img/notificacion.jpg" width="230"></p>

## Bases de datos

<img src="docs/img/bases.jpg" width="230" align="right">

El botón **Bases de datos** de la pantalla de inicio abre una página con:

- **Descargar:** cada base que se baja sola, de qué día es la tuya y su botón **Descargar** o **Actualizar**.
- **Apoya a Radares BBS:** cómo hacerles una donación y su grupo de Telegram.
- **Importar otras bases de datos:** carga un fichero de radares del móvil. **Qué archivo elegir** dice los formatos recomendados.
- **Otros:** la página del proyecto Open Source y las licencias de los datos.

Puedes salir mientras descarga o importa: sigue sola.

<br clear="right">

La app no trae ninguna base dentro: las descargas o las importas tú. Puedes tener varias a la vez.

| Base | Cómo se añade | Qué archivo usar |
|---|---|---|
| **Radares Open Source** | Descargar | Automático |
| **Radares BBS** | Descargar o importar | `Radares_BBS_APPs.zip` |
| **Otras** | Importar | RoadPilot (`.gpx`), iGO (`.txt`, `.csv`), TomTom (`.ov2`), Garmin (`.csv`), Sygic Aura (`.rupi`) o Google Earth (`.kml`), sueltos o en `.zip` |

- Si una base está en varios formatos, elige **RoadPilot**: es el que mejor indica hacia dónde mira cada radar.
- Al importar otra vez la misma base, se sustituye.
- El detector en marcha cambia a la base nueva sin apagarse.

**Actualización.** Al abrir la app con wifi, pregunta si quieres actualizar:
- **Radares Open Source**, si tiene más de 7 días.
- **Radares BBS**, si hay publicada una más nueva que la tuya. Se publica en [Open-Radar-Detector-BBDD](https://github.com/Johan-88/Open-Radar-Detector-BBDD), así que puede tardar un poco en llegar desde que sale en su grupo.

Puedes elegir **Ahora** o **En el siguiente arranque**. Las bases importadas no se actualizan solas: hay que volver a importarlas.

**Tramos con radar móvil.** Los de la base abierta se dibujan siguiendo la carretera. La app añade los de Cataluña, sacados de la lista del Servei Català de Trànsit del 27/11/2025.

**Direcciones.** Radares BBS y muchas de las importadas indican hacia dónde vigila cada radar. En Radares Open Source ese dato no es de fiar, así que sus radares avisan en los dos sentidos.

### Usar varias bases a la vez

Las bases **se suman**: si un radar solo está en una, avisa igual. La prioridad solo cuenta cuando **el mismo radar está en varias**: avisa la primera de la lista y las demás callan, para no oírlo dos veces.

**Ejemplo**, con Radares BBS primera y Radares Open Source segunda:

| Radar | Qué pasa |
|---|---|
| Solo en Radares BBS | Avisa |
| Solo en Radares Open Source | Avisa |
| En las dos | Avisa una vez, con el tipo y el límite de Radares BBS |
| En las dos, con ese tipo desactivado en Radares BBS | Avisa Radares Open Source |

- **¿Cuál pongo primera?** La más actualizada y completa de tu zona, mejor si indica el límite y hacia dónde mira cada radar.
- **Cómo cambiar el orden:** **Ajustes > Bases instaladas**, con ▲ y ▼.
- **Cuándo son el mismo radar:** si son del mismo tipo y están a menos de 100 metros. Se cambia ahí mismo, en **Radio de coincidencia**. Si oyes dos veces el mismo, súbelo; si se calla uno que sí existe, bájalo.
- **En el mapa**, los repetidos salen pequeños y transparentes.

## El mapa

<p><img src="docs/img/mapa_35.jpg" width="230"> <img src="docs/img/mapa_57.jpg" width="230"> <img src="docs/img/cono.jpg" width="230"></p>

- **Tarjeta superior, "Radar más cercano":** tipo, límite y distancia del radar que se está avisando o, si no hay, del más cercano por delante hasta 5 km. La barra se llena al acercarte. **Tócala para silenciar** el aviso en curso.
- **Aviso en curso, abajo:** aparece solo mientras el detector avisa de un radar, con su icono, los metros que faltan y el tipo. **Tócalo para silenciarlo.**
- **Flecha azul:** eres tú. El mapa gira con tu rumbo.
- **Cono azul:** lo que mira el detector. Solo avisan los radares que entran en él. Se ve con el detector en marcha y mientras el mapa te sigue. Su ancho se cambia, o se oculta, en [Cono de detección](#cono-de-detección).
- **Círculo de velocidad:** tu velocidad, en rojo si superas el límite de la vía. En un radar de tramo muestra también la media. **Tócalo para silenciar** el aviso en curso. Sin señal pone "Sin GPS".
- **Señal redonda:** el límite de la vía. Parpadea si lo superas. Si no se conoce, no aparece.
- **Botón ▶ / ■:** inicia o apaga el detector.
- **Botón ◎:** vuelve a centrar el mapa en ti. Al arrastrar el mapa deja de seguirte hasta que lo pulses.
- **Línea verde discontinua:** tramo vigilado con posible radar móvil. Es recta si no se conoce el trazado, y gris si lo has desactivado.
- **Tocar un radar:** muestra su base, tipo, límite y si está desactivado o duplicado, y pinta un cono hacia el lado por el que se acercan los vehículos que vigila. Si es más tenue, es una estimación y el radar avisa en los dos sentidos. Los de Radares Open Source no lo llevan. Se quita al tocar otro radar o el mapa.
- **Radares en gris:** desactivados. **Pequeños y transparentes:** duplicados que ya cubre otra base.

De fábrica, la pantalla no se apaga mientras el mapa está abierto; se puede cambiar en [Funcionamiento](#funcionamiento). El detector debe estar iniciado para que haya avisos: el mapa por sí solo no avisa.

## El widget flotante

<p><img src="docs/img/widget_12.jpg" width="230"> <img src="docs/img/widget_52.jpg" width="230"> <img src="docs/img/sin_gps.jpg" width="230"></p>

Se ve encima de cualquier app mientras el detector está en marcha y se oculta al abrir el mapa.

- Muestra la velocidad, el límite de la vía, el radar y su distancia, la media del tramo y si estás en un tramo vigilado.
- **Color:** oscuro, sin avisos; naranja, radar cerca; rojo, vas por encima del límite; gris, sin señal GPS.
- **Arrástralo** para moverlo.
- **Tócalo** para silenciar el aviso en curso. Aparece 🔇 y queda callado hasta que pases el radar o salgas del tramo.

### Iniciar y apagar sin abrir la app

<p><img src="docs/img/accesos_rapidos.jpg" width="520"></p>

- **Widget de escritorio:** dice si el detector está en marcha y lo inicia o apaga con su botón. Tocar el resto abre la app. Si lo encoges a una casilla, queda solo el botón: verde para iniciar, rojo para apagar.
- **Ajustes rápidos:** el botón **Radares**, en la barra de notificaciones, se ilumina con el detector en marcha. Mantenlo pulsado para abrir la app.

Se añaden en **Ajustes > Funcionamiento**, o como cualquier otro widget o botón. Lo que inicias así solo se apaga a mano.

## Cómo avisa

1. **Primer aviso:** la voz dice el tipo y el límite, por ejemplo "Atención, radar fijo. Límite 80". De fábrica salta a 500 metros. En los móviles dice "posible radar móvil", porque las bases marcan los sitios donde suele ponerse uno.
2. **Segundo aviso:** al acercarte más, a 200 metros si no lo cambias. Con voz, dice los metros.
3. **Exceso de velocidad:** si vas por encima del límite del radar.
4. **"Has pasado el radar":** al dejarlo atrás. Solo lo dice con radares y cámaras, no con paneles, zonas, puntos negros ni tramos.

**Solo avisa de lo que entra en el [cono](#cono-de-detección) que tienes delante,** y del sentido correcto si la base lo indica de forma fiable. Una vez detectado, sigue al radar con un cono más ancho para no perderlo en las curvas, y tampoco lo suelta si frenas. Parado o muy lento, se ayuda de la brújula.

**Rotondas y vueltas.** Recuerda cada radar avisado hasta que lo pasas o durante 2 minutos sin tenerlo delante. Si vuelves de cara antes, sale en pantalla sin repetir el primer aviso; el segundo sí suena si no había sonado.

**Radares de tramo.** Desde el inicio hasta el final calcula tu velocidad media y te la dice cada 2 kilómetros y al salir. Si supera el límite, avisa con "Media superada", como mucho una vez por minuto. El aviso de exceso se repite durante todo el tramo si superas el límite. Necesita una base que indique el inicio y el final, como Radares BBS; la base Open Source no permite este cálculo por ahora.

**Tramos con radar móvil.** Al llevar unos segundos circulando por uno dice "Tramo vigilado por posible radar móvil" y el límite si se conoce. Los de Cataluña no traen límite.

**Señal GPS.** Si pasan 30 segundos sin posición dice "Sin señal GPS", y al recuperarla, "Señal GPS conectada".

**Sin solaparse.** La voz y los pitidos nunca suenan a la vez: cada aviso espera a que acabe el anterior.

## Viajes

<img src="docs/img/viajes.jpg" width="230" align="right">

Al apagar el detector se guarda un resumen del viaje y sale una notificación con él. Al tocarla, o con el botón **Viajes**, se abre el historial.

- Cada viaje indica la hora de inicio y de fin, la duración, los kilómetros, los radares pasados y la velocidad media y máxima.
- **Ver los radares** despliega la lista de los que has pasado, con la hora y tu velocidad en el punto más cercano. En rojo, si ibas por encima del límite. Los viajes guardados antes de esta versión no la tienen.
- Se ven mes a mes, con las flechas ◀ y ▶, y con el total del mes.
- Se borran uno a uno con 🗑 o todos a la vez.

Un viaje va desde que inicias el detector hasta que lo apagas. La media no cuenta las paradas, y los de menos de 300 metros no se guardan. En "radares" cuentan los radares y cámaras activados que dejas atrás, también los semáforos; no los paneles, las zonas ni los puntos negros.

<br clear="right">

<p><img src="docs/img/resumen.jpg" width="230"></p>

## Ajustes, uno por uno

<p><img src="docs/img/ajustes.jpg" width="230"></p>

Van por menús. Cada fila dice cómo está puesta y, si lleva flecha, se abre al tocarla. Los cambios se guardan solos.

| Menú | Qué contiene |
|---|---|
| **Avisos y velocidad** | Distancias, cono, segundo aviso, exceso, límite de la vía y margen |
| **Sonido** | Canal, retardo, llamadas y prueba |
| **Bases instaladas** | Prioridad, duplicados y categorías de cada base |
| **Funcionamiento** | Inicio automático, pantalla y accesos rápidos |

### Avisos y velocidad

<p><img src="docs/img/ajustes_avisos.jpg" width="230"></p>

Reúne los cinco apartados siguientes y estas opciones:

- **Decir "Has pasado el radar":** confirma por voz que lo has dejado atrás.
- **Margen sobre el límite** (0 a 30): los km/h de más que te deja antes de avisar de que vas rápido. Con 7, un límite de 50 avisa al pasar de 57. Por encima de 100 es un tanto por ciento: 120 avisa al pasar de 128. Vale para los radares, los tramos y la vía; la señal y los colores siguen cambiando al pasar del límite real. De fábrica, 0.
- **Silenciar si vas bien de velocidad:** por debajo del límite, el radar solo se ve en pantalla. Si lo superas, avisa. Los radares sin límite conocido avisan siempre. Apagado de fábrica.

### Distancia de aviso

<p><img src="docs/img/ajustes_distancia.jpg" width="230"> <img src="docs/img/ajustes_individual.jpg" width="230"> <img src="docs/img/ajustes_velocidades.jpg" width="230"></p>

- **General:** a qué distancia salta el primer aviso de todos los radares y bases. De fábrica, 500 metros.
- **Botón m / s:** cambia entre metros y segundos. En segundos, la distancia se adapta a tu velocidad.
- **Vacío** es automático: unos 20 segundos antes, con un mínimo de 300 metros.

El aviso salta siempre entre 100 y 3.000 metros. Se guarda al escribir.

**Avisos individuales.** Al activarlo puedes afinar más, y vale para todas las bases:

- **Radares fijos** y **Radares móviles**, por velocidad: por ejemplo, los de 120 a 900 metros y los de 50 a 500. Sin la marca, esa velocidad no avisa.
- **Todas las velocidades:** una sola distancia para todos los fijos o todos los móviles.
- **El resto de tipos:** una distancia para cada uno, como semáforos, STOP o tramos.

Las casillas vacías usan la general.

### Cono de detección

<p><img src="docs/img/ajustes_cono.jpg" width="230"> <img src="docs/img/mapa_52.jpg" width="230"></p>

- **Ancho:** de 10° a 45° a cada lado, 25° de fábrica. El dibujo cambia al mover la barra: en rojo, los radares que avisarían.
- **Más estrecho,** menos avisos de carreteras cercanas; en las curvas puede avisar más tarde. **Al máximo,** avisa de todo lo que tienes por delante.
- **Mostrar el cono en el mapa:** si lo apagas, sigue funcionando aunque no se vea.

Junto a ti el cono nunca baja de 80 metros a cada lado. No es el cono que sale al tocar un radar: ese indica hacia dónde vigila y no se puede cambiar.

### Segundo aviso

<p><img src="docs/img/ajustes_segundo.jpg" width="230"></p>

- **Segundo aviso:** activa el recordatorio al acercarte.
- **Metros antes del radar** (50 a 1.000): dónde salta el segundo aviso.
- **Repetir hasta pasar el radar:** sin activar, suena una sola vez. Activado, eliges cada cuántos segundos (1 a 30).
- **Sonido:** doble bip, ráfaga rápida, campana, sirena, sonar, melodía, alarma urgente o voz que dice los metros. Al elegir uno, se escucha.

### Exceso en radares

<p><img src="docs/img/ajustes_exceso.jpg" width="230"></p>

Se refiere al límite **del radar o del tramo**, no al de la vía.

- **Avisar si superas el límite:** activa el aviso. Solo funciona con radares que tengan límite en su base.
- **Repetir mientras vayas pasado:** sin activar, avisa una vez por radar. Activado, hasta que frenes y cada los segundos que elijas (1 a 30). Dentro de un radar de tramo se repite siempre.
- **Sonido:** los mismos que el segundo aviso, o la voz "Reduce la velocidad".

### Límite de la vía

<p><img src="docs/img/ajustes_limite.jpg" width="230"></p>

El límite de la carretera por la que vas, haya radar o no.

- **Mostrar la señal con el límite:** la señal redonda del mapa y del widget.
- **Decir "Reduce la velocidad":** salta tras unos 3 segundos por encima y se repite cada 30 segundos. No suena a la vez que el aviso de exceso de un radar.

Los límites vienen de OpenStreetMap y van dentro de la app, así que no gastan datos. Hay vías sin límite conocido y puede haber alguno desactualizado. No tiene en cuenta límites variables, obras ni el tipo de vehículo.

### Sonido

<p><img src="docs/img/ajustes_sonido.jpg" width="230"></p>

**Canal por el que suenan los avisos.** Decide qué volumen usan y por dónde salen. Al elegir uno, suena una prueba.

| Canal | Cuándo usarlo |
|---|---|
| Multimedia (música) | Lo normal: mismo volumen que la música |
| Navegación | Como las indicaciones de un navegador |
| Notificaciones | Volumen de las notificaciones |
| Alarma | Suele sonar aunque el móvil esté en silencio |
| Llamada | Volumen de llamada |
| Bluetooth manos libres | Para cascos o coches que solo reproducen llamadas. Abre el enlace unos segundos por aviso |

**Retardo antes de cada aviso** (0 a 5.000 milisegundos). Útil si tu Bluetooth se come el principio de las frases. Los botones 0, 500, 1000 y 2000 son atajos.

**Silenciar en llamadas.** Mientras hablas por teléfono no suena ningún aviso, solo se ven en pantalla. Apagado de fábrica.

**Decir "Detector iniciado" y "Detector apagado".** Confirma por voz el arranque y el apagado.

**Probar sonido.** Reproduce una frase con el canal y el retardo elegidos.

La música o lo que esté sonando baja mientras dura cada aviso y después vuelve a su volumen. No tiene ajuste, y depende de que la otra app lo respete.

### Bases instaladas

<p><img src="docs/img/ajustes_bases.jpg" width="230"> <img src="docs/img/ajustes_base.jpg" width="230"></p>

Cómo se combinan las bases, con un ejemplo: [Usar varias bases a la vez](#usar-varias-bases-a-la-vez).

- **No repetir avisos:** avisa una sola vez.
- **Radio de coincidencia** (10 a 500 metros): a qué distancia dos radares del mismo tipo se consideran el mismo.
- **Prioridad:** ordena las bases con ▲ y ▼. La primera siempre avisa. Debajo de cada una se ve de qué día es, cuántos radares tiene y cuántos quedan callados por duplicados.

De fábrica van primero las importadas que traen velocidades, después Radares BBS y Radares Open Source, y al final las importadas sin velocidades.

Si el radar prioritario solo vigila el sentido contrario, avisa el de la otra base, salvo que sea de Radares Open Source: como su dirección no es fiable, manda siempre el prioritario.

**Al tocar una base:**

- **Usar esta base:** activa o desactiva la base entera.
- **Color en el mapa:** el del punto de sus iconos, para distinguir las bases.
- **Categorías que avisan:** activa o desactiva cada tipo de radar de esa base. La distancia se elige en [Distancia de aviso](#distancia-de-aviso).
- **Borrar base:** la quita del móvil, con confirmación.

### Funcionamiento

<p><img src="docs/img/ajustes_funcionamiento.jpg" width="230"></p>

**Pantalla con el detector en marcha:**

- **Encendida solo con el mapa abierto** (de fábrica). Fuera del mapa lo decide la app que estés usando.
- **Siempre brillante.**
- **Se atenúa, pero no se apaga.**
- **Puede apagarse.** El detector avisa igual.

**Accesos rápidos:** añade el widget de escritorio y el botón de los ajustes rápidos. Ver [Iniciar y apagar sin abrir la app](#iniciar-y-apagar-sin-abrir-la-app).

### Inicio automático

<p><img src="docs/img/ajustes_auto.jpg" width="230"></p>

**Al conectar un dispositivo Bluetooth.** Elige en la lista tus dispositivos emparejados, como el casco o el coche. El detector arranca al conectarse uno.

**Al ir en vehículo y superar una velocidad** (10 a 150 km/h, 30 si no la cambias). El sensor de movimiento avisa a la app y entonces se enciende el GPS para medir la velocidad:

- Espera la señal hasta 5 minutos, por si sales de un garaje. Si no llega o vas despacio, descansa entre 1 y 10 minutos y vuelve a mirar si te sigues moviendo.
- Si otra app ya usa el GPS, como el navegador, aprovecha su señal.
- Si apagas el detector a mano, no vuelve a arrancar solo por velocidad hasta pasados 10 minutos.
- Muestra una notificación fija y necesita un móvil con sensor de movimiento significativo.

**Estado** dice qué falta para que funcione y cómo arreglarlo. Lo más importante: ubicación en "Permitir todo el tiempo" y batería "Sin restricciones".

**Últimos intentos** guarda qué ha hecho y, si no ha arrancado, por qué. Se queda en tu móvil. Si Android no lo deja arrancar, sale la notificación "Toca para iniciar el detector".

**Cuándo se apaga:**

| Cómo se inició | Cómo se apaga |
|---|---|
| A mano | Solo a mano |
| Por Bluetooth o por velocidad | A mano, o a los 30 segundos de desconectarse un Bluetooth elegido. Si vuelve antes, sigue en marcha |

**Conceder permisos** aparece si falta alguno, también en Funcionamiento.

## Iconos

El borde es **verde** en los radares móviles y **rojo** en el resto. El punto de la esquina es el color de su base. Si se conoce el límite, sale debajo del dibujo.

| Icono | Tipo |
|---|---|
| <img src="docs/img/icono_fijo.png" width="44"> | Radar, radar fijo o fijo de velocidad variable |
| <img src="docs/img/icono_movil.png" width="44"> | Radar móvil, posible radar móvil o tramo con radar móvil |
| <img src="docs/img/icono_laser.png" width="44"> | Posible radar láser |
| <img src="docs/img/icono_tunel.png" width="44"> | Radar de túnel |
| <img src="docs/img/icono_tramo_inicio.png" width="44"> | Inicio de radar de tramo, o radar de tramo |
| <img src="docs/img/icono_tramo_fin.png" width="44"> | Fin de radar de tramo |
| <img src="docs/img/icono_semaforo.png" width="44"> | Semáforo con cámara |
| <img src="docs/img/icono_stop.png" width="44"> | Cámara de STOP o línea continua |
| <img src="docs/img/icono_cinturon.png" width="44"> | Cámara de cinturón y móvil |
| <img src="docs/img/icono_accidentes.png" width="44"> | Tramo de accidentes |
| <img src="docs/img/icono_punto_negro.png" width="44"> | Punto negro |
| <img src="docs/img/icono_alcohol.png" width="44"> | Control de alcoholemia |
| <img src="docs/img/icono_dudoso.png" width="44"> | Radar dudoso |
| <img src="docs/img/icono_panel.png" width="44"> | Panel informativo |
| <img src="docs/img/icono_emisiones.png" width="44"> | Zona de bajas emisiones |
| <img src="docs/img/icono_residentes.png" width="44"> | Zona de residentes |
| <img src="docs/img/icono_otros.png" width="44"> | Otros avisos |

Los tipos que verás dependen de cada base.

## Privacidad, datos y batería

- **La app no envía tu posición para avisarte:** los radares y los límites se consultan en el propio móvil. No hay cuentas ni publicidad.
- **Los viajes** se guardan en el móvil, sin el recorrido: solo horas, kilómetros, radares y velocidades.
- **El mapa sí usa internet:** descarga las imágenes de la zona que ves de los servidores de OpenStreetMap, que por tanto saben qué zona consultas. Con el widget no hace falta.
- **Batería:** con el detector en marcha el GPS está siempre encendido. En trayectos largos conviene cargar el móvil.

## Limitaciones

- Solo avisa de lo que hay en tus bases.
- Los límites de la vía cubren España.
- Algunos tramos con radar móvil siguen saliendo rectos. Esos solo avisan en sus extremos. En Cataluña faltan algunos, entre ellos los de la N-II.
- Si dos bases indican sentidos distintos para un radar, manda la de más prioridad.

## Problemas frecuentes

| Qué pasa | Qué hacer |
|---|---|
| No avisa | Comprueba que está iniciado, que hay una base cargada y que ese tipo está activado. Toca el radar en el mapa: su cono dice qué lado vigila. Si avisa tarde en las curvas, ensancha tu [cono de detección](#cono-de-detección). Mira también que no esté puesto **Silenciar si vas bien de velocidad** |
| Se apaga solo | Pon la batería en "Sin restricciones" |
| No arranca solo | Mira **Estado** y **Últimos intentos** en Ajustes > Funcionamiento > Inicio automático |
| No se ve el widget | Permite mostrar sobre otras apps. Si Android lo bloquea, sigue [estos pasos](#si-android-no-te-deja-activar-mostrar-sobre-otras-apps). En el mapa se oculta a propósito |
| Se corta el principio de la voz | Sube el retardo en Ajustes › Sonido |
| No se oye en el casco | Prueba el canal Bluetooth manos libres |
| No sale la señal de límite | Esa vía no tiene límite conocido, o vas casi parado |
| Tramos rectos en el mapa | Vuelve a descargar Radares Open Source |

## Créditos y licencias de los datos

- **Radares Open Source:** [GeiserX/radares-anunciados-ha](https://github.com/GeiserX/radares-anunciados-ha) y sus fuentes, ODbL 1.0.
- **Radares BBS:** [laradiobbs.net](https://laradiobbs.net), gratuita y de libre distribución citando su origen, para uso personal y no comercial.
- **Tramos de Cataluña:** Servei Català de Trànsit (Generalitat de Catalunya). Puntos kilométricos: CartoCiudad, CC BY 4.0 scne.es.
- **Nombres de lugares:** [GeoNames](https://www.geonames.org), CC BY 4.0.
- **Mapa, trazados y límites de velocidad:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL.
