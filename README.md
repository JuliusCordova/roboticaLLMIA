# LLMia · Robot explorador

Prototipo universitario de robótica móvil de la UPN. El firmware base de la ESP32-CAM sirve una interfaz web local para ver la cámara, controlar el robot y consultar la distancia frontal. El proyecto contempla integrar Gemini para describir el entorno a partir de imágenes capturadas por el robot.

## Demostración física — 24 de noviembre de 2026

![LLMia con carrocería decorada, Android y equipo](docs/evidencias/2026-11-24/IMG_3019.jpeg)

Se incorporan **cinco fotos originales y un video completo comprimido** de la demostración de LLMia con Android y la integración con Gemini en Vertex AI reportada por el operador. Ver [galería, video y punto de control](docs/evidencia-integracion-android-gemini-2026-11-24.md). Las mediciones y pruebas repetidas de aceptación siguen pendientes de registro.

## Estado de la demo — 20 de noviembre de 2026

Julius decidió conservar la **demo 0.3 reportada funcionando** y dejar las mejoras para una fase posterior. Su código queda preservado en [demo/v0.3](https://github.com/JuliusCordova/roboticaLLMIA/tree/demo/v0.3).

La base incluye control Android, cámara, distancia frontal, Google/Firebase, puente con sesión automática y preguntas sobre la foto actual con Gemini. **Contexto conversacional y búsqueda automática con cámara (0.4) quedan pendientes de aceptación física y de confirmar su despliegue.** No se da por implementada navegación hacia objetos o animales.

Consultar el [punto de control de cierre](docs/PUNTO_DE_CONTROL_2026-11-20_CIERRE_DEMO.md) antes de retomar. El estado de revisión e imagen activos de Cloud Run debe comprobarse; este cierre no realiza despliegues ni rollback.

## Panel y backend de la FAST DEMO

El [panel React](frontend/README.md) y el [backend local con simulador](backend/README.md) permiten probar el flujo de captura y descripción. El [runbook de Cloud Run](infra/README.md) prepara el despliegue en el proyecto compartido `proyectopersonal-480420`, con recursos de LLMia separados y acceso por Firebase Auth. El despliegue en Cloud Run y una inferencia con Gemini sobre una imagen simulada ya fueron verificados; ver [bitácora de integración](docs/progreso-integracion-2026-11-10.md). La conexión directa de la ESP32-CAM a Internet sigue pendiente; el flujo real mediante puente Android fue reportado funcionando posteriormente (ver el punto de control de cierre). El alcance y los criterios de aceptación están en la [especificación PA-SDD](specs/SPEC.md).

## Clasificación de componentes para el informe final

Ver la [clasificación funcional de LLMia y las tres fotografías de la explicación del profesor](docs/clasificacion-componentes-informe-final.md): adquisición, control, potencia, actuación y comunicación, con los subsistemas de Android, IA, autenticación, alimentación y estructura.

## Montaje del prototipo

### Carrocería de cartulina — 21 de noviembre de 2026

![LLMia con la carrocería negra tipo Rover científico](docs/evidencias/llmia-carroceria-2026-11-21-superior-frontal.jpg)

Cubierta negra instalada sobre el chasis de madera, con cámara y sensor frontal descubiertos. Los logos y las franjas amarillas aún están pendientes de colocación en estas fotos. Ver [las dos vistas y el punto de control del montaje](docs/carroceria-rover-2026-11-21.md).

![Prototipo LLMia con la ESP32-CAM montada en el chasis, la placa de control de motores y el sensor ultrasónico frontal](docs/evidencias/llmia-montaje-2026-11-10.jpg)

*Evidencia del montaje físico del 10 de noviembre de 2026.*

| Componente | Función |
| --- | --- |
| ESP32-CAM con módulo de cámara | Captura imágenes y sirve la interfaz web por Wi‑Fi. |
| Controlador de motores tipo L298N | Controla el sentido de giro de los motores de tracción. |
| Sensor ultrasónico frontal | Mide la distancia a obstáculos. |
| Microservo frontal | Permite orientar el elemento montado en su brazo. |

### Vista inferior del chasis

![Vista inferior de LLMia con los motorreductores, los módulos de alimentación, el portapilas y la rueda giratoria](docs/evidencias/llmia-vista-inferior-2026-11-10.jpg)

| Componente visible | Función |
| --- | --- |
| Dos motorreductores DC tipo TT | Accionan las ruedas laterales. |
| Rueda giratoria de apoyo | Sostiene el chasis y acompaña los giros. |
| Portapilas con dos celdas cilíndricas | Aloja las celdas que alimentan el prototipo. |
| Dos módulos convertidores DC-DC | Acondicionan la alimentación. Los voltajes de salida y la asignación de cada módulo quedan por verificar en el prototipo. |

## Primera prueba desde el celular

1. Configura la contraseña Wi‑Fi en una copia local del [firmware](firmware/LLMia/LLMia.ino), carga el programa en la ESP32-CAM y abre el monitor serie a 115200 baudios.
2. Conecta el celular a la red Wi‑Fi `Carrito_CAM`. Si el celular avisa que la red no tiene internet, mantén la conexión a esa red.
3. Abre en el navegador la IP indicada en el monitor serie. En la pantalla principal, verifica la vista de cámara. Abre también la ruta `/capture` de esa misma IP para comprobar que devuelve una imagen.
4. Cambia el objeto frente a la cámara y vuelve a cargar `/capture`. La prueba se cumple si la nueva imagen muestra el cambio.

**Estado del avance.** El montaje está documentado con vistas superior e inferior. El operador confirmó la imagen real desde `/capture` conectado a `Carrito_CAM`. Gemini respondió a una captura del simulador en Cloud Run, pero la integración ESP32-CAM → Cloud Run todavía está pendiente. La rama de integración agrega Wi-Fi AP+STA opcional; ver [guía](firmware/LLMia/WIFI_SETUP.md).

## App Android de control y puente

El código de la app se encuentra en [android/](android/README.md), versión 0.2.1. Usa Wi-Fi local para conducir y datos móviles para Cloud Run, según ADR-02. Incluye correcciones de órdenes ambiguas, STOP y ciclo de vida, más pruebas automatizadas. Ver [validación y pruebas físicas pendientes](docs/android-v021-validation.md). La incorporación del código no acredita todavía la conexión de extremo a extremo con un Android físico.

