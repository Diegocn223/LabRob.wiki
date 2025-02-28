***
# Velocidad Máxima
Primero de todo me pareció interesante ver la velocidad que alcanzan los motores. Esto además nos será útil para el control en bucle cerrado ya que debemos limitarla esta para evitar la acumulación indebida de la parte integrativa. En la imagen se pueden ver ambas y son lo suficientemente semejantes como para no producir desviaciones claras a esta velocidad.
![image](https://github.com/user-attachments/assets/d5fe19c6-cea7-4049-8b82-fb6f239ef836)

https://github.com/user-attachments/assets/0ca7b4ab-ca07-4b1e-92b1-78601bd31e0f

***
# Avanza Baldosas
Se compara lo mediado por los encoders (pasado a metros) con lo deseado. Se ha añadido control de número de baldosas<br>
![image](https://github.com/user-attachments/assets/9e389b22-65b5-4099-bbd7-50e00aac84f9)

https://github.com/user-attachments/assets/13a2866c-7b30-4375-b960-e6f90907fd6a

Se ve que las dos patas se quedan un poco por delante, eso se debe a la inercia, ya que siempre recorre esa distancia extra. Podría solucionarse haciendo cálculos en función de la velocidad y restando lo correspondiente a la medida solicitada.


***
# Zona Muerta y Saturación
Se genera una señal triangular y se prueba sobre el Piero &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
![image](https://github.com/user-attachments/assets/d1433f2d-d12e-48a3-a2ed-ec423c6c7b03)
![image](https://github.com/user-attachments/assets/98ad0b1b-e86e-4a42-9e78-9986fd9959bc)
Cabe destacar que se observa una mayor oposición al arranca (la zona muerta se alarga), por lo que para hacer un estudio exhaustivo deberíamos probar varios ciclos seguidos, no solo con uno, para después poder promediar. Debido a la poca utilidad de un control en bucle abierto en este tipo de sistema expuesto a tantos factores, no me adentraré en ello.

https://github.com/user-attachments/assets/a6888a90-85e4-44e8-b1f5-cb3f52d8bced


## Bucle Abierto [Control1_BA]
Puesto que en el análisis presentamos con una rampa de subida y una de bajada, para poder cargarlo en la LUT se han promediado ambas mediante esta funión:<br>
&emsp;&emsp; `>> Vel_rampa_media=(Vel_rampa(701-(0:(701-301)),:) + [Vel_rampa(701:900,:); Vel_rampa(101:301,:)])/2;`

O esa era la intención hasta que me di cuenta que la señal tiene demasiado ruido, lo que hace que a veces sea creciente y otras no. Al no ser monótona creciente, no se puede incluir directamente en la LUT, por lo que pasamos a buscar los puntos más característicos:<br>

![image](https://github.com/user-attachments/assets/31884761-20fe-4712-94a5-396d1dcd71a5)

Forma de la LUT:<br>
![image](https://github.com/user-attachments/assets/82534b59-4fbc-4dd0-a76c-05e57a9ed21c)

LUT Rueda Izquierda:
![image](https://github.com/user-attachments/assets/53eb26e6-b437-458f-a051-dd373a1343a9)

LUT Rueda Derecha:
![image](https://github.com/user-attachments/assets/543a8b78-fd78-411a-9fe3-0d3c9efe4ced)

Y comprobamos si funciona correctamente:<br>
![image](https://github.com/user-attachments/assets/576a0879-44e1-4e3e-a72d-361a0a4ffe51)

https://github.com/user-attachments/assets/b35cc7d5-8701-4dde-b496-4b9e34950efb

***
# Pulsos (±140)

https://github.com/user-attachments/assets/fddb9c7b-1c31-43fe-8778-8c9fbefc12a3

![image](https://github.com/user-attachments/assets/1ea0c0a8-1be5-47d3-93ea-5aeabcf05d6a)

Se puede apreciar que al dar una consigna concreta tarda bastante poco en conseguirla, pero al entregar un 0, el par generado es nulo, por lo que la ruedas pierden  velocidad por si mismas. De este modo, al final de la gráfica se puede observar la gran inercia que tienen las ruedas (no está apoyado en el suelo, las ruedas giran libres). De este modo, se entiende perfectamente que si el coche estuviese apoyado en el suelo cambiaría bastante la dinámica representada.

Tras varias pruebas se ha determinado que la mejor opción es coger solo un pulso (para evitar ese error final) y coger dos polos, por ser el más sencillo que visualmente se adapta decentemente.

![image](https://github.com/user-attachments/assets/58e48791-9852-4929-abe6-b90f26effe91)

- Entera Izquierda:<br>
![una](https://github.com/user-attachments/assets/ee18dd0d-8d0b-444a-9fe0-8e85678c7767)

- Entera Derecha:<br>
![dola](https://github.com/user-attachments/assets/e3673218-60e9-483a-be60-2073a079a383)

- Un pulso Izquierda:<br>
![tela](https://github.com/user-attachments/assets/f14c38ce-36f8-4b17-9794-95a13ab2f9fc)

- Un pulso Derecha:<br>
![catola](https://github.com/user-attachments/assets/123899fe-a4f6-47cd-a0b7-dfcc5aec5f07)

Lo implementamos en un subsitema:[PieroModelado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-Diegocn223/wiki/5-Identificaci%C3%B3n-y-An%C3%A1lisis#pieromodelado)

## Bucle Cerrado [Control2_BC]
 * PID izquierdo:<br>
![image](https://github.com/user-attachments/assets/ab6da972-634a-4e81-8558-bab783aadab5)

 * PID derecho:<br>
![image](https://github.com/user-attachments/assets/faf70c4c-a112-4691-a506-6e76effb3548)

Bloque completo:<br>
![image](https://github.com/user-attachments/assets/62fd72f0-aad7-4e3e-bf9e-d4366d315543)

https://github.com/user-attachments/assets/ce6cf860-0567-4e94-b306-0b70217b050f

https://github.com/user-attachments/assets/95350885-683b-44ab-ac3b-539dbf12fd03

***
# Subsitemas
## Controlador_BA
![image](https://github.com/user-attachments/assets/4b5176df-49e1-41b4-8feb-4e5fbf58bb17)
## Controlador_BC
![image](https://github.com/user-attachments/assets/582b541a-794a-46ba-9cf2-7dfe49b69de8)
## Piero
![image](https://github.com/user-attachments/assets/0a0aa35b-4751-47c5-ae2f-679ead35368a)
### PieroModelado
![image](https://github.com/user-attachments/assets/8b951db5-a481-497a-bf8d-6c77369a1f32)

