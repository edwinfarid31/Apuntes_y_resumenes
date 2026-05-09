# Estrategia de Solución - Examen de Control

### 1. Planta Continua y Muestreo ($G(z)$ y $Y^*(s)$)

* **Parte (a):** Para obtener $G(z)$ con un retenedor de orden cero (ZOH), aplica la fórmula:
    $$G(z) = (1 - z^{-1}) \mathcal{Z} \left\{ \frac{G(s)}{s} \right\}$$
    Realiza la expansión en fracciones parciales de $\frac{1.5}{s^2(s+5)}$, y luego aplica la transformada $\mathcal{Z}$ usando las tablas de conversión para $T = 0.1$ s.
* **Parte (b):** Para la entrada escalón, $U(z) = \frac{z}{z-1}$. Calcula $Y(z) = G(z)U(z)$. Para obtener $Y^*(s)$, simplemente sustituye $z = e^{sT}$ en tu expresión de $Y(z)$.
* **Parte (c):** Evalúa si el periodo de muestreo $T$ es adecuado comparado con la dinámica del sistema (revisa la constante de tiempo $\tau = 1/5 = 0.2$ s).

### 2. Sistema Discreto y Estabilidad

* **Parte (a) y (b):** La ecuación característica se obtiene de $1 + G(z) = 0$. Los polos de lazo cerrado serán las raíces de esta ecuación, las cuales dependerán de $K$.
* **Parte (c):** Para que sea estable, todas las raíces deben cumplir $|z| < 1$. Al ser un sistema de primer orden en lazo abierto, puedes despejar $z$ en función de $K$ y resolver la desigualdad $-1 < z < 1$.
* **Parte (e):** El error de estado estacionario ante escalón se define como:
    $$e_{ss} = \lim_{z \to 1} (1 - z^{-1}) \frac{R(z)}{1 + G(z)}$$
    Sustituye el valor de $K$ que elegiste para verificar que el sistema no tenga error o para cuantificarlo.

### 3. Lugar Geométrico de las Raíces (LGR)

* **Parte (a):**
    * **Polos:** $s=0$ (doble), $s=-3$. **Ceros:** $s=-1.5$.
    * **Asíntotas:** Calcula el centroide $\sigma_c = \frac{\sum P - \sum Z}{n-m}$ y los ángulos $\theta = \frac{180^\circ(2k+1)}{n-m}$.
* **Parte (b):** El menor sobreimpulso se asocia a un factor de amortiguamiento $\zeta$ alto. Busca en tu gráfica el punto donde las raíces tengan la mayor parte real negativa posible o se alejen del eje imaginario.
* **Parte (d):** Verifica la **condición de ángulo**. Suma los ángulos de los vectores desde los polos y ceros hacia el punto $s = -1 + j1.73$:
    $$\sum \angle \text{ceros} - \sum \angle \text{polos} = \pm 180^\circ(2k+1)$$
    Si se cumple, el punto pertenece al LGR y puedes despejar $K$ con la **condición de magnitud**.