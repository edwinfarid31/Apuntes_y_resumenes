#control 

# Muestreo mediante pulsos 
En el mundo real las cosas lo que llamamos la planta en sistemas de control es continua y para que el computador pueda ejercer una accion de control esa entrada continua debe traducirse al un idioma que el pc pueda entender y eso se hace mediante el muestreo de la señal. 

Para que el controlador discreto pueda controlar una planta continua se necesitan hacer dos acciones: muestreo y retención.

### Muestreo 
El muestreo es la operación que realizamos al hacer que una señal pase del domino continuo al discreto. 

**El truco:** Cuando muestreamos una señal en la vida real estamos por así decirlo cerrando y abriendo un interruptor y el tiempo que permanece abierto es un $\tau$ que físicamente es generar una señal que no es un pulso es una caja de alto el valor de al señal continua <mark style="background: #FFF3A3A6;">pero tenemos un truco y es que si tenemos un periodo de muestreo lo suficientemente grande a comparación del ancho de la señal o el tiempo que demoramos en el pulso se puede ignorar ese ancho y tomar la señal como si fuera un pulso teórico</mark>.  

Forma de una señal muestreada 
$$x^*(t) = \sum x(kT)\delta(t - kT).$$



<figure align="center">
  <img src="./recursos/img/Señal_muestreada.png" width="400">
  <figcaption>Figura 1. Proceso de muestreo de una señal </figcaption>
</figure>

Si la señal tiene un asterisco implica que es una señal muestreada $x(t)^*$   

### Transformada Z y su relación con s  

Partiendo de 
$$X^*(s) = \sum_{k=0}^\infty x(kT)e^{-kT s}$$
La cual es la transformación de Laplace de un tren de impulsos en esta expresión cada termino $x(kT)$ representa un valor de la señal muestreada, el termino $e^{-kT s}$ representa un operador de retardo en el tiempo continuo que me indica la muestra k ocurre cada $kT$ segundos. 

**La sustitución que hace aparecer la transformada z** 

$$e^{kTs} = z^k \quad \rightarrow \quad e^{Ts} = z$$ 
la anterior es la definición de z  que al despejar s tenemos $s = \frac{1}{T} \ln(z)$

y al sustituir en la expresión de $X^*$ tenemos 
$$X^*(s) \big|_{s = \frac{1}{T} \ln(z)} = \sum_{k=0}^\infty x(kT)z^{-k}$$
$$X^*(s) \bigg|_{s = \frac{1}{T} \ln(z)} = X(z)$$
y con lo anterior podemos ver que la transformada z  de una secuencia no es mas que la transformada de Laplace de su versión muestreada por impulsos.

#### ¿Por qué  esto es importante?
- Esto nos demuestra que el plano z es el plano s enrollado y esto provoca que un punto en el plazo z sea infinitos puntos en el plano s. 
- Un sistema en el plano Z es causal si sus polos están contenidos en el circulo unitario. 


![Mi nueva figura](./recursos/img/Señal_muestreada.png)
