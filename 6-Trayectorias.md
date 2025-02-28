***
 # Cinemática
![image](https://github.com/user-attachments/assets/9a8931d2-ff1e-45d1-8fdc-a6d55bc0639c)
![image](https://github.com/user-attachments/assets/fd4b99ac-94bd-4800-ac0c-cc25e651a5a3)
![image](https://github.com/user-attachments/assets/b6ccf079-5001-4b32-963c-089dd74266c6)

https://github.com/user-attachments/assets/af751131-6fa8-435c-b673-b631b878eb99

Se aprecia como el Piero hace el mismo circulo (0.65m de diámetro) que en la simulación.

***
 # Signal Editor

Se han cargado dos señales. Se han puesto en dos Escenarios para poder poner distintos puntos de inflexión en cada una. Esto nos permite eliminar puntos que en alguna señal no hagan falta o hacer el giro de radio 0.8 metros como hacemos entre los 7.6 y los 12.6 segundos.

<img src="https://github.com/user-attachments/assets/17a0c4ec-d47b-447c-8205-4d38329b0f17" width="600">
<img src="https://github.com/user-attachments/assets/0b7fa03f-e086-447e-8137-0a9a392c32a4" width="213">

### Salida [Control3_SE]
A al izquierda hemos añadido unas señales por si queremos simular el modelo sin el Piero físico.
![image](https://github.com/user-attachments/assets/288b744d-e878-41f6-a841-52a273e48724)
<br><br>
<img src="https://github.com/user-attachments/assets/5d01329c-f095-42e2-9d1f-3506207dd240" width="300">
<img src="https://github.com/user-attachments/assets/926faaa3-2929-490b-b278-83d68f8bf65c" width="300">

https://github.com/user-attachments/assets/95b7d3c9-7e24-4393-8dc0-dc025d5ad320

***
 # State Flow
### Tiempos [Control4_SF_Vels_tiempo]
![image](https://github.com/user-attachments/assets/3bfb5514-ccef-412e-9d49-c8ee9681152c)
![image](https://github.com/user-attachments/assets/900e71ae-43ec-4d0b-8d9a-79b723b92b8f)
![Control4](https://github.com/user-attachments/assets/baf5ef74-d68f-4928-b626-10e250f17222)

### Pose a Velocidades [Control5_SF_pose2vw]
![image](https://github.com/user-attachments/assets/04cc99d5-b154-4f0b-a40c-9432944f0db9)
![image](https://github.com/user-attachments/assets/319fe928-2432-402f-8569-e5e2f4e6a756)
![Control5](https://github.com/user-attachments/assets/5b2431a7-ccb0-4a20-a9e5-2a0b7596886f)

### Pose a Velocidad lineal y orientación [Control6_SF_pose2vo]
![image](https://github.com/user-attachments/assets/1bc0b1f7-4d11-4e07-8338-7a85202e3b70)
Para el testeo de varias configuraciones para el controlador se ha usado un modelo extra [Config_Control6_SF_pose2vo]. El factor integral no aportaba muchas ventajas ya que ya había uno implementado en el controlador de los motores. De este modo se optó por un PD.<br>
<img src="https://github.com/user-attachments/assets/d5781e51-669f-4314-960f-23aba0cbd461" width="280">
<img src="https://github.com/user-attachments/assets/99c07c5e-6baf-4d31-af2a-5bccadffefbf" width="300">
<img src="https://github.com/user-attachments/assets/c3def034-e5d7-42a0-977a-414fd0c9f8f81" width="280">
![image](https://github.com/user-attachments/assets/06538b60-bd7a-4dd9-8031-4c69e39625ab)
![Control6](https://github.com/user-attachments/assets/6a735585-1c02-40e5-967f-9868a2f524c4)

### Pose a Pose (extra) [Control7_SF_pose2xyo]
![image](https://github.com/user-attachments/assets/e2ac48db-c6b1-4ee1-a3e2-cc8f371fb889)
Del mismo modo que antes, se ha comprobado que configuración es la más idónea para controlar la velocidad lineal en función de la distancia euclídea, pero se vio que todas ellas eran muy inestables [Config_Control7_SF_pose2xyo]. De este modo se probó con una proporcional por simplicidad. Al simularlo, más o menos seguía la trayectoria, pero en cuanto se pasaba del punto destino cada vez se alejaba más, lo que hacía que acelerase más, realimentadose positivamente. Los errores en ángulo son mucho más severos debido a esta inestabilidad.<br>
<img src="https://github.com/user-attachments/assets/aef450dc-c7cd-4b73-9049-ed4bd7418bcd" width="300">
<img src="https://github.com/user-attachments/assets/6a4b0fd0-4865-426d-b909-5ed209c6240d" width="280">
<img src="https://github.com/user-attachments/assets/54b533b1-6fb0-4d84-bea9-e0a19e66de4e" width="280">
![image](https://github.com/user-attachments/assets/c4edc4f9-03fa-4927-a9ca-02e35dd37deb)
![Control7](https://github.com/user-attachments/assets/6ec6f180-ff3c-4941-afca-8f7626037042)

### Planificación de trayectoria (Pure Pursuit) [Control8_PuntosS]
![image](https://github.com/user-attachments/assets/94d460a4-ce44-473c-8d12-a601991a534a)
Si le ponemos poca distancia de Look Ahead hace muchas oscilaciones tras un giro, por eso hemos optado por un 0.2 de distancia.
![Control8](https://github.com/user-attachments/assets/39968820-16c9-4234-abd5-dda99dcf765c)

### Planificación de trayectoria (Mfunction) [Control9_PuntosM]
![image](https://github.com/user-attachments/assets/6bb3a5f7-5165-497e-b3ba-1c2e659899cc)
He elegido control en orientación ya que hemos comprobado que da mucho mejores resultados que en velocidad.
![Control9](https://github.com/user-attachments/assets/29fcc0b9-549c-4ef4-8eb1-0cd81c4ec265)

### Pose y detección de obstáculos a Velocidades [Control10_Obstaculos]

En el diagrama a continuación observamos que se han establecido rangos semi-dinámicos. Dependiendo de en que estado esté ve más lejos o más cerca. Esto se ha establecido a base de pruebas. Si detecta por un lado va más lento, pero si detecta por los dos, se para y solo gira una rueda.

![image](https://github.com/user-attachments/assets/e9ebc7c2-6566-4c87-b204-0ece43375828)
![image](https://github.com/user-attachments/assets/10bd697d-857e-48c3-a6f0-5b5b9da75c6e)

Vemos que arriba a la izquierda he puesto un Variant Soruce, esto para distinguir cuando estemos en simulación o no. De este modo podemos ver el efecto que tienen las perturbaciones sobre el modelo sin necesidad de este. Se han simulado dos detecciones, la primera por la izquierda a los 10 segundos con duración de un segundo (realiza 1/4 de giro mientras esquiva). La segunda  por la derecha a los 26 segundos con una duración de 3 segundos (realiza 3/4 de giro). Este comportamiento es el que se puede ver a continuación resaltando las perturbaciones.


![Control10](https://github.com/user-attachments/assets/20748ab8-6765-4bb8-acfb-20ea09028bfb)

https://github.com/user-attachments/assets/ff7345ae-bc18-415a-809d-5e6e86a2b5ad

Viendo el funcionamiento que tiene sacamos en claro que la lógica impuesta en base a una distancia de corte fija no es del todo eficaz. Tal vez una mejor implementación podría ser aquella que al igual que el EvitaParedes otorgue ganancias progresivas en función a al distancia en al que se encuentre el obstáculo. Así, además, el controlador no deja nunca de actuar por completo y no haría esos giros tan bruscos al retomar el control.

Destacar también que entendemos que se desvía tanto de la trayectoria original dando esos giros de 360º debido a que el espacio de trabajo es muy pequeño y en cuanto quiere esquivar un obstáculo se encuentra con una pared o similar.

# Subsistemas
### Flujo General
Toda la parte en azul es para comprobación, no tiene efecto en al ejecución.
![image](https://github.com/user-attachments/assets/b472f8d4-40dd-4cea-9c9d-cab3a3577e49)
#### Piero Controlado
![image](https://github.com/user-attachments/assets/5e4f5c77-93ea-41a6-af32-0c37776f61b8)
### MCI
![image](https://github.com/user-attachments/assets/42e444bd-224e-4968-b39f-918fdbc3b11f)
### Saturación
Este bloque sirve para eliminar la acumulación del error por haber limitado la rueda a velocidades positivas.
![image](https://github.com/user-attachments/assets/6c8aa7d8-48de-415e-b8b2-befb8bda80a8)
### MCD
![image](https://github.com/user-attachments/assets/3b6b91e1-54d0-44ae-844c-aa503a8c39f1)
### Odometría
![image](https://github.com/user-attachments/assets/375828ec-b51e-4657-bb9c-6b7e5dc68f0d)






