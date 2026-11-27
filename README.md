# 🏠 Casa Inteligente

### Arduino · Bluetooth · App Android con comandos de voz

[![Casa Inteligente](https://angeltarcaya.vercel.app/assets/img/projects/smart-home.webp)](https://github.com/angeltarcayadev/smart-home-project)

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=flat-square&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-Arduino_IDE-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![App_Inventor](https://img.shields.io/badge/App_Inventor-Android-F7A000?style=flat-square&logo=android&logoColor=white)
[![Stars](https://img.shields.io/github/stars/angeltarcayadev/smart-home-project?label=estrellas&style=flat-square)](https://github.com/angeltarcayadev/smart-home-project)

Sistema de domótica hecho como **proyecto final del Bachiller en Robótica y Programación**. Una app Android, con botones y **comandos de voz**, controla por Bluetooth la luz de 220 V, un ventilador y dos servos que abren la puerta y el portón del garage.

> 🗣️ "Abrir garage", "Encender luz": la app traduce la voz en una letra y el Arduino la ejecuta al instante.

> ⚠️ Maneja 220 V: leé la sección de seguridad antes de replicarlo.

## Miralo

[![Portafolio](https://img.shields.io/badge/Ver_en-mi_portafolio-E02D2D?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=101010)](https://angeltarcaya.vercel.app/proyectos/smart-home/)
[![Código](https://img.shields.io/badge/C%C3%B3digo-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white&labelColor=101010)](Arduino_Code/smart_home.ino)

## 🚀 Qué hace

| Función | Componente | Comandos |
| :--- | :--- | :---: |
| Luz principal (220 V) | Módulo relé | `A` prende · `B` apaga |
| Ventilación | Motor DC | `C` prende · `D` apaga |
| Puerta principal | Servo | `E` abre · `F` cierra |
| Portón del garage | Servo | `G` abre · `H` cierra |

La app manda una letra por Bluetooth y el Arduino la ejecuta al instante (protocolo serial a 9600 baudios).

## 📐 Esquema

```mermaid
graph TD;
    Android["📱 App Android"] -- Bluetooth --> HC05["📡 Módulo HC-05"];
    HC05 -- "Serial RX/TX" --> Arduino["🤖 Arduino Uno"];
    Arduino -- "Pin 13" --> Rele["💡 Relé · luz 220 V"];
    Arduino -- "Pin 12" --> Motor["💨 Motor DC · ventilador"];
    Arduino -- "Pin 9" --> Servo1["🚪 Servo · puerta"];
    Arduino -- "Pin 10" --> Servo2["🚗 Servo · garage"];
```

## 🔌 Conexiones

| Componente | Pin Arduino | Notas |
| :--- | :---: | :--- |
| Bluetooth HC-05 | RX 0 / TX 1 | Cruzados: RX del Arduino → TX del módulo y viceversa |
| Relé (luz 220 V) | 13 | Activo en HIGH |
| Motor DC (ventilador) | 12 | A través de un transistor 2N2222 o un driver L293D |
| Servo puerta | 9 | Señal PWM |
| Servo garage | 10 | Señal PWM |
| Alimentación | 5V / GND | Conviene una fuente externa para los servos y el motor |

## 🛠️ Hardware y software

- Arduino Uno, módulo Bluetooth HC-05, módulo relé de 5 V, 2 servos (SG90 / MG995) y un motor DC con su driver.
- Código en C++ con la librería `Servo` (Arduino IDE).
- App Android hecha con MIT App Inventor.

## ▶️ Cómo cargarlo

1. Abrí [`Arduino_Code/smart_home.ino`](Arduino_Code/smart_home.ino) en el Arduino IDE.
2. **Desconectá el HC-05 de los pines 0 y 1** mientras subís el programa (comparten el puerto con el USB) y volvé a conectarlo después.
3. Elegí la placa **Arduino Uno** y subí el código.
4. Emparejá el teléfono con el HC-05 (la clave suele ser `1234`) y conectate desde la app.

## ⚠️ Seguridad

Este proyecto maneja **220 V**, que pueden causar lesiones graves. Si lo replicás, hacé las conexiones de 220 V **sin corriente**, aislá todos los bornes del relé y, si no tenés experiencia con instalaciones eléctricas, probalo primero con una lámpara de 12 V o pedí ayuda a alguien que sepa.

## Autor

**Angel Eduardo Tarcaya** · Desarrollador web · Datos e IA · Jujuy, Argentina

[![Portafolio](https://img.shields.io/badge/Portafolio-angeltarcaya.vercel.app-E02D2D?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=101010)](https://angeltarcaya.vercel.app/proyectos/smart-home/)
[![GitHub](https://img.shields.io/badge/GitHub-angeltarcayadev-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=101010)](https://github.com/angeltarcayadev)
[![Email](https://img.shields.io/badge/Email-angeltarcaya.dev@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=101010)](mailto:angeltarcaya.dev@gmail.com)

Licencia [MIT](LICENSE).
