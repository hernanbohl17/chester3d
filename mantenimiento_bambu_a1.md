# Mantenimiento y limpieza — Bambu Lab A1 + AMS Lite (CH3D)

> Documento separado de la parametrización (perfiles de laminado). Salió del Visor 3D interactivo de la Bambu Lab A1. Aplica a la Bambu Lab A1 con AMS Lite de Hernán. Criterios tomados de la guía oficial de Bambu Lab (wiki.bambulab.com/en/a1/maintenance/basic-maintenance).

## Reglas rápidas

- **Grasa**: Grasa de Bambu: SOLO husillos Z y ruedas del extrusor.
- **Aceite de lubricación**: Aceite de la caja de accesorios (o WD-40 Multi-Use original), en gotas, para riel X, guía Y y poleas.
- **Alcohol**: Alcohol con trapo sin pelusa.
- **Limpiar en seco**: Trapo seco, pinza, pincel o soplador. Sin líquidos.
- **NO lubricar**: Correas: nunca aceite ni grasa.
- **Electrónica (sin líquidos)**: Equipo apagado y desenchufado. Solo pincel o aire, nada de líquidos.
- **Se limpia en caliente**: Se limpia con la boquilla caliente: usá pinzas y guantes.

## Guía general de limpieza

### Antes de empezar

- Apagá la impresora y desenchufala. Si estuvo imprimiendo, esperá a que el hotend y la cama enfríen (salvo para limpiar la boquilla).
- Limpiá de arriba hacia abajo: así el polvo cae sobre lo que todavía no limpiaste.
- Orden en cada pieza: 1) limpiar, 2) lubricar si corresponde, 3) sacar el sobrante, 4) mover el eje para repartir, 5) probar.
- Cuidá no manchar la placa texturada con aceite: sacala antes de lubricar los rieles.

### Productos

- **Aceite de lubricación (caja de accesorios)**: Para el riel X, las guías del Y y las poleas guía. Bambu pide no usar otros aceites que no hayan sido verificados.
- **Grasa (caja de accesorios)**: Solo en los husillos Z y en las ruedas del extrusor. NUNCA en el riel X; en el Y se usa aceite.
- **WD-40 Multi-Use (original)**: Bambu lo acepta como alternativa al aceite en el riel X, la guía Y y los husillos. Tiene que ser el original, no otras variantes.
- **Alcohol**: Para la placa texturada y para el calefactor del hotend (con trapo sin pelusa).
- **Trapo sin pelusa, pinza, pincel, soplador**: Para el polvo y los restos de filamento.

### Calendario

- **Cada semana**: Ventilador de capa y ventilador del hotend (revisar ducto). Base y restos de filamento.
- **Cada mes**: Riel X y guías del Y (aceite), calefactor del hotend (alcohol), columnas y cables.
- **Cada 3 meses**: Husillos Z (grasa), poleas guía X e Y (aceite).
- **Cuando la impresora avise**: Correas X, Y y Z (tensión).
- **Por uso**: Hoja del cortador cada 3 rollos; tubo PTFE cada 6 rollos (cada 2 con fibra de carbono).

> Frecuencias y productos tomados de la guía oficial de mantenimiento de la A1 (Bambu Lab Wiki). Ojo: la guía dice que el aceite es el de la caja de accesorios o WD-40 Multi-Use original; no recomienda otros aceites sin verificar (por ejemplo, el de máquina de afeitar).

## Pieza por pieza

### Estructura

#### Base (chasis inferior) _(Base / bottom frame)_
- **Producto:** Limpiar en seco
- **Qué hace:** Es la caja inferior que sostiene todo. Aloja la electrónica y los rieles por donde se desliza la cama.
- **Cómo:**
  1. Con la impresora apagada y fría, pasá el trapo seco por la superficie y por el canal de los rieles.
  2. Sacá con un pincel o pinza los restos de filamento que se acumulan alrededor de la cama.
- **Cada cuánto:** Cada semana, o cuando veas restos.
- **Ojo:** No uses líquidos cerca de los rieles ni de las rejillas.

#### Patas de apoyo (antideslizantes) _(Support footpads)_
- **Producto:** Limpiar en seco
- **Qué hace:** Son las gomitas bajo la base: evitan que la impresora se deslice y absorben vibración.
- **Cómo:**
  1. Revisá que estén las cuatro y bien pegadas.
  2. Si una se despegó, pegala con adhesivo instantáneo. Si falta, limpiá el resto de pegamento con alcohol y poné una nueva.
- **Cada cuánto:** Cuando se despeguen o falten.
- **Ojo:** El tipo de pata puede variar según el lote.

#### Columnas laterales (aluminio) _(Side uprights)_
- **Producto:** Limpiar en seco
- **Qué hace:** Son las dos columnas verticales. Guían el movimiento del eje X hacia arriba y abajo y soportan el travesaño.
- **Cómo:**
  1. Con trapo seco, limpiá las caras de las columnas, de arriba hacia abajo.
  2. Sacá el polvo de las uniones con un pincel seco.
- **Cada cuánto:** Cada mes.
- **Ojo:** No pongas aceite ni grasa sobre el aluminio.

#### Travesaño superior y soporte del tubo _(Top crossbar and tube holder)_
- **Producto:** Limpiar en seco
- **Qué hace:** Une las dos columnas por arriba. El soportecito blanco sostiene el tubo de filamento para que no se enrede ni tire del cabezal.
- **Cómo:**
  1. Pasá un trapo seco para sacar el polvo.
  2. Revisá que el soporte del tubo siga firme y que el tubo corra libre.
- **Cada cuánto:** Cada mes.

### Electrónica

#### Pantalla táctil _(Touchscreen)_
- **Producto:** Electrónica (sin líquidos) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Muestra el estado y permite mover ejes, calentar, elegir archivos y ver avisos de mantenimiento.
- **Cómo:**
  1. Con la impresora apagada, pasá un trapo de microfibra seco por la pantalla.
  2. Si hay manchas, humedecé apenas el trapo con alcohol (nunca rocíes sobre la pantalla).
- **Cada cuánto:** Cuando se ensucie.
- **Ojo:** No dejes que entre líquido por los bordes. Ubicación aproximada en el modelo.

#### Fuente y placa madre _(Power supply and mainboard)_
- **Producto:** Electrónica (sin líquidos) · pieza interna (no se ve de afuera) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** La fuente convierte la corriente de la pared a la tensión que usa la impresora. La placa controla motores, temperaturas, ventiladores y pantalla.
- **Cómo:**
  1. Desenchufá la impresora antes de acercarte.
  2. Solo sacá el polvo de las rejillas exteriores con pincel seco o aire.
  3. No abras la impresora si no hace falta.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** Tensión peligrosa aun apagada. Nada de líquidos. Ubicación aproximada.

#### Cable del cabezal y de la cama _(Toolhead and bed cables)_
- **Producto:** Limpiar en seco
- **Qué hace:** Llevan energía y señales al cabezal (el cable negro con funda) y a la cama caliente.
- **Cómo:**
  1. Revisá que no estén pinzados ni rocen contra el riel o la cama.
  2. Pasá un trapo seco y no tires de los cables.
- **Cada cuánto:** Cada mes.
- **Ojo:** Nunca muevas el cabezal ni la cama tirando de los cables.

#### Tubo PTFE (filamento) _(PTFE filament tube)_
- **Producto:** Limpiar en seco
- **Qué hace:** Es el tubo negro que lleva el filamento desde el AMS Lite hasta el cabezal. Corre desde el soporte del travesaño hasta el extrusor.
- **Cómo:**
  1. Revisá que no tenga dobleces ni marcas de desgaste.
  2. Si el filamento se traba o el tubo se ve marcado, se reemplaza: se aprieta el conector del hub del filamento y se tira del tubo hacia arriba.
- **Cada cuánto:** Reemplazo orientativo: cada 6 rollos de PLA; cada 2 rollos si usás fibra de carbono.
- **Ojo:** Medida: 4 mm exterior, 2,5 mm interior.

### Eje Y (cama)

#### Guías del eje Y (2 rieles) _(Y-axis guide rails)_
- **Producto:** Aceite de lubricación
- **Qué hace:** Son los dos rieles de acero por donde se desliza la cama hacia adelante y atrás.
- **Cómo:**
  1. Apagá la impresora y sacá la placa texturada para no mancharla.
  2. Sacá con pinza los grumos o hilos de filamento y limpiá la mugre con trapo sin pelusa.
  3. Poné aceite de lubricación en ambos lados de cada riel.
  4. Movés la cama a mano de punta a punta para repartir el aceite.
  5. Sacá el sobrante con un trapo.
- **Cada cuánto:** Una vez por mes.
- **Ojo:** Aceite, no grasa. Si antes usaste grasa, limpiala primero. Ojo de no mojar la placa texturada.

#### Carro de la cama _(Bed carrier)_
- **Producto:** Limpiar en seco
- **Qué hace:** Es la plataforma de aluminio que se mueve sobre los rieles y sostiene la cama caliente.
- **Cómo:**
  1. Con trapo seco, limpiá la parte de abajo y los bordes.
  2. Revisá que no tenga juego: no debe bambolear al empujarla.
- **Cada cuánto:** Cada mes.

#### Cama caliente (calefactor) _(Heatbed)_
- **Producto:** Limpiar en seco
- **Qué hace:** Se calienta para que la primera capa se pegue bien. Sobre ella va la placa texturada.
- **Cómo:**
  1. Con la cama fría, sacá la placa y pasá un trapo seco por la cara de la cama y el borde.
  2. Volvé a poner la placa bien asentada.
- **Cada cuánto:** Cada mes.
- **Ojo:** Sin líquidos sobre la cama: el cable del calefactor no debe mojarse.

#### Placa texturada (PEI) _(Textured PEI build plate)_
- **Producto:** Alcohol
- **Qué hace:** Es la superficie donde se pega la pieza. Se saca y se flexiona para despegar la impresión.
- **Cómo:**
  1. Con la placa fría, limpiala regularmente con alcohol y un trapo sin pelusa para sacar la grasitud.
  2. De vez en cuando, lavala con agua tibia y detergente, enjuagala y secala bien.
  3. No la toques con los dedos antes de imprimir.
- **Cada cuánto:** Regularmente: alcohol cuando note que no adhiere; lavado cada tanto.
- **Ojo:** La grasa de los dedos reduce la adherencia. No uses esponja abrasiva.

#### Limpiador de silicona de la cama _(Heatbed nozzle wiper (silicone))_
- **Producto:** Limpiar en seco · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Es la tira de silicona donde el cabezal se frota para sacarse restos de la boquilla.
- **Cómo:**
  1. Sacale con pinza los restos de filamento pegados.
  2. Si está dañada, se despega con pinza, se saca el papel de la nueva, se alinea con la ranura y se presiona.
- **Cada cuánto:** Cuando se dañe.
- **Ojo:** Ubicación aproximada en el modelo.

#### Correa del eje Y _(Y-axis belt)_
- **Producto:** NO lubricar · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Tira de la cama hacia adelante y atrás. Es dentada, de goma con fibras.
- **Cómo:**
  1. Sacale el polvo con pincel seco o aire.
  2. La impresora avisa cuando hay que tensarla; se ajusta con el tornillo tensor del eje Y.
  3. Si está gastada y afecta la calidad, se reemplaza.
- **Cada cuánto:** Cuando la impresora avise (aviso HMS).
- **Ojo:** Nunca aceite ni grasa. No aflojes del todo ni saques el tornillo tensor del Y.

#### Polea guía del eje Y _(Y idler pulley)_
- **Producto:** Aceite de lubricación · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Es la polea de reenvío de la correa del Y. Si está seca hace ruido o frena el movimiento.
- **Cómo:**
  1. Sacá la tapa superior del Y.
  2. Poné aceite entre la correa y la polea guía.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** Solo aceite, y poco. Ubicación aproximada en el modelo.

#### Motor del eje Y _(Y-axis stepper motor)_
- **Producto:** Electrónica (sin líquidos) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Mueve la correa del eje Y para ubicar la cama.
- **Cómo:**
  1. Con la impresora apagada y fría, sacale el polvo con pincel o aire.
  2. Revisá que el cable esté bien conectado.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** No lo lubriques. Ubicación aproximada.

### Eje Z (columnas)

#### Husillos del eje Z (2) _(Dual Z lead screws)_
- **Producto:** Grasa · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** La A1 tiene dos varillas roscadas. Cuando giran, el motor sube y baja todo el eje X.
- **Cómo:**
  1. Con la impresora encendida, mové el cabezal hasta el limpiador de purga.
  2. Aplicá grasa a lo largo de la zona de trabajo de ambos husillos.
  3. Subí y bajá el eje X a mano (con cuidado) o desde el menú para repartirla.
  4. Sacá el sobrante, sobre todo cerca de las tuercas.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** Grasa solo acá y en las ruedas del extrusor. Capa fina. Ubicación aproximada en el modelo.

#### Motores del eje Z _(Z-axis stepper motors)_
- **Producto:** Electrónica (sin líquidos) · pieza interna (no se ve de afuera) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Giran los husillos para subir y bajar el eje X.
- **Cómo:**
  1. Con la impresora apagada, sacale el polvo con pincel o aire.
  2. Revisá los cables.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** No los lubriques. Ubicación aproximada.

#### Carros del eje Z _(Z carriages)_
- **Producto:** NO lubricar
- **Qué hace:** Son los bloques oscuros que sostienen el riel X y suben y bajan por las columnas.
- **Cómo:**
  1. Con trapo seco, limpiá los bloques y sacá el polvo acumulado.
  2. Si notás juego, no ajustes: consultalo antes.
- **Cada cuánto:** Cada mes.
- **Ojo:** No lubriques estos bloques.

### Eje X (riel)

#### Riel lineal del eje X _(X-axis linear rail)_
- **Producto:** Aceite de lubricación
- **Qué hace:** Es el riel de acero con la tira negra por el que se desliza el cabezal de izquierda a derecha.
- **Cómo:**
  1. Con el cabezal a un costado (equipo apagado), sacá con pinza grumos e hilos de filamento.
  2. Limpiá la mugre del riel con un trapo sin pelusa.
  3. Poné aceite de lubricación en el riel.
  4. Deslizá el cabezal de lado a lado para repartir el aceite y sacá el sobrante.
- **Cada cuánto:** Una vez por mes.
- **Ojo:** PROHIBIDO usar grasa en el riel X. Solo aceite, y poco.

#### Correa del eje X _(X-axis belt)_
- **Producto:** NO lubricar · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Mueve el cabezal de izquierda a derecha.
- **Cómo:**
  1. Sacale el polvo con pincel seco.
  2. La impresora avisa cuando hay que tensarla; se ajusta con el tornillo tensor del eje X.
- **Cada cuánto:** Cuando la impresora avise.
- **Ojo:** Nunca aceite ni grasa. Ubicación aproximada.

#### Cubierta izquierda y polea guía del X _(Left cover and X idler pulley)_
- **Producto:** Aceite de lubricación · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Del lado izquierdo está la polea de reenvío de la correa del X.
- **Cómo:**
  1. Sacá el limpiador de purga y la cubierta izquierda con la llave hexagonal.
  2. Poné una gota de aceite cuando la correa se salga del borde de la polea guía.
  3. Si hace ruido, aceitá también el eje de la polea.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** Solo aceite. Ubicación aproximada.

#### Motor y bloque derecho del eje X _(X-axis motor and right block)_
- **Producto:** Electrónica (sin líquidos) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** En el extremo derecho está el bloque blanco con rejilla; ahí va el motor que mueve la correa del X.
- **Cómo:**
  1. Con la impresora apagada y fría, sacale el polvo de la rejilla con pincel o aire.
- **Cada cuánto:** Cada 3 meses.
- **Ojo:** No lo lubriques ni le eches líquidos. Ubicación aproximada.

### Cabezal de impresión

#### Cabezal (carcasa y ducto de aire) _(Toolhead shell and air duct)_
- **Producto:** Limpiar en seco
- **Qué hace:** La carcasa blanca protege el hotend y guía el aire de los ventiladores hacia la pieza y el disipador.
- **Cómo:**
  1. Con la impresora apagada y fría, soplá el polvo de la carcasa y las rejillas con aire o pincel.
  2. Sacá las pelusitas de filamento del ducto.
- **Cada cuánto:** Cada mes.
- **Ojo:** No uses líquidos sobre el cabezal.

#### Extrusor (ruedas y engranaje) _(Extruder)_
- **Producto:** Grasa
- **Qué hace:** Empuja el filamento hacia el hotend. Las ruedas muerden el filamento y lo hacen avanzar.
- **Cómo:**
  1. Solo cuando suba el polvo, subextruya o se tape: sacá la tapa frontal y el conjunto de ruedas.
  2. Sacá restos con pinza y soplá el polvo con aire.
  3. Las ruedas del extrusor llevan grasa (el único lugar del cabezal).
  4. Si el engranaje o el rodamiento fallan, se reemplaza el conjunto.
- **Cada cuánto:** Cuando subextruya o se trabe.
- **Ojo:** Poca grasa. Que no caiga sobre el filamento ni el sensor.

#### Cortador de filamento _(Filament cutter)_
- **Producto:** Limpiar en seco
- **Qué hace:** Corta el filamento en los cambios (por ejemplo con el AMS Lite). Tiene una hoja que se desgasta.
- **Cómo:**
  1. Sacá el bloque de presión con la llave hexagonal y mirá la hoja.
  2. Si está dañada, se reemplaza el cortador.
- **Cada cuánto:** Revisá la hoja cada 3 rollos de PLA, ABS o PETG.
- **Ojo:** Cuidado con la hoja afilada.

#### Sensor de filamento _(Filament sensor board)_
- **Producto:** Electrónica (sin líquidos) · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Detecta si hay filamento y si se cortó o se trabó.
- **Cómo:**
  1. Solo si da falsas alarmas: sacá el soporte inferior, desatornillá el sensor y soplá los restos.
- **Cada cuánto:** Solo ante falsas alarmas.
- **Ojo:** No tires demasiado del cable de conexión. Ubicación aproximada.

#### Hotend (calefactor con funda de silicona) _(Hotend (heater and silicone sock))_
- **Producto:** Alcohol
- **Qué hace:** Calienta y funde el filamento antes de que salga por la boquilla. La funda de silicona naranja lo aísla.
- **Cómo:**
  1. Con el hotend frío (por debajo de 60 °C), sacá la funda y el hotend siguiendo la guía de Bambu.
  2. Limpiá el calefactor con un trapo sin pelusa humedecido en alcohol. Si hay residuo pegado, subí a 80 °C para ablandarlo.
  3. Volvé a poner la funda siempre, o pueden aparecer avisos de temperatura.
- **Cada cuánto:** Cada mes.
- **Ojo:** Usá guantes. La funda de silicona se reemplaza si se daña.

#### Boquilla (nozzle) _(Nozzle)_
- **Producto:** Se limpia en caliente
- **Qué hace:** Es la punta por donde sale el filamento fundido. Su diámetro define el detalle.
- **Cómo:**
  1. Con la boquilla caliente, sacá con pinza los restos que se vean.
  2. Si está gastada o pierde, se reemplaza el hotend.
- **Cada cuánto:** Cuando veas restos.
- **Ojo:** No la toques con los dedos. Nada de líquidos.

#### Ventilador de capa _(Part cooling fan)_
- **Producto:** Limpiar en seco
- **Qué hace:** Enfría la pieza que se está imprimiendo para que el filamento solidifique rápido.
- **Cómo:**
  1. Con la impresora apagada y fría, revisá el ducto y sacá el polvo y los restos con pinza o aire.
- **Cada cuánto:** Cada semana.
- **Ojo:** No lo aceites.

#### Ventilador del hotend _(Hotend cooling fan)_
- **Producto:** Limpiar en seco
- **Qué hace:** Enfría la parte superior del hotend para que el filamento no se ablande antes de tiempo.
- **Cómo:**
  1. Sacá el hotend, revisá el ducto de aire y limpialo con pinza o aire.
- **Cada cuánto:** Cada semana.
- **Ojo:** Si se frena o suena raro, se cambia.

#### Limpiador de purga _(Purge wiper)_
- **Producto:** Limpiar en seco · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Es donde la boquilla se frota y se descarta el filamento sobrante antes de imprimir.
- **Cómo:**
  1. Desacoplá el cabezal del limpiador y sacá los desperdicios con pinza.
  2. Soplá los restos con aire.
  3. Si está deformado, se reemplaza.
- **Cada cuánto:** Cuando se acumulen desechos o se deforme.
- **Ojo:** Ubicación aproximada en el modelo.

### AMS Lite

#### AMS Lite (sistema multicolor) _(AMS Lite)_
- **Producto:** Limpiar en seco · ⚠ ubicación aproximada en el modelo, sin confirmar
- **Qué hace:** Sostiene hasta cuatro rollos y los alimenta de a uno al cabezal por el tubo PTFE. Permite imprimir con varios colores.
- **Cómo:**
  1. Con la impresora apagada, sacale el polvo con trapo seco o pincel.
  2. Revisá que los rollos giren libres y que el tubo no esté doblado.
  3. Soplá el polvo de filamento de los rodillos de alimentación con aire.
- **Cada cuánto:** Cada mes.
- **Ojo:** No lo lubriques. Modelo muy simplificado y de ubicación aproximada: la guía oficial de Bambu del AMS Lite tiene el detalle.
