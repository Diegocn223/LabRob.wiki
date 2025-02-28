Puesto que para la defensa se exige que el robot tenga implementado este programa, se ha realizado su calibración para el mismo.<br>
Es Cuerpo es exactamente el mismo que en Control10_Obstaculos. Lo único que cambian son los Waypoints y la máscara del Pure Pursuit, ya que las dimensiones son mucho más grandes que las de mi habitación y hay mayor sobreoscilación en los giros a la izquierda.
![image](https://github.com/user-attachments/assets/17573663-032a-4d3a-b447-2290635871a0)

***
A continuación se ve el seguimiento de la trayectoria sin y con obstáculos.

https://github.com/user-attachments/assets/1e26dbca-f3e9-40b5-a653-fc1a6392dd72

https://github.com/user-attachments/assets/f162b23e-add8-4a17-87d6-7f9a66ac661e


Se observa que al final del segundo video no llega hasta el centro de la puerta de primeras. Esto se debe a que para que no sobreoscile se el ha puesto un LooAhead muy alto (0.5m). Sin embargo, siendo ese tramo tan corto (2 baldosas, 0.82m), entiendo que si encuentra una perturbación ahí considera que ya ha alcanzado el punto y pasa a por el siguiente.