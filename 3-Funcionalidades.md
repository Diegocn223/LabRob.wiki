***
# Pruebas

### LED RGB &nbsp; [[Sub_Led](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_led)]<br>
![image](https://github.com/user-attachments/assets/9dadeb9f-c314-4a41-ba29-f75f91260e66)

### Batería &nbsp; [[Sub_Bateria](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_bateria)/[Sub_Led](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_led)]<br>
Si la batería da más de 11.5v, la luz estará azul (2),  si está entre 1.5v y 1.2 v, rojo (8) y  si baja de ese límite, rojo parpadeante (9)<br>
![image](https://github.com/user-attachments/assets/4daa5c47-a2cf-4157-b735-c91f2c521594)

### Motores &nbsp; [[Sub_Motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_motores)]
![image](https://github.com/user-attachments/assets/12542755-bfdd-40b6-b606-fde388b0a69f)

### Encoders &nbsp; [[Sub_Encoders](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_encoders)]
![image](https://github.com/user-attachments/assets/3862b792-5157-4826-9b34-f9db7f02aabd)

### Laseres &nbsp; [[Sub_Laser](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_laser)]
![image](https://github.com/user-attachments/assets/5215495b-38e8-41fb-b9b1-3ddccf0cbae7)

### IMU
![image](https://github.com/user-attachments/assets/d16b17a9-24ff-416c-b992-7f3dd8065c66)

### Test_I2C &nbsp; [[Sub_Laser](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/3-Funcionalidades#sub_laser)]<br>
Para comprobar que todo el bus I2C funciona correctamente simultáneamente<br>
![image](https://github.com/user-attachments/assets/9d69160e-f863-4497-810f-ef4e77b39b70)



***
# Subsistemas

### Sub_Led<br>
Uso de un bus de 4 bits, corresponden con Rojo-Verde-Azul-Parpadeo respectivamente.

0000 (&nbsp;&nbsp;0) --> Apagado &emsp; 0001 (&nbsp;&nbsp;0) --> Apagado<br>
1000 (&nbsp;&nbsp;8) --> Rojo &emsp;&emsp;&emsp; 1001 (&nbsp;&nbsp;9) --> Rojo parpadeante<br>
1100 (12) --> Amarillo &emsp;&nbsp; 1101 (13) --> Amarillo parpadeante<br>
0100 (&nbsp;&nbsp;4) --> Verde &emsp;&emsp;&nbsp;&nbsp; 0101 (&nbsp;&nbsp;5) --> Verde parpadeante<br>
0110 (&nbsp;&nbsp;6) --> Celeste &emsp;&nbsp;&nbsp;&nbsp; 0111 (&nbsp;&nbsp;7) --> Celeste parpadeante<br>
0010 (&nbsp;&nbsp;2) --> Azul &emsp;&emsp;&emsp; 0011 (&nbsp;&nbsp;3) --> Azul parpadeante<br>
1010 (10) --> Lila &emsp;&emsp;&emsp;&nbsp;&nbsp; 1011 (11) --> Lila parpadeante<br>
1110 (14) --> Blanco &emsp;&emsp; 1111 (15) --> Blanco parpadeante<br>


![image](https://github.com/user-attachments/assets/708e8dfa-e96e-4a21-afdc-06ff41717564)

### Sub_Bateria<br>
Como no encontré ningún datasheet del elemento (imagino que por su sencillez) analicé los valores que daba comparándolos con un voltímetro para analizar cuan lineal era y que transformación debía hacer a las mediciones.
![image](https://github.com/user-attachments/assets/a191149d-6710-4fd9-b4f9-a5a2b5a565fb)
![image](https://github.com/user-attachments/assets/65f435f2-bafa-4ba9-bc71-e615b03013bb)

![image](https://github.com/user-attachments/assets/3789866e-9a61-48aa-98ec-7d75e9664625)

### Sub_Motores
Se incluyeron las ganancias al principio pretendiendo ajustar desviaciones debido a que un motor gire más rápido que otro por fallos de fabricación e imperfecciones de montaje. No obstante, tras varios ensayos se determinó que la desviación no es lineal respecto la velocidad. La rueda derecha, por lo general tiende a girar más rápido que la derecha. Conforme aumenta la velocidad esta desviación disminuye y a máxima velocidad el Piero va completamente recto. De este modo se ha optado por no modificar la ganancias (en algunos ejemplos como [AvanzaBaldosas](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/4-Identificaci%C3%B3n-y-An%C3%A1lisis#avanza-baldosas) se modifica externamente para el caso específico).
![image](https://github.com/user-attachments/assets/5a596aa7-2bf3-4a66-bc22-c2aa0523084a)


### Sub_Encoders
&emsp; **Rueda Grande (diseño)**<br>
Las ruedas grandes tienen un diámetro de 16cm.<br>
Al presentar engranajes reductores, se multiplican el número de ticks por vuelta: 3850 ticks.
![image](https://github.com/user-attachments/assets/a7ddab80-22ff-4523-b0d8-ceebaa0cc096)
&emsp; **Rueda Pequeña (original)**
![image](https://github.com/user-attachments/assets/906a3583-1eb7-4426-b2dd-428239e36cbe)


### Sub_Laser<br>
Modificado un poco el código.<br>
- Cambiamos la dirección a todos los sensores (Izquierda => x41, Centro => x42, Derecha => x43)
- Añadido un tercer sensor: Centro <br>(Aunque se encuentra comentado debido a que se rompió, XSHUT respectivo puesto a '0')

Además se intento añadir un bucle for que iterase sobre 10 mediciones para hacer la media y obtener una medida mucho más robusta. El problema está en que esto demora mucho la salida de valores (el sensor no puede dar valores más rápido de 0.01 segundos). Esto causa que el sistema se bloque en ciertas partes o retarde todo. Por ejemplo en el caso del Led, hace que parpadee más lento.
![image](https://github.com/user-attachments/assets/1c598b91-ee8e-4207-b5b9-c42e5fde7864)

Codigo:

![image](https://github.com/user-attachments/assets/6da044f5-8051-42ea-9f0b-06f058c6b5da)
![image](https://github.com/user-attachments/assets/2f046c99-ac79-4bd9-905b-e60713b4bff5)
![image](https://github.com/user-attachments/assets/e5197e9e-d1d5-4c7e-83d2-3ec21fa9bc4e)
![image](https://github.com/user-attachments/assets/93ab5da9-8e93-424a-a531-03b6606f944b)

***
<br><br><br><br><br><br><br><br><br><br>

***
# Piero 06
***
### Infrarrojos
Este modelo solo se realizo para comparar y encontrar la mejor configuración de la LUT (la del medio, con pocos puntos).
![image](https://github.com/user-attachments/assets/0e3b469b-85d6-4028-84de-e2daf3897b6e)

### Sub_IR
![image](https://github.com/user-attachments/assets/499088c9-a960-42ea-a096-872a2f590aef)

### Sub_Encoders_Piero6
![image](https://github.com/user-attachments/assets/a8f27557-9194-479c-a6e7-53324f2ea9bb)

Codigo:

![image](https://github.com/user-attachments/assets/871345a9-4ec7-46a3-93fa-277e0a6d645e)
![image](https://github.com/user-attachments/assets/0e8f298c-2539-4672-b45e-4499733350f3)
![image](https://github.com/user-attachments/assets/dcae81d5-0f78-4a08-96b9-26fd894c5b3b)
![image](https://github.com/user-attachments/assets/9e277f2e-f1e1-4795-aec7-c98d776c7b17)
![image](https://github.com/user-attachments/assets/d42c865c-9f86-4b68-bea4-c71d9e66d5e6)
![image](https://github.com/user-attachments/assets/b1318b8b-7c8c-4238-9a57-79f5c1ce44a5)
![image](https://github.com/user-attachments/assets/8a83ab16-e654-4124-89c1-4cb93d5124e9)
![image](https://github.com/user-attachments/assets/5f70310a-b58e-4929-abd1-4cc3adeccbcf)

