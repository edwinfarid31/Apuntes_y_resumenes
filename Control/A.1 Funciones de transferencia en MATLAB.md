#control 

# Funciones de transferencia en MATLAB 

El software Control System Toolbox$^{TM}$  soporta funciones de transferencia en tiempo continuo y discreto, así como SISO y MIMO. 

Las funciones de transferencia las podemos representar de dos formas por medio del cociente de dos funciones polinomiales como la mostrada a continuación. 
$$G(s) = \frac{s^2 - 3s - 4}{s^2 + 5s + 6}$$
O en su forma factorizada también llamada cero-polo-ganancia como la mostrada a continuación. 
$$G(s) = \frac{(s+1)(s-4)}{(s+2)(s+3)}$$


|     | Funciones de función de transferencia MATLAB                                                                                         |
| --- | ------------------------------------------------------------------------------------------------------------------------------------ |
| tf  | Crea objetos tf que representan funciones polinómicas en tiempo continuo o discreto polinómicos.                                     |
| zpk | Crea objetos zpk que representan funciones de transferencia en tiempo continuo o discreto en forma factorizada o cero-polo-ganancia. |

## Uso de tf 
Con tf podemos crear funciones de transferencia de valores reales o complejos en su forma polinómica ya sea en tiempo discreto o continuo.  

**Syntaxis** 
```MATLAB
sys = tf(numerador,denominador) % tiempo continuo 
sys = tf(numerador, denominador, ts) % tiempo discreto 
```

La única diferencia de la forma continua y discreta es el tiempo de muestreo que es obligatorio colocarlo. 

**ejemplo uno** 
Para este ejemplo, considere el siguiente modelo de función de transferencia SISO:

$$sys(s) = \frac{1}{2s^2 + 3s + 4}$$

```MATLAB
numerator = 1;
denominator = [2,3,4];
sys = tf(numerator,denominator)
```

**ejemplo dos**
Para este ejemplo, considere el siguiente modelo de función de transferencia SISO en tiempo discreto:

$$sys(z) = \frac{2z}{4z^3 + 3z - 1}.$$
```MATLAB
numerator = [2,0];
denominator = [4,0,3,-1];
ts = 0.1;
sys = tf(numerator,denominator,ts)
```


> [!NOTE] IMPORTANTE 
> Con tf podemos declarar la función de transferencia de manera simbólica, como lo vamos a mostrar en el siguiente ejemplo.  
```MATLAB 
  s = tf('s'); % defenimos la variable s 
  G = s/(s^2 + 3*s + 2); % escribimos la funcion de trnaferencia 
```

## Uso de zpk
El modelo zpk es usado para mostrar funciones de transferencias en su forma factorizada. 

==La mayor diferencia es que  presentamos en zpk es que tenemos que indicar una ganancia K en el modelo. ==

**Sintaxis** 
```MATLAB 
sys = zpk(zeros,poles,gain) % tiempo continuo 
sys = zpk(zeros,poles,gain,ts) % tiempo discreto 
```

**Ejemplo uno**
En este ejemplo vamos a mostrar una función de transferencia discreta en tiempo continuo. 

$$sys(s) = \frac{-2s}{(s - 1 - i)(s - 1 + i)(s - 2)}$$

```MATLAB
zeros = 0;
poles = [1-1i 1+1i 2];
gain = -2;
sys = zpk(zeros,poles,gain)
```

**Ejemplo dos**
En este ejemplo vamos a mostrar una función de transferencia discreta en tiempo discreto. 

$$sys(s) = \frac{7(z-1)(z-2)(z-3)}{(z-6)(z-5)(z-4)}$$
```MATLAB
zeros = [1 2 3];
poles = [6 5 4];
gain = 7;
ts = 0.1;
sys = zpk(zeros,poles,gain,ts)
```
