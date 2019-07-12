# Bienvenido a la wiki del Proyecto para el curso Gestión de Proyectos con Arduino
![](https://raw.githubusercontent.com/fonzacity/proyecto-curso-arduino/master/proyecto/montaje.jpg)
## Objetivo
Este pequeño proyecto es una maqueta del control vía WiFi de una pequeña instalación domótica.
El enfoque es fundamentalmente didáctico, por ejemplo para la aplicación en un Módulo de Instalaciones Domóticas. COn este enfoque puede servir como introducción o profundización a varias áreas:
- Sensores, actuadores y sistemas de control.
- El entorno de desarrollo de Arduino (y sus placas de desarrollo compatibles).
- Lenguaje html
- Comunicación WiFi
## Elementos
La instalación consta de los siguientes sensores y actuadores:
- Detector de presencia: HC-SR501
- Detector de temperatura y humedad: Sensor DHT11 en circuito KY-015
- Circuito de control del alumbrado: Se simula mediante el encendido y apagado de un LED
- Alarma de intrusión: Se simula mediante un buzzer activo
- Calefacción: Se simula mediante el encendido y apagado de un LED
## Justificación de la solución
Los principales motivos para la elección de los materiales empleados en este proyecto son su versatilidad, la facilidad de compra, y su bajo precio. Son elementos todos ellos accesibles en cualquier tienda de electrónica o por internet.
 
## Funcionamiento del sistema


Justificación de la elección de la placa, medio de comunicación, componentes, sensores, etc…
Justificación de la elección de librerías y documentación de su uso
Justificación # del software usado
Diagrama de flujo como documentación de firmware y luego su uso en la fase de testeo
Lista de materiales, datasheet, enlaces y precios
Presupuesto
Cálculo de horas de trabajo
Esquemáticos y otra documentación del montaje (Fritzing)
Descripción del software utilizado
Descripción herramientas utilizadas
Descripción de los pasos y las diferentes fases de desarrollo
Videos y demos
Test realizados para comprobar las funcionalidades del proyecto (análisis funcional)
## Presupuesto
- ESP8266 ESP-12F ESP-12E WIFI CP2102 NodeMCU / 1.33 €
- Sensor de temperatura y humedad KY-015 DHT-11 DHT1 / 0.73 €
- Sensor de presencia PIR HC-SR501 / 0.73 €
- Zumbador activo 5 V / 0.95 € (10 unidades)
- Resistencias de 470 ohm / 0.60 € (20 unidades)
- LEDs rojos / 3.13 € (60 unidades)
- Placa de prototipos + Cables / 3.58 €

TOTAL = 11.05 € 
## Mejoras al proyecto
Sin duda alguna, este proyecto puede tomarse como punto inicial para un desarrollo posterior mucho mayor: 
- Añadiendo más sensores y actuadores.
- Implementación de verdaderas lámparas y sistemas de calefacción mediante el control de relés, en lugar de su simulación mediante LEDs.
- Añadir pantallas táctiles para el control del sistema.
- Mejorando la presentación de la página web con la que se controla el sistema.
- Sustituyendo dicha página por una aplicación móvil.
- Mejorando la funcionalidad y posibilidades del sistema de control domótico. 