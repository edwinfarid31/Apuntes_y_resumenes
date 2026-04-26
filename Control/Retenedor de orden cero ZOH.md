#control 

En los sistemas continuos las plantas no responden a señales de pulsos si no que estas responden a señales continuas y los microcontroladores y todo lo digital dan salidas discretas "pulsos" por lo que es importante hacer que esos pulsos sean una señal continua y esto se logra añadiendo un retenedor de orden cero.

*Existen otros tipos de retenedores pero en este casos nos vamos a enfocar en ese tipo*

### Funcionamiento 
Un retenedor de orden cero lo que hace es tomar un pulso mantenerlo en el tiempo hasta que aparezca otro pulsos y retener ese pulsos hasta el siguiente y así.


<figure align="center">
  <img src="./Recursos/img/ZOH.png" width="400">
  <figcaption>Figura 2. muestreador y retenedor de orden cero  </figcaption>
</figure>
### Retenedor de orden cero en Laplace 
La  fórmula del retenedor de orden cero en Laplace es la siguiente:

$$G_{H0}(s) = \frac{1}{s} - \frac{e^{-Ts}}{s} = \frac{1 - e^{-Ts}}{s}$$

Esto de manera descriptiva nos dice que tenemos.
- Un escalón que sube en $\frac{1}{s}$ y baja en $- \frac{e^{-Ts}}{s}$ 

una relación fácil de entender después de conocer el funcionamiento del retenedor de orden cero.  

