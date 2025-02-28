En esta pagina agrupamos las entregas que se han realizado en el __Campus Virtual__ durante el curso:
<br><br><br>

# Preguntas sobre conexión entre simulink y arduino

¿Se puede correr un archivo hecho en simulink sin necesidad de estar conectado al ordenador?<br>
-->Si, exportandolo: “Deploy to target”

Si en el diseño incluimos ventanas para reflejar datos (texto o gráficas), ¿esto consume recursos al exportarlo?

¿El código que se exporta es óptimo? (Tarda mucho)

¿Qué diferencia hay entre Servo Continuo y Servo Estardar?

Para comunicación serial si no realizamos el cambio de Double (Matlab) a Single (Arduino), ¿realmente da fallo o lo interpreta bien?<br>
--> Hace la traducción mediante los bloques de entrada y salida.

¿La comunicación serial en lo que consiste es que lo que se envía al Serial Monitor también se le envía a Matlab? ¿Los datos registrados también quedan registrados en el monitor? ¿Qué ventajas tiene respecto a mandar y recibir datos directamente?

¿Se pueden poner dos bloques conectados al mismo pin/ conectar dos señales al mismo bloque de salida? Si es que sí, ¿se sobrescribe el valor anterior?<br>
--> No se puede debido a que usamos simulink como base y en este no se puede.

En entradas, ¿se puede detectar alta impedancia?

Si ponemos bloques que se pueden modificar desde Matlab (slide gain, p.e.), ¿da error al exportarlo o simplemente se guarda como constante el último valor enviado?<br>
--> Se guarda el último valor registrado.

¿Entiendo qué si no tuviésemos suficiente memoria o procesamiento en la placa, podríamos conectarnos mediante el wifi de una ESP32 al ordenador, enviar los datos, y que desde Matlab se calcule o guarde lo necesario y volver a enviarlo?

<br>

# EvitaParedes
A continuación pongo los videos pertinentes...

### Muestra de leds

https://github.com/user-attachments/assets/0d631bac-15c9-4d5a-8d82-a8f6d0758e3d

### Muestra de funcionamiento

https://github.com/user-attachments/assets/f5f0aa2b-edae-44a5-9cf7-2c4357ed08d1


