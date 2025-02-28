***
# Materiales

***

### Mecánica


**Chasis** --> Caja de madera<br>
<img src="https://github.com/user-attachments/assets/dcb43c34-9193-43af-bbc8-45b42dc0081d" width="300">

**Eje** --> Barra de acero<br>
<img src="https://github.com/user-attachments/assets/3c28cf96-40b6-4140-9786-46ed72f82d25" width="300">

**Patas** --> Brochetas<br>
<img src="https://github.com/user-attachments/assets/af69e155-f7c2-4ff9-8292-e51c9ef7c444" width="300">

**Ruedas y engranajes** --> Impresas en 3D<br>
![IMG20241223205232](https://github.com/user-attachments/assets/707bb375-483c-4f52-afef-f6bcf9d4e33c)<br>
Este diseño ha sido creado desde cero en Fusion específicamente para este proyecto:<br>
[![Design](https://github.com/user-attachments/assets/dcb7fa4a-e90c-4746-b5ad-34453c6e4ccb)](https://drive.google.com/file/d/1d7LD74u0V2iz_b8Gda3brU_v1BA8yxMm/view?usp=drive_link)
<--- Clicar en la foto para acceder al archivo

Para la creación de los engranajes se ha usado la utilidad "GF GEAR GENERATOR".

El calculo de los dientes se ha llevado a cabo con la intención de obtener un engrane de modulo 2 (en mm). De este modo, previendo las distancias y márgenes que puede tener cada engranaje, se estima el numero de dientes en 54 y 21 para la rueda grande y el engranaje motor correspondientemente, obteniendo una relación de transmisión de  54/21=2.57, lo que quiere decir que cada vuelta de la rueda, la motriz ha dado 2,57. Esto nos interesa ya que el encoder mide más pulsos para la misma distancia. La parte mala es que no puede ir tan rápido. Un inconveniente resulta que la relación de transmisión no es redonda, por lo que el número de pulsos por vuelta de la rueda grande no es exacto. Cada vuelta del engranaje mide 1503 pulsos, lo cual genera que una vuelta de la grande mida 3864.8571 pulsos. Esto se aproxima a 3865 en la simulación, al obtener la distancia recorrida.

En base a esto se sacan el resto de parámetros.

- Modulo: (M)
M = 2

- Dientes: (Z)
Z_grande = 54
Z_pequeña = 21

- Diámetro primitivo: (Dp=Z*M)
Dp_grande = 54*2=108 mm
Dp_pequeña = 21*2=42 mm

- Diámetro exterior: (De=Dp+2*M)
De_grande = 108+2*2 = 112 mm
De_pequeña = 42+2*2 = 46 mm

- Diámetro interior: (Di=Dp-2*1.25*M)
Di_grande = 108-2*1.25*2 = 103 mm
Di_pequeño = 46-2*1.25*2 = 37 mm

- Paso: (Pc=π*M)
Pc = 3.14*2 = 6.28 mm

- Grueso del diente: (S=Pc*19/40)
S = 6.28*19/40 = 0.3 mm

- Hueco del diente: (W=Pc*21/40)
W = 6.28*21/40 = 0.34 mm




<br><br><br><br>
***
### Electrónica

Arduino 2560<br>
![th](https://github.com/user-attachments/assets/8d4a2369-1309-4030-aa92-52005507cf64)
[Datasheet](https://github.com/user-attachments/files/18233917/MEGA-2560.PDF)


Motor 25GA370 con encoder [170rpm,12v] (x2)<br>
![](https://ae-pic-a1.aliexpress-media.com/kf/Sade4c4d53e7148ff942493d3c7493fc8W.jpg_300x300q75.jpg_.avif)
<img src="https://ae01.alicdn.com/kf/Sb45e0b026bc04bf89c47d6273effcce7W.jpg" width="300">
[Enlace de compra](https://es.aliexpress.com/item/1005006213989239.html?spm=a2g0o.order_list.order_list_main.37.79fc194dn0Z1Q1&gatewayAdapt=glo2esp)

Driver de potencia L298N<br>
![](https://github.com/user-attachments/assets/c822d011-0c23-48e4-9fd8-3ca936897a2c)
[Enlace de compra](https://es.aliexpress.com/item/1005006482087287.html?spm=a2g0o.order_list.order_list_main.26.79fc194dn0Z1Q1&gatewayAdapt=glo2esp)
&emsp;[Datasheet](https://github.com/user-attachments/files/18233702/L298.PDF)

Sensor de Voltaje<br>
![image](https://github.com/user-attachments/assets/492bd7ad-1885-4fe1-9a1f-f836ada85282)
[Enlace de compra](https://www.amazon.es/dp/B07DJ5TGL8?ref=ppx_yo2ov_dt_b_fed_asin_title)

Voltímetro-Amperímetro<br>
![image](https://github.com/user-attachments/assets/e41ebdb6-d5ed-4ffb-9e00-c2e16adf7258)
[Enlace de compra](https://es.aliexpress.com/item/1005007099698496.html?spm=a2g0o.order_list.order_list_main.27.79fc194dn0Z1Q1&gatewayAdapt=glo2esp)
&emsp;[Datasheet](https://cdn.shopify.com/s/files/1/1509/1638/files/AZ082_B_4-10_ES_B078TGKH2S_8bd4ee65-3df5-4d39-8bc2-5cd046703e03.pdf?v=1721038996)

Baterias 18650<br>
<img src="https://images.nexusapp.co/assets/96/21/32/28731124.jpg" width="300">
[Enlace de compra](https://www.nkon.nl/es/tenpower-inr18650-26me-2600mah-15a.html?___SID=U)

Sensor Laser vl53l0x (x3)<br>
<img src="https://cdn11.bigcommerce.com/s-yo2n39m6g3/images/stencil/1280x1280/products/1672/7391/productimg__42971.1646137062.jpg" width="300">
[Enlace de compra](https://es.aliexpress.com/item/1005005127057518.html?spm=a2g0o.order_list.order_list_main.17.79fc194dn0Z1Q1&gatewayAdapt=glo2esp)
&emsp;[Datasheet](https://github.com/user-attachments/files/18233831/VL53L0X.PDF)

Sensor IMU ING/MPU<br>
<img src="https://rukminim1.flixcart.com/image/1408/1408/learning-toy/g/h/v/robokits-triple-axis-accelerometer-gyro-mpu-6050-breakout-original-imae3ux6t2hrcz65.jpeg" width="300">
&emsp;[Datasheet](https://github.com/user-attachments/files/18233867/MPU-6000.PDF)

***
### Adicional
- Tornillos (2 x M4)
- Arandelas (2 grandes y dos pequeñas)
- Cables y conectores/pines
- Interruptor
- Led RGB y sus respectivas resistencias (3unidades x 330ohm)
- Protoboard para las pruebas
- Cargador de Baterías

***
***
# Proceso

* Colocación de motores<br>
![IMG20241102141553](https://github.com/user-attachments/assets/f96cc926-10f3-467a-b4f5-ddc1f7fc8920)
![IMG20241102143542](https://github.com/user-attachments/assets/6812ab59-f82d-48c5-989b-cc2bf855ad88)

* Inserción de pines<br>
![IMG20241103113723](https://github.com/user-attachments/assets/b57eb395-2f17-4fce-9e5a-7845bfc9c7b3)

* Inserción de Voltimetro-Amperímetro<br>
![IMG20241103135934](https://github.com/user-attachments/assets/725374b3-0ed5-41db-8f9a-c355a0d2e7f5)
![IMG20241103140059](https://github.com/user-attachments/assets/09902a7e-0520-4498-a162-aa78feabb72a)

* Conexión de alimentación (12v)<br>
Potapilas(+)-->Interruptor-->Sensores Voltaje-->Amperímetro-->Driver-->Potapilas(-)<br>
Más adelante nos tocará cambiarla, ya que el Voltímetro-Amperímetro no está bien conectado
(En vez de antes del Driver lo pondremos después)<br>
![IMG20241106221127](https://github.com/user-attachments/assets/ae483d09-9f62-4712-a10d-cdaa2599977c)

https://github.com/user-attachments/assets/8bb5c988-397f-4f57-b6c4-022bd388e5cf

* Interconexión de Sensores Laser<br>
Comparten los cables de Vin,GND,SCL y SDA. Un cable adicional para cada uno (XSHUT)<br>
![IMG20241108095937](https://github.com/user-attachments/assets/64fb8d47-b185-4280-bb94-d19c9544169c)
![IMG20241108100835](https://github.com/user-attachments/assets/2c9d5207-0da4-42e8-87f2-179c09607188)
![IMG20241108102341](https://github.com/user-attachments/assets/09de0af5-0416-40ef-8b0c-c12a3bdd5fbf)

* Fijación de Sensores (Silicona) y motores (Silicona y bridas)<br>
![IMG20241109021448](https://github.com/user-attachments/assets/2e868b57-ae08-4b32-b841-432a7e29a011)
![IMG20241109043618](https://github.com/user-attachments/assets/aa842fde-402a-4d8e-9ff1-61d2b1248b2d)

* Conexionado de encoders, PWM, Led, 5v y GND<br>
Los encoders y el led también están mal conectados (pines incompatibles)<br>
![IMG20241109092009](https://github.com/user-attachments/assets/62633a41-3908-46c6-8280-36bdeed8e71d)
* Doblado de las Patas y prueba con las ruedas originales<br>
![IMG20241125220912](https://github.com/user-attachments/assets/6cf9e97b-f0f0-4dc9-adf4-77c77ccf1302)

* Fabricación del Eje (corte, taladros y roscas)<br>
![IMG20241116112152](https://github.com/user-attachments/assets/53f9ecd6-0bb7-467e-9166-78caee6f077e)
![IMG_20241224_185801](https://github.com/user-attachments/assets/3c13cfb2-0c72-4d8f-8ae5-3d6bbcd0819f)

* Impresión y ensamblaje de ruedas

https://github.com/user-attachments/assets/2e112975-6132-44f5-a054-09874ba54131

<br><br><br><br>


***
**Inconvenientes encontrados**<br>
En un principio se tenía la idea de que el piero quedase colgando, como aparece en la primera parte del video, pero no se tuvo en cuenta la oposición que causan los motor. A pesar de esto, mientras está en movimiento parece que si tiende a equilibrarse.


https://github.com/user-attachments/assets/25ee881a-1931-40e1-b9cf-f24f51964942


***

**Esquema de conexiones**<br>
![EsquemaConexiones](https://github.com/user-attachments/assets/41d113d6-7f6b-4ae6-bf76-ed3247763b0a)

En total se han usado:
* 18 conexiones digitales
* 1 conexión analógica
* 1 Vin
* 1 GND

***
***