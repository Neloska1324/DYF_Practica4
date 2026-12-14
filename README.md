Versión de Unreal Engine: 5.8.4

Versión de Meta XR Plugin: 1.207.0

Minijuego Dianas: El usuario agarra la pistola situada sobre la mesa y dispara a dos dianas de madera. Una diana permanece estática y la otra se mueve lateralmente, para practicar el apuntado y el disparo en realidad virtual.

Ficha de diseño

Nombre de la mecánica: Práctica de tiro a dianas VR.

Acciones que enseña y orden: Primero, localizar y agarrar la pistola con el mando derecho; después, orientar el mando para apuntar y pulsar el gatillo para disparar. Por último, practicar el disparo contra una diana estática y otra móvil.

Comunicación sin instrucciones: La pistola se coloca a la vista sobre la mesa y las dianas invitan a disparar. La diana estática permite practicar primero; la diana móvil añade dificultad cuando el usuario ya ha probado el disparo.

Feedback y recompensa: Al recibir el impacto, la diana se inclina hacia atrás, permanece caída durante 5 segundos y vuelve a su posición inicial. La caída de la diana proporciona una respuesta visual inmediata al acierto.

Duración estimada: Entre 3 y 5 minutos.

Paso del tutorial a la experiencia principal: Cuando el usuario haya conseguido disparar a la diana estática y a la móvil, se considera que ha practicado el agarre, el apuntado y el disparo, y puede continuar a la experiencia principal.


Controles

| Acción | Control |
| --- | --- |
| Agarrar la pistola | Mantener pulsado el botón "U". |
| Soltar la pistola | Soltar el botón de agarre "U". |
| Disparar | Pulsar el gatillo del mando derecho. |

Créditos de modelos 3D

| Elemento | Autor | Fuente | Licencia |
| --- | --- | --- | --- |
| Dianas de madera (“Wooden target 02”) | Simple Assets Store | [Fab - Wooden target 02](https://www.fab.com/listings/4cd7cd73-1e89-4b81-b9cc-3f14e08ea675) | Licencia estándar de Fab. |
| Pistola y elementos del entorno VR | Epic Games | Plantilla Virtual Reality de Unreal Engine | Licencia de contenido de Unreal Engine. |

Valores finales de la mecánica

| Elemento | Propiedad | Valor |
| --- | --- | --- |
| Diana | Tiempo de inclinación | 0,4 s |
| Diana | Tiempo caída antes de volver | 5 s |
| Diana móvil | Desplazamiento lateral | 200 unidades en el eje Y |
| Diana móvil | Duración de un ciclo de ida y vuelta | 4 s |
| Diana | Simulación de física | Mediante Blueprint Timeline. |
