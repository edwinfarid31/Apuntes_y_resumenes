#carrosElectricos #Baterias 

### Introducción 

Los acumuladores que son  usados actualmente en los vehículos están usando alguna de las siguientes dos tecnologías:
- Batería: En este tipo la energía eléctrica se almacena en forma de energía química.
- Condensadores: en esta forma la energía se guarda en forma de campo electrostático. 


>La ventaja que presentan los condensadores respecto a las baterías es que se comportan mejor en ambiente de carga y descarga constátate pero las baterías tienen una mayor densidad energética. 


---
## Baterías
Las baterías son elementos que transforman la energía eléctrica en energía química.

Están compuestas por un ánodo y un cátodo, en el medio de ellas se encuentra un medio el cual permite que se generan las relaciones químicas entre las dos placas.   

<figure align="center">
  <img src="./Recursos/Estructura_bateria.png" width="200">
  <figcaption>Figura 1. Estructura de una bateria  </figcaption>
</figure>
### Características de las baterías
Los parámetros importantes que tiene una batería son los siguientes: 

- Tensión 
- Capacidad 
- Intensidad máxima 
- estado de carga 
- densidad de energía 

#### Tensión
La tensión es la diferencia de potencial marcada entre sus terminales y ente caso tenemos tres tipos de tensiones . 
- Tensión nominal 
- Tensión real 
- Tensión de carga 

**Tensión nominal:** Es la tensión de referencia de una batería y esta define que elementos se le pueden conectar ya que los elementos que conectemos deben poder aceptar esa tensión nominal. 

<figure align="center">
  <img src="./Recursos/Grafica_tension_bateria.png" width="260">
  <figcaption>Figura 2. Variación de la tensión de una batería según el estado de carga </figcaption>
</figure>

**Tensión real:** La tensión real es la tensión que obtenemos al medir los polos de la batería con un voltímetro, esta tensión es cercana a la nominal normalmente, pero no es igual y este valor disminuye conforme la batería se descargue 

**Tensión de carga:** Es el valor de tensión que debemos suministrarle a ala batería para su carga y amenos que se indique algo diferente en la hoja de datos del fabricante podemos usar al aproximación: 

$$V_{carga}=V_{nominal}+\frac{V_{nominal}}{6}=1.16(V_{nominal})$$
>El valor de la tensión de carga siempre debe ser mayor al de la tensión nominal. 


#### Capacidad 
La capacidad es la cantidad de corriente  que puede suministrar una batería multiplicada por el tiempo que puede suministrarla.   

normalmente se expresa como $Ah$ ampers hora.

> Ejemplo si una batería es de 10Ah y esta cargada al 100% esta puede suministrar los 10A por una hora o 5A por dos horas.

La capacidad nominal de una batería es la que se indica en las hojas de datos y la capacidad real de una batería depende del estado de carga de la batería. 

#### Intensidad máxima
Es la corriente máxima que me puede generar la batería y después de ese valor la batería puede sufrir daños.

la intensidad máxima que se muestra en los manuales es nominal y para ver la intensidad máxima en un punto debemos saber el estado de carga en ese preciso momento. 

#### Estado de carga 
Nos indica la proporción de carga que tiene la batería en un momento en relación con la carga total, se expresa en porcentaje. 

El estado de carga que obtenemos es un valor aproximado debido a que se obtienen de mediciones indirectas por lo que es importante tener eso en cuenta a la hora de trabajar con ese porcentaje.

*Algunas relaciones del estado de carga con la capacidad de la batería y la corriente*

$$C_{real}=E\cdot C_{nom}$$
$$I_{maxReal}=E\cdot I_{maxNom} $$


*Ejemplo 3.3. Cálculo de estado de carga*
Si una batería tiene unas características nominales de 350 V, 80 Ah y 950 A, y se encuentra en un estado de 65\% de carga, entonces:
Tendrá una capacidad real de: 
$$C_{\text{real}} = E \cdot C_{\text{nom}} = 0,65 \cdot 80 \, \text{Ah} = 52 \, \text{Ah}$$
Y nos podrá proporcionar una intensidad máxima de:
$$
I_{\text{max, real}} = E \cdot I_{\text{max, nom}} = 0,65 \cdot 950 \, \text{A} = 617,5 \, \text{A}$$

#### Densidad de energía
Es la relación que nos da la idea de cuanta energía podemos almacenar en el peso de la batería.

la densidad energética se expresa en unidades de $Wh/kg$. 

$$\text{Densidad de energia }= \dfrac{tension\cdot capacidad}{peso}$$

---
### Conexión de batería 
En los carros a combustión se acostumbra a ver una sola batería, pero en los vehículos eléctricos la configuración es mas compleja tenemos un solo bloque que llamamos pack de baterías pero en su interior tenemos cerdas que puedan estar conectas de tres diferentes maneras.    
- Conexión en paralelo 
- Conexión en serie 
- Conexión mixta 

#### Conexión en paralelo 
Una conexión en paralelo consiste en conectar por una banda todos los bornes positivos entre si y por otra banda todos los bornes negativos, como lo muestra la siguiente figura. 

<figure align="center">
  <img src="./Recursos/Conexion_paralelo_baterias.png" width="200">
  <figcaption>Figura 3. batería en paralelo</figcaption>
</figure>
