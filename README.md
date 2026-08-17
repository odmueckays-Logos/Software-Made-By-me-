# 🔋 Simulador y Tester de Batería (Battery Drainer)

Una herramienta de escritorio para Windows diseñada para someter la batería de tu laptop a pruebas de estrés. El programa simula acciones y cargas de trabajo reales del usuario, ideal para realizar mediciones de rendimiento, verificar la salud de la batería y medir tiempos de autonomía bajo diferentes escenarios de uso.

## 🚀 Características Principales

*   **Simulación de Usuario:** Replica el comportamiento real de un usuario (movimientos de ratón, pulsaciones de teclas) para evitar el reposo del sistema.
*   **Prueba de Estrés (Stress Test):** Mantiene tu equipo activo generando cargas de trabajo para acelerar el consumo de la batería de forma controlada.
*   **Monitoreo Continuo:** Permite observar el ciclo de descarga completo de tu computadora.
*   **Listo para Usar (Portable):** Distribuido como un archivo ejecutable (`.exe`) independiente, sin necesidad de instalar lenguajes de programación o dependencias adicionales.

## ⬇️ Descarga e Instalación

Al ser una aplicación portable, no requiere instalación:

1. Ve a la sección de **[Releases](../../releases)** de este repositorio.
2. Descarga la última versión del archivo `TesterBateria.exe`.
3. Guarda el archivo en la carpeta de tu preferencia (ej. Escritorio).

## 💻 Uso

Para iniciar la prueba de descarga de batería:

1. **Desconecta** tu laptop de la corriente alterna (cargador).
2. Haz doble clic sobre el archivo `TesterBateria.exe`.
3. *(Opcional)* Si Windows o tu antivirus muestran un aviso de seguridad (SmartScreen), selecciona "Más información" y luego "Ejecutar de todas formas".
4. Sigue las instrucciones en pantalla para comenzar la prueba.

> **⚠️ Advertencia Importante:** Este ejecutable mantendrá tu computadora bajo actividad constante para agotar la batería. Asegúrate de guardar todos tus documentos importantes antes de iniciar, ya que el equipo eventualmente se apagará cuando se quede sin energía.

## 📊 ¿Cómo funciona?

El programa previene que Windows entre en modo de suspensión o apague la pantalla interactuando con las APIs del sistema y simulando actividad continua. De esta manera, simula un uso ininterrumpido hasta vaciar la batería.

## 🤝 Contribuciones

Si tienes alguna idea para mejorar la herramienta, siéntete libre de abrir un *Issue* o hacer un *fork* del repositorio y enviar un *pull request*.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - mira el archivo [LICENSE](LICENSE) para más detalles.
