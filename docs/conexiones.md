## 🔌 Diagrama de Conexiones (Pinout)

Para replicar este proyecto, realiza las siguientes conexiones en el Arduino UNO:

| Componente | Pin Arduino | Descripción |
| :--- | :---: | :--- |
| **Módulo Bluetooth (HC-05)** | RX: 0 / TX: 1 | Pines de comunicación Serial (Cruzados: RX->TX, TX->RX) |
| **Relé (Luz 220V)** | Pin 13 | Activo en HIGH (Se recomienda usar transistor si es relé desnudo) |
| **Motor DC (Ventilador)** | Pin 12 | Conectado mediante Transistor 2N2222 o Driver L293D |
| **Servo Puerta Principal** | Pin 9 | Señal PWM (Cable naranja/amarillo del servo) |
| **Servo Portón Garage** | Pin 10 | Señal PWM |
| **Alimentación** | 5V / GND | Fuente externa recomendada para los Servos y Motor |

## 📐 Esquema del Sistema

```mermaid
graph TD;
    Android[📱 App Android] -- "Bluetooth (inalámbrico)" --> HC05[📡 Módulo HC-05];
    HC05 -- "Serial RX/TX" --> Arduino[🤖 Arduino Uno];
    
    Arduino -- "Pin 13" --> Rele["💡 Relé 220V (Luz)"];
    Arduino -- "Pin 12" --> Motor["💨 Motor DC (Ventilador)"];
    Arduino -- "Pin 9" --> Servo1[🚪 Servo Puerta];
    Arduino -- "Pin 10" --> Servo2[🚗 Servo Garage];
    
    style Android fill:#a2fca2,stroke:#333,stroke-width:2px;
    style Arduino fill:#3670A0,stroke:#333,stroke-width:2px,color:#fff;
    style Rele fill:#ffdd54,stroke:#333;
```
