---
titulo: "Criptografía poscuántica y distribución cuántica de claves"
curso: "Criptografía"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/criptografia/12-poscuantica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Criptografía poscuántica y distribución cuántica de claves

*Casi todo lo que ha construido este curso para acordar claves y firmar (Diffie-Hellman, RSA, curvas elípticas) descansa en dos problemas que un computador cuántico lo bastante grande resolvería en un rato. Ese computador todavía no existe, pero la amenaza ya es real porque hay quien graba hoy el tráfico para abrirlo mañana. Este capítulo explica qué rompe de verdad el algoritmo de Shor y qué solo debilita el de Grover, por qué la urgencia es de ahora, el problema de los retículos y del aprendizaje con errores en que se apoyan los nuevos estándares del NIST, cómo funcionan a grandes rasgos ML-KEM y las firmas ML-DSA y SLH-DSA, cuánto pesan y cómo se migra sin apostar todo a un algoritmo joven. Cierra con el protocolo BB84, la otra respuesta a lo cuántico, que no es poscuántica sino física.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/12-poscuantica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué rompe el algoritmo de Shor y qué solo debilita el de Grover

Una **computadora cuántica** (*quantum computer*) usa la superposición y la interferencia para resolver cierto tipo de problemas con muchos menos pasos. Cómo funciona es de otro curso ([Computación cuántica](https://aaramirez.github.io/computacion-cuantica/temario.html), cuyos capítulos aún no están publicados); aquí hacen falta **dos resultados**.

El primero es el **algoritmo de Shor** (1994, [artículo](https://arxiv.org/abs/quant-ph/9508027)): factoriza un entero y calcula logaritmos discretos en **tiempo polinomial**. Convierte en fáciles los problemas de los capítulos 6 a 9: RSA ([capítulo 7](https://aaramirez.github.io/criptografia/07-rsa.html)), Diffie-Hellman ([capítulo 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html)), las curvas elípticas ([capítulo 8](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html)) y las firmas ECDSA y EdDSA ([capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)) quedan **rotos** con una máquina suficientemente grande, **sin importar el tamaño de la clave**: alargarla solo exige una máquina algo mayor.

El segundo es el **algoritmo de Grover** (Lov Grover, 1996): busca entre $N$ posibilidades con unos $\sqrt{N}$ pasos. Una aceleración **cuadrática**: contra una clave de $n$ bits, la fuerza bruta baja de $2^n$ a $2^{n/2}$. Eso **debilita** pero no rompe:

- **AES-128** pasa de $2^{128}$ a unos $2^{64}$ iteraciones cuánticas, en serie y cada una con un cifrado completo dentro de un circuito con corrección de errores: sigue siendo inalcanzable, pero con **AES-256** hay holgura.
- Los **hashes** conservan $2^{128}$ contra la preimagen con 256 bits de salida; las colisiones no mejoran en la práctica.
- Los **MAC**, **HKDF** y **ChaCha20** siguen igual con claves de 256 bits.

*Diagrama: **Shor rompe la clave pública; Grover solo debilita la simétrica.** A la izquierda, lo que Shor rompe en tiempo polinomial: RSA, Diffie-Hellman, curvas elípticas y las firmas ECDSA, EdDSA y DSA, sin importar el tamaño de la clave. A la derecha, lo que Grover solo debilita: AES-128, AES-256, la preimagen de SHA-256 y HMAC, HKDF y ChaCha20 con claves de 256 bits.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-1))

La regla es corta: **lo simétrico y los hashes se quedan, con 256 bits; la clave pública se reemplaza**. Por eso el resto del capítulo trata de cómo acordar claves y firmar sin Shor.

¿Cuándo? Nadie lo sabe. Hoy hay computadores cuánticos de cientos o pocos miles de **cúbits físicos** (*qubits*), con demasiados errores para correr Shor sobre un número de verdad; hacen falta **cúbits lógicos** protegidos por corrección de errores, cada uno de cientos o miles de físicos. Las estimaciones para factorizar un RSA de 2048 bits bajan con los años: unos 20 millones de cúbits ruidosos y ocho horas según Gidney y Ekerå (2019, [artículo](https://arxiv.org/abs/1905.09749)); menos de un millón y menos de una semana según Gidney (2025, [artículo](https://arxiv.org/abs/2505.15917)). Una curva de 256 bits necesita **menos** cúbits lógicos que un RSA de 2048 y cae antes.

> **Imagínalo así.** Se sabe que un día existirá una ganzúa universal, pero no si en diez o en treinta años. La pregunta práctica no es «¿llegó?» sino «¿cuánto tardaría yo en cambiar todas mis cerraduras y cuánto tiempo necesito que lo guardado siga seguro?».

## «Cosechar ahora, descifrar después»: por qué la urgencia es hoy

Hay un ataque que no necesita ningún computador cuántico **hoy**. Eva graba el tráfico cifrado, lo guarda (el disco es barato) y espera; cuando exista una máquina que rompa Diffie-Hellman o RSA, recupera las claves de sesión y lo abre todo. Se llama **cosechar ahora, descifrar después** (*harvest now, decrypt later*, HNDL). El secreto hacia adelante del [capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html) protege contra el robo de la clave del servidor, pero **no** contra quien resuelve el logaritmo discreto de $g^a$ y $g^b$, que es lo que Shor hace con cada grabación.

Lo que importa es **cuánto tiempo debe seguir en secreto un dato**. Una cotización de ayer vale poco mañana; un historial médico, décadas. Michele Mosca lo resumió en una desigualdad: sean $x$ los años que el dato debe seguir secreto, $y$ los que cuesta migrar y $z$ los que faltan para un computador cuántico capaz de romper la clave pública. Si **$x + y > z$**, ya hay un problema.

*Diagrama: **La desigualdad de Mosca con números inventados.** Migrar toma $y = 8$ años; el dato debe seguir secreto $x = 20$; el computador cuántico útil llega a los $z = 15$ años. Como $x + y = 28 > 15$, entre el año 15 y el 28 la zona sombreada marca lo que Eva puede abrir de lo que grabó. Cada año que se retrasa la migración desplaza la barra verde a la derecha.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-2))

La desigualdad **no** dice que $z$ sea pequeño: dice que, para datos de vida larga, no hace falta que lo sea. Por eso la migración empezó por el **acuerdo de claves** (la confidencialidad que se puede grabar) y no por las firmas: una firma solo se falsifica cuando alguien rompe la clave, y quien firmó hoy una sesión de TLS no pierde nada porque mañana rompan esa firma. Excepción: las firmas de vida larga (una raíz de 20 años, el firmware que queda 15 años en el campo), que se migran antes de lo que parece.

El **NIST** (*National Institute of Standards and Technology*, el instituto de normas de EE. UU.) fijó el calendario en su informe de transición ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final), versión final de octubre de 2026; el borrador era de noviembre de 2024): toda clave pública vulnerable a lo cuántico (RSA, Diffie-Hellman y curvas, con cualquier tamaño de clave) queda **obsoleta** (*deprecated*) después de 2030 y **prohibida** (*disallowed*) después de 2035.

## Retículos y el problema de aprendizaje con errores (LWE)

Si Shor mata la factorización y el logaritmo discreto, ¿qué problema difícil queda? Hay varias familias: **retículos**, **códigos correctores de errores**, **funciones hash** (para firmas), ecuaciones multivariadas e isogenias. Los estándares del NIST de 2024 se apoyan en los **retículos** y en los hashes. Hacen falta dos ideas: el retículo y el ruido.

**Retículo** (*lattice*). Toma dos vectores del plano, $b_1$ y $b_2$, y todas sus combinaciones con coeficientes **enteros**: $a\,b_1 + c\,b_2$ con $a, c \in \mathbb{Z}$. El resultado es una malla regular de puntos. Los vectores $b_1, b_2$ son una **base** del retículo, pero **el mismo retículo tiene infinitas bases**: unas **buenas** (cortas y casi perpendiculares) y otras **malas** (largas y casi paralelas), y ninguna es «la verdadera». En dos dimensiones, la diferencia entre una y otra se arregla a ojo; en cientos de dimensiones, no.

*Diagrama: **El mismo retículo con dos bases.** A la izquierda, la base buena $b_1 = (7, 2)$, $b_2 = (-2, 6)$: vectores cortos y casi perpendiculares, el más corto del retículo es $(-2, 6)$. A la derecha, la base mala $b_1 = (27, 34)$, $b_2 = (32, 42)$, de la misma malla: vectores largos y casi paralelos (se obtiene de la buena con la matriz de enteros de determinante 1 $\begin{pmatrix}5 & 4\\ 6 & 5\end{pmatrix}$, así que genera exactamente los mismos puntos). Con la mala no se ve cuál es el punto más cercano a un objetivo ni el vector más corto.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-3))

Con una **base buena** es fácil resolver el **problema del punto más cercano** (*closest vector problem*, CVP: dado un punto, hallar el del retículo más cercano): se redondean las coordenadas en esa base (el **algoritmo de Babai**). Con una **base mala**, redondear cae lejos. El **problema del vector más corto** (SVP, *Shortest Vector Problem*) es igual de difícil en dimensión alta. Los algoritmos de **reducción de base**, **LLL** (Lenstra, Lenstra y Lovász, 1982) y su sucesor **BKZ**, mejoran una base: en dos dimensiones la reducción de Gauss la deja exacta, pero en cientos de dimensiones dan vectores cortos solo con un factor de aproximación **exponencial**. Esa asimetría (**la base buena es la llave y la mala es la clave pública**) es la trampilla de muchos esquemas.

> **Laboratorio interactivo: Un retículo en dos dimensiones: mueve la base y mira por qué encontrar el vector más corto se vuelve difícil con una base mala**
>
> Elige una de las tres bases de la misma malla y mueve el punto objetivo. La tabla muestra qué vector más corto «enseña» la base y a qué distancia cae el redondeo de Babai frente al punto más cercano de verdad. Con la base mala, Babai falla por mucho; pulsa «Un paso de reducción» y mira cómo la base se acorta (reducción de Gauss) hasta llegar a la buena, donde acierta. En 2 dimensiones son unos pocos pasos; el problema real tiene cientos de dimensiones.
>
> El retículo es siempre el mismo: lo que cambia es la base con la que se describe. Las flechas azules son b₁ y b₂; la flecha verde discontinua es el vector más corto del retículo; la cruz roja es tu objetivo; el anillo rojo, el punto que encuentra el algoritmo de Babai (redondear las coordenadas en la base actual); el punto verde, el punto del retículo más cercano de verdad (cerca al objetivo). Con la base mala, «redondear» cae lejos; con la buena, acierta. En 2 dimensiones la reducción de Gauss te lleva de la mala a la buena en pocos pasos; en cientos de dimensiones (retículos de ML-KEM y ML-DSA) no se conoce un algoritmo eficiente.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/12-poscuantica.html#12-lab-1

**Aprendizaje con errores** (*Learning With Errors*, LWE). Oded Regev (2005) propuso un problema apoyado en la dificultad de los retículos y cómodo para construir cifrados. Con un primo $q$ y un secreto $s$ (un vector de $n$ números módulo $q$), se publican **muchas ecuaciones lineales con un poco de ruido**:

$$
b = A\,s + e \pmod q,
$$

donde $A$ es una matriz pública al azar y $e$ un vector **pequeño** que se descarta. El problema es hallar $s$ dados $A$ y $b$. **Sin ruido** ($e = 0$) es un sistema lineal y Gauss lo resuelve al instante. **Con ruido**, cada ecuación está desviada y al combinarlas los errores se suman y tapan la señal. Con números pequeños ($q = 97$, $s = (3, 17, 41)$): sin ruido, $A s = (38, 53, 34, 33)$; con $e = (1, -2, 0, 2)$ se publica $b = (39, 51, 34, 35)$.

*Diagrama: **LWE con números pequeños.** La ecuación $b = A s + e$, módulo 97, con una matriz pública $A$ de cuatro filas y tres columnas, un secreto $s$ de $(3, 17, 41)$ y un ruido $e$ de $(1, -2, 0, 2)$ da $b = (39, 51, 34, 35)$. A la izquierda, sin ruido, la eliminación de Gauss recupera $s$. A la derecha, con ruido, no hay forma eficiente conocida de limpiar el sistema cuando son cientos de ecuaciones.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-4))

Regev demostró algo notable: **resolver LWE (en promedio) es tan difícil como resolver problemas de retículos en el peor caso**, con un algoritmo cuántico en la reducción. Eso no tiene equivalente para RSA ni para el logaritmo discreto. Es una **reducción criptográfica**, la del [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html), y no una reducción de la teoría de la complejidad (el [capítulo de reducciones](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html) cuenta esa otra familia).

**Un cifrado de un bit con LWE** (Regev) enseña por qué funciona. Beto publica $(A, b = A s + e)$ con $m$ ecuaciones. Para cifrar un bit $\mu$, Alicia suma un **subconjunto aleatorio** de las filas: $u$ es la suma de las filas de $A$ y $v$, la suma de las componentes de $b$ **más $\mu \cdot \lfloor q/2 \rfloor$**. Beto calcula $v - \langle s, u \rangle$: queda la **suma de los ruidos** más $0$ o $q/2$. Si el ruido acumulado es menor que $q/4$, el resultado está cerca de $0$ (el bit era 0) o de $q/2$ (era 1). El ruido es a la vez la seguridad (sin él, Gauss) y el estorbo (con demasiado, Beto se equivoca).

> **Laboratorio interactivo: LWE de juguete: cifra un bit, sube el ruido y mira cuándo el descifrado empieza a fallar**
>
> Con 8 incógnitas y 16 ecuaciones módulo 257, mueve el ruido máximo y cifra un bit: el gráfico muestra dónde cae $v - \langle s, u \rangle$ respecto de 0 y de 128. Con ruido hasta unos 12 descifra siempre; con 15 ya falla alguna vez (1 de cada 1000), con 20 un 3 % y con 40 casi una de cada tres, por el ruido acumulado. Pulsa «Eva resuelve el sistema (Gauss)»: con ruido 0 recupera el secreto exacto; con ruido, obtiene otro.
>
> Es el cifrado de un bit de Regev (2005) con números de juguete. La clave pública son 16 ecuaciones con ruido b = A·s + e (mod 257) con e entre −E y E; Alicia suma un subconjunto aleatorio de ellas y le añade 128 si el bit es 1; Beto, que conoce s, resta ⟨s, u⟩ y queda la suma de los ruidos más 0 o 128. Si el ruido acumulado supera 257/4 ≈ 64, se descifra mal. Sin ruido, Eva resuelve el sistema por Gauss; con ruido, el secreto que obtiene no es el correcto. Los parámetros reales (ML-KEM-768: n = 256, q = 3329, polinomios y ruido binomial) son otra escala: aquí el ruido tiene que ser pequeño frente a q para que funcione y grande para que proteja.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/12-poscuantica.html#12-lab-2

¿Y los retículos reales? **LWE en anillos** (Lyubashevsky, Peikert y Regev, 2010) y **en módulos** reemplazan los números por **polinomios** en $\mathbb{Z}_q[x]/(x^{256}+1)$: un polinomio de 256 coeficientes hace el trabajo de un vector de 256 números, y los productos se calculan rápido con la **NTT** (*Number-Theoretic Transform*, una FFT sobre enteros módulo $q$). Es lo que usan ML-KEM ($q = 3329$) y ML-DSA ($q = 8380417$), con claves de kilobytes. El ruido es binomial centrado, de $-2$ a $2$ en ML-KEM-768.

Una última advertencia: esto vale **frente a los ataques que se conocen**. Los parámetros se eligen calculando el costo de LLL y BKZ en cada dimensión, y ese cálculo es lo menos estable: cada artículo nuevo puede recortar unos bits. La práctica siguiente lo muestra a escala de juguete.

### Práctica (práctica): Rompe un LWE de juguete con LLL y compáralo con tu reducción de Gauss; después, los primeros retos de retículos de CryptoHack

Necesitas Python 3 y SymPy (`pip install sympy`, versión 1.12 o más: trae una implementación de LLL). En la carpeta `cripto`, crea `reticulos.py` y ejecútalo (`python reticulos.py`, o `python3` en macOS y Linux):

```
import random
from sympy import Matrix, ZZ
from sympy.polys.matrices import DomainMatrix

# 1. Reducción de Gauss en 2 dimensiones: de la base mala a la buena
def gauss(b1, b2):
    n = lambda v: v[0] * v[0] + v[1] * v[1]
    while True:
        if n(b1) > n(b2):
            b1, b2 = b2, b1
        mu = round((b1[0] * b2[0] + b1[1] * b2[1]) / n(b1))
        if mu == 0:
            return b1, b2
        b2 = (b2[0] - mu * b1[0], b2[1] - mu * b1[1])

print("Gauss:", gauss((27, 34), (32, 42)))

# 2. LLL de SymPy sobre la misma base
M = DomainMatrix([[ZZ(27), ZZ(34)], [ZZ(32), ZZ(42)]], (2, 2), ZZ)
print("LLL:", M.lll().to_Matrix().tolist())

# 3. Un LWE de juguete roto con LLL y el redondeo de Babai
q, n, m = 97, 4, 14
rnd = random.Random(2025)
s = [rnd.randrange(q) for _ in range(n)]
A = [[rnd.randrange(q) for _ in range(n)] for _ in range(m)]
e = [rnd.randint(-2, 2) for _ in range(m)]
b = [(sum(A[i][j] * s[j] for j in range(n)) + e[i]) % q for i in range(m)]
print("secreto:", s, " ruido:", e)

# El retículo {x en Z^m : x = A·s' (mod q)} tiene una base en forma triangular:
# con A1 las n primeras filas de A y A2 las demás, C = A2·A1^(-1) mod q
A1 = Matrix(A[:n])
A2 = Matrix(A[n:])
C = (A2 * A1.inv_mod(q)).applyfunc(lambda x: x % q)
filas = []
for j in range(n):
    filas.append([1 if i == j else 0 for i in range(n)] + [int(C[k, j]) for k in range(m - n)])
for k in range(m - n):
    filas.append([0] * n + [q if i == k else 0 for i in range(m - n)])
B = DomainMatrix([[ZZ(x) for x in f] for f in filas], (m, m), ZZ).lll().to_Matrix()
# Babai: se redondean las coordenadas de b en la base reducida; el error es b menos ese punto del retículo
coef = Matrix([b]) * B.inv()
punto = Matrix([[round(c) for c in coef]]) * B
err = [int(b[i] - punto[i]) for i in range(m)]
print("ruido recuperado:", err, "-> coincide:", err == e)
# Con el ruido conocido, s sale por álgebra lineal: A1·s = b1 - e1 (mod q)
b1 = Matrix([[(b[i] - err[i]) % q] for i in range(n)])
print("secreto recuperado:", [int(x) % q for x in A1.inv_mod(q) * b1], " original:", s)
```

Qué observar: Gauss y LLL llevan la base mala `(27, 34), (32, 42)` a la buena `(2, -6), (7, 2)`. En la tercera parte, el secreto de cuatro números módulo 97 sale en un segundo: LLL halla el punto del retículo más cercano a $b$ y con él, el ruido. Cambia `q, n, m = 97, 4, 14` por `97, 8, 26`: sigue acertando; con `97, 12, 38`, el ruido recuperado **ya no coincide**, porque LLL solo aproxima y empeora con la dimensión (en ML-KEM-768 es 768). Después, entra a [CryptoHack](https://cryptohack.org/challenges/), crea una cuenta y resuelve los primeros retos de retículos (empieza por «Gaussian Reduction», la reducción de arriba).

## ML-KEM (Kyber) para acordar claves

La pieza que reemplaza a Diffie-Hellman en TLS es un **mecanismo de encapsulación de claves** (**KEM**, *Key Encapsulation Mechanism*). Se parece a un cifrado de clave pública pero hace una sola cosa: producir una clave compartida de 32 bytes. Tiene tres operaciones: **KeyGen** → $(ek, dk)$ (Alicia genera una clave de **encapsulación** pública y una de **decapsulación** secreta); **Encaps**$(ek)$ → $(K, ct)$ (Beto produce una clave $K$ y un texto cifrado $ct$ que la «encapsula»); y **Decaps**$(dk, ct)$ → $K$ (Alicia recupera la misma $K$).

Los papeles son **asimétricos**: en Diffie-Hellman los dos hacen lo mismo y se puede calcular una clave con la clave pública **fija** de cualquiera (como en **X3DH**, *Extended Triple Diffie-Hellman*, el acuerdo inicial de Signal del [capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html)). Con un KEM, quien encapsula manda algo y quien decapsula lo recibe; por eso Signal rediseñó parte de su protocolo (**PQXDH**, *Post-Quantum Extended Diffie-Hellman*, 2023) en lugar de cambiar una pieza.

**ML-KEM** (*Module-Lattice-based KEM*, **FIPS 203**) es la estandarización de **CRYSTALS-Kyber** (Bos, Ducas, Kiltz, Lepoint, Lyubashevsky, Schanck, Schwabe, Seiler y Stehlé, elegido por el NIST en julio de 2022; el estándar final es del 13 de agosto de 2024). Por dentro:

- **KeyGen**: se elige una matriz pública $A$ de polinomios, un secreto $s$ y un ruido $e$ pequeños, y se publica $t = A s + e$. La clave pública es $ek = (A, t)$ (en la práctica, una semilla que genera $A$) y la secreta es $dk = s$. Es exactamente el LWE de la sección anterior, en módulos.
- **Encaps**: Beto elige un mensaje aleatorio $m$ de 32 bytes, deriva con un hash $(K, r) = G(m, H(ek))$ y cifra $m$ con $ek$ al estilo Regev, usando $r$ como aleatoriedad, para obtener $ct$.
- **Decaps**: Alicia descifra $ct$ con $s$ y obtiene $m'$; **vuelve a derivar** $(K', r')$ y **vuelve a cifrar** $m'$ con $ek$: si el resultado es igual a $ct$, entrega $K'$; si no, entrega una clave pseudoaleatoria derivada de un secreto interno (el **rechazo implícito**).

Ese último paso, la **transformación de Fujisaki-Okamoto**, convierte un cifrado de Regev que solo resiste a quien mira en uno que resiste a quien **elige textos cifrados** y manda cosas raras para ver qué responde el que decapsula (la familia de ataques de Bleichenbacher y de Vaudenay de los capítulos 4 y 7). La lección: nunca se responde distinto a un mensaje mal formado.

*Diagrama: **ML-KEM-768 con los papeles de un apretón de TLS.** (1) Alicia genera $(ek, dk)$: $ek$ mide 1184 bytes y $dk$, 2400. (2) Manda $ek$ en el `ClientHello`. (3) Beto elige $m$, deriva $(K, r)$ y cifra. (4) Manda $ct$, de 1088 bytes, en el `ServerHello`. (5) Alicia descifra, vuelve a cifrar y compara; si coincide entrega $K$, y si no, una clave falsa. Los dos terminan con la misma $K$ de 32 bytes.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-5))

Hay tres variantes, con parámetros de seguridad crecientes (categorías 1, 3 y 5 del NIST, comparables en dificultad de ruptura a AES-128, AES-192 y AES-256):

| Variante | Módulo k | Clave pública | Clave secreta | Texto cifrado | Clave compartida |
|---|---|---|---|---|---|
| ML-KEM-512 | 2 | 800 bytes | 1632 bytes | 768 bytes | 32 bytes |
| ML-KEM-768 | 3 | 1184 bytes | 2400 bytes | 1088 bytes | 32 bytes |
| ML-KEM-1024 | 4 | 1568 bytes | 3168 bytes | 1568 bytes | 32 bytes |

Compara con X25519 (32 bytes por lado): ML-KEM-768 manda unas 35 veces más, con un costo de tiempo del mismo orden. El problema es el **tamaño**: un `ClientHello` con una clave de 1184 bytes ya no cabe en un paquete pequeño (lo verás en la práctica del apartado «Migrar: esquemas híbridos y agilidad criptográfica»). Y las **implementaciones** han tenido fugas por canal lateral («KyberSlash», 2023, divisiones que tardaban distinto según el secreto): se usa una biblioteca revisada.

## ML-DSA (Dilithium) y SLH-DSA (SPHINCS+) para firmar

Para firmar hay dos estándares con caminos muy distintos, a propósito: uno basado en retículos y otro basado solo en hashes.

**ML-DSA** (*Module-Lattice-based Digital Signature Algorithm*, **FIPS 204**, de CRYSTALS-Dilithium) es la **transformación de Fiat-Shamir** del [capítulo 11](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html) sobre retículos: la clave pública es un LWE en módulos y la firma, una prueba no interactiva de que se conoce el secreto. Su técnica de **abortos** (Lyubashevsky, 2009) descarta los intentos cuya respuesta, del tipo $s = k + c\,x$, filtraría información y repite con otro $k$. La firma sale rápido y mide entre 2420 y 4627 bytes, según el nivel.

**SLH-DSA** (*Stateless Hash-based Digital Signature Algorithm*, **FIPS 205**, de SPHINCS+) se apoya **solo en funciones hash**, la primitiva de la que menos dudas se tiene. Se construye por capas, a partir de una idea de 1979 (Lamport):

- **Firma de un solo uso (Lamport).** Para firmar 256 bits, Alicia genera 256 pares de números secretos, publica los hashes de todos y, al firmar, **revela** uno de cada par según el bit. Quien verifica hashea y compara. Es segura **una sola vez**: dos firmas revelan casi todos los secretos.
- **Árboles de Merkle** (Merkle, 1979, [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html)): se publica solo la **raíz** de un árbol de hashes sobre muchas claves de un solo uso, y cada firma lleva el camino hasta la raíz.
- **SPHINCS+** hace esto sin guardar **estado** (sin recordar qué clave ya se usó, error fatal si se restaura un respaldo): un hash del mensaje elige la clave de un solo uso entre un número astronómico de árboles organizados en una jerarquía (un «hiperárbol»), y se firma con una variante mejorada de Lamport, **WOTS+** (*Winternitz One-Time Signature*), y un árbol de pocos usos, **FORS** (*Forest Of Random Subsets*, bosque de subconjuntos aleatorios).

*Diagrama: **SLH-DSA en tres capas, con números de juguete.** A la izquierda, Lamport con 4 bits (en la realidad, 256): dos secretos por bit, publicados como hashes; para el mensaje `1 0 1 1` se revela un secreto de cada par (en verde). En el centro, un árbol de Merkle de cuatro claves de un solo uso: la clave pública es la raíz y la firma de la clave $K_3$ lleva $K_3$ y sus hermanos (en verde), con los que Beto sube hasta la raíz. A la derecha, el hiperárbol: cada hoja de un árbol firma la raíz del de abajo, la raíz de arriba es la clave pública (32 bytes) y, abajo, FORS firma el hash del mensaje; ese hash elige el camino, así que no hay contador. Abajo, tamaños.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-8))

La ventaja: la seguridad depende **solo** de que SHA-256 o **SHAKE** (*Secure Hash Algorithm KECCAK*, la variante de salida variable de SHA-3) sean buenos hashes, y la clave pública mide **32 o 64 bytes**. El costo: firmas **grandes** (de 7856 a 49 856 bytes) y firma lenta. Se reserva como seguro frente a un fallo futuro de los retículos y para firmas que se verifican poco (firmware, raíces de confianza). Existen también los esquemas con estado **LMS** (*Leighton-Micali Signature*) y **XMSS** (*eXtended Merkle Signature Scheme*), en el [RFC 8554](https://www.rfc-editor.org/rfc/rfc8554) y su familia, que exigen no reutilizar un contador, y **FN-DSA** (de Falcon), con firmas más chicas pero aritmética de punto flotante difícil de implementar sin fugas.

## Los estándares del NIST (2024) y el tamaño de las claves

El NIST abrió el concurso en 2016 y tras tres rondas eligió en julio de 2022 Kyber, Dilithium, Falcon y SPHINCS+. Los tres primeros estándares finales se publicaron el **13 de agosto de 2024**:

| Estándar | Nombre | Para qué | Familia |
|---|---|---|---|
| **FIPS 203** | ML-KEM | acordar claves | retículos (módulo-LWE) |
| **FIPS 204** | ML-DSA | firmar | retículos (módulo-LWE y módulo-SIS, *Short Integer Solution*) |
| **FIPS 205** | SLH-DSA | firmar | funciones hash |

En marzo de 2025 el NIST agregó **HQC** (*Hamming Quasi-Cyclic*), basado en **códigos correctores de errores**, como KEM de respaldo por si los retículos cayeran. La **NSA** (*National Security Agency*, EE. UU.), en su suite **CNSA 2.0** (*Commercial National Security Algorithm Suite*, 2022), pide ML-KEM-1024 y ML-DSA-87, con migración entre 2030 y 2035.

Los tamaños son lo que más cambia en la práctica: ML-DSA-44, 65 y 87 miden 1312, 1952 y 2592 bytes de clave pública y 2420, 3309 y 4627 de firma; SLH-DSA-SHA2-128s y 128f, 32 de clave y 7856 y 17 088 de firma; contra los 32 y 64 de Ed25519 y los 256 y 256 de RSA-2048.

*Diagrama: **Cuánto pesan las claves y las firmas, en bytes y en escala logarítmica.** Cada barra es un tamaño real: X25519, ML-KEM-768 (clave pública y texto cifrado), el híbrido X25519MLKEM768 (1216 del cliente y 1120 del servidor), y las firmas de Ed25519, RSA-2048, ML-DSA-44 (solo la firma), ML-DSA-65 (clave pública y firma) y SLH-DSA-128s y 128f (la firma). Las poscuánticas son de decenas a cientos de veces más grandes.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-6))

Una cadena de certificados de TLS lleva **varias firmas y claves públicas**: con ML-DSA-65 son del orden de 15 000 bytes más, que duelen cuando cada paquete cuenta. Por eso se trabaja en alternativas (certificados con árboles de Merkle, cadenas comprimidas) mientras los KEM ya van adelante.

### Práctica (en la terminal): Genera claves y firmas ML-KEM, ML-DSA y SLH-DSA con OpenSSL 3.5 y mide cada tamaño

Necesitas **OpenSSL 3.5 o más** (abril de 2025; trae los tres algoritmos): compruébalo con `openssl version`. En Windows viene con Git for Windows (en PowerShell, `& "C:\Program Files\Git\mingw64\bin\openssl.exe"` si no está en el `PATH`); en Linux tu distribución puede traer una anterior (usa un contenedor o compila la 3.5); en macOS, `brew install openssl@3`. Trabaja en la carpeta `cripto`. Primero, un acuerdo de claves con ML-KEM-768:

```
openssl genpkey -algorithm ML-KEM-768 -out kem.pem
openssl pkey -in kem.pem -pubout -out kem.pub
openssl pkeyutl -encap -pubin -inkey kem.pub -out kem.ct -secret kem.ss1
openssl pkeyutl -decap -inkey kem.pem -in kem.ct -secret kem.ss2
```

Compara los archivos: `kem.ct` mide 1088 bytes y `kem.ss1` y `kem.ss2`, 32 e iguales (PowerShell: `(Get-Item kem.ct).Length` y `fc.exe /b kem.ss1 kem.ss2`; Git Bash: `wc -c` y `cmp`). Luego firma `mensaje.txt` con ML-DSA-65 y compara con otros algoritmos:

```
openssl genpkey -algorithm ML-DSA-65 -out dsa.pem
openssl pkey -in dsa.pem -pubout -out dsa.pub
openssl pkeyutl -sign -inkey dsa.pem -rawin -in mensaje.txt -out dsa.sig
openssl pkeyutl -verify -pubin -inkey dsa.pub -rawin -in mensaje.txt -sigfile dsa.sig
openssl genpkey -algorithm SLH-DSA-SHA2-128s -out slh.pem
openssl pkeyutl -sign -inkey slh.pem -rawin -in mensaje.txt -out slh.sig
openssl genpkey -algorithm ED25519 -out ed.pem
openssl pkeyutl -sign -inkey ed.pem -rawin -in mensaje.txt -out ed.sig
```

Qué observar: las firmas deben medir **3309** bytes (ML-DSA-65), **7856** (SLH-DSA-SHA2-128s) y **64** (Ed25519), como en la tabla. La clave pública binaria (`openssl pkey -in dsa.pem -pubout -outform DER`) mide 1974 bytes para ML-DSA-65: los 1952 de la clave más 22 de cabecera. Mide el tiempo (`time` en Bash, `Measure-Command` en PowerShell): ML-DSA firma en una fracción de milisegundo y SLH-DSA-128s tarda mucho más; `SLH-DSA-SHA2-128f` firma más rápido, pero su firma mide 17 088 bytes.

## Migrar: esquemas híbridos y agilidad criptográfica

Reemplazar un algoritmo de cuarenta años por uno de siete es una apuesta, y este curso enseña que los algoritmos nuevos se rompen. En 2022 pasó **dos veces en el propio concurso**: **Rainbow** (firmas multivariadas, finalista) cayó con un laptop en un fin de semana, y **SIKE** (isogenias, cuarta ronda) cayó con **un solo núcleo** en una hora, a manos de Castryck y Decru ([artículo](https://eprint.iacr.org/2022/975)). La confianza en un esquema nuevo no se hereda del concurso.

> **Un caso real.** Antes del estándar, Google y Cloudflare probaron acuerdos de claves poscuánticos en TLS con tráfico real (2018 y 2019) y lo hicieron en modo **híbrido**: cada conexión combinaba X25519 con un esquema poscuántico. Cuando en 2022 se rompió SIKE, ninguna conexión híbrida quedó expuesta: seguían protegidas por X25519 contra todo lo que no fuera un computador cuántico. El costo del híbrido es un puñado de bytes y el seguro cubre dos riesgos a la vez.

Un **esquema híbrido** (*hybrid*) ejecuta **los dos** algoritmos y deriva la clave de **ambos secretos juntos**. En TLS 1.3 es el grupo **`X25519MLKEM768`** (código `0x11EC`, en un borrador del IETF): el `key_share` del cliente lleva la clave de encapsulación de ML-KEM-768 (1184 bytes) **seguida** de la clave X25519 (32), 1216 en total; el del servidor, el texto cifrado de ML-KEM (1088) seguido de los 32 de X25519, 1120. Los dos secretos (32 + 32 bytes) se **concatenan** en ese mismo orden, ML-KEM primero (el nombre del grupo va al revés de la concatenación), y entran al HKDF del [capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html) en lugar del único $g^{ab}$. Para abrir la sesión hay que romper **los dos**: la seguridad es la del **más fuerte**. Chrome activó por defecto un híbrido con Kyber, el precursor de ML-KEM, en la versión 124 (abril de 2024) y pasó a ML-KEM en la 131 (noviembre de 2024); OpenSSL 3.5 lo trae primero en su lista, OpenSSH 10.0 usa `mlkem768x25519-sha256` por defecto (abril de 2025), Signal añadió Kyber en 2023 (PQXDH) e iMessage, en 2024 (PQ3).

### Práctica (en la terminal): Haz un apretón de TLS 1.3 con el grupo híbrido X25519MLKEM768 y mide cuánto crece el `ClientHello`

Vuelve a usar el servidor de la práctica del [capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html) (`localhost.crt`, `localhost.key` y `ca.crt` en la carpeta `cripto`) con OpenSSL 3.5 o más. En la **terminal 1**, el servidor, que solo acepta el grupo híbrido:

```
openssl s_server -accept 4433 -cert localhost.crt -key localhost.key -tls1_3 -groups X25519MLKEM768 -www
```

En la **terminal 2**, el cliente. Cuando termine el apretón, escribe `GET / HTTP/1.0`, dos veces Enter, y después `Q` y Enter:

```
openssl s_client -connect localhost:4433 -tls1_3 -groups X25519MLKEM768 -CAfile ca.crt -msg
```

Qué observar: la línea `Negotiated TLS1.3 group: X25519MLKEM768` y los mensajes `ClientHello` de 1395 bytes (`length 0573`) y `ServerHello` de 1210 (`length 04ba`), contra los 219 y 122 del capítulo 10: el `key_share` creció de 32 a 1216 bytes del cliente y a 1120 del servidor (1088 del texto cifrado más 32 de X25519). El resto del apretón es idéntico, y la autenticación sigue con Ed25519, que todavía **no** es poscuántica: el híbrido protege la confidencialidad, no la identidad del servidor. Prueba un servidor con `-groups X25519` y un cliente con `-groups X25519MLKEM768:X25519` (se negocia X25519), y uno con el híbrido y otro con `-groups X25519` (falla: no hay grupo común).

Pero migrar no es solo cambiar algoritmos. Hace falta **agilidad criptográfica** (*cryptographic agility*): que cambiar de algoritmo sea configuración y no rediseño. En la práctica:

1. **Inventariar** dónde se usa clave pública (TLS, SSH, VPN, firma de código, certificados, claves envueltas): una **lista de materiales criptográficos** (**CBOM**, *Cryptographic Bill of Materials*), como la de software.
2. **No fijar el algoritmo en el formato**: cada firma o certificado dice qué algoritmo usó y deja espacio de **tamaño variable**; un campo de 256 bytes no sirve para una firma de 3309.
3. **Negociar**, como TLS (`supported_groups`, `signature_algorithms`).
4. **Probar el tamaño**: un `ClientHello` ya no cabe en un paquete y varias **cajas intermedias** (firewalls, balanceadores) se rompían al verlo fragmentado.
5. **Priorizar**: primero lo que se graba y se abre después (el acuerdo de claves), luego lo que dura (raíces, firmware), luego el resto.
6. **Poder volver atrás**: desactivar un algoritmo roto en horas. SIKE mostró que la agilidad sirve también para abandonar.

> **En la práctica.** Un equipo que empieza hoy **inventaría** sus usos de TLS, SSH y VPN, **activa el híbrido** para el acuerdo de claves donde ambos extremos lo soporten, mide latencia, fallos y tamaño del `ClientHello`, y **deja las firmas para después**, salvo las de vida larga.

## Distribución cuántica de claves: el protocolo BB84

Todo lo anterior es matemática que corre en computadores comunes y **resiste** a los cuánticos. Hay otra respuesta, de naturaleza distinta: usar la **física cuántica** misma para acordar una clave. No es criptografía poscuántica (no se ejecuta en un computador común: **necesita hardware cuántico**, con fuentes de fotones, fibra o espacio libre y detectores) y se llama **distribución cuántica de claves** (*quantum key distribution*, QKD). El protocolo fundador es **BB84** (Charles Bennett y Gilles Brassard, 1984).

Se apoya en dos hechos físicos: **medir un estado cuántico lo perturba** y **un estado desconocido no se puede copiar** (teorema de no clonación, Wootters y Zurek, 1982). Un fotón polarizado se prepara en una de dos **bases**: la **rectilínea** (+, polarizaciones 0° y 90°) o la **diagonal** (×, 45° y 135°). Medido con la base con que se preparó, da el bit sin error; medido con la otra, da un 0 o un 1 **al azar** y pierde su estado. Quien no sabe la base de cada fotón no puede leerlo sin perturbarlo.

El protocolo, con Alicia (emisora) y Beto (receptor):

1. Alicia elige **bits** al azar y, para cada uno, una **base** al azar, y manda un fotón polarizado según el bit y la base.
2. Beto mide cada fotón en una base elegida **al azar** (independiente de la de Alicia).
3. Por un canal clásico **público**, Beto dice con qué base midió cada fotón y Alicia le dice cuáles coinciden (nunca los bits). Se **descartan** las posiciones en que las bases difieren: es la **criba** (*sifting*), y queda la mitad de los fotones, con **bits idénticos** en ambos si no hubo ruido ni espía.
4. Comparan **una muestra** de la clave cribada en público (que luego descartan) para estimar el **error**. Si es alto, **abandonan**.
5. Con códigos de corrección de errores arreglan las diferencias pequeñas y con **amplificación de privacidad** (un hash que acorta la clave) borran lo poco que Eva pudiera saber.

*Diagrama: **BB84 con ocho fotones.** Alicia elige bits `0 1 1 0 1 0 0 1` y bases `+ × × + + × + ×`; Beto mide con bases al azar `+ + × × + × × ×`. Donde las bases coinciden (posiciones 1, 3, 5, 6 y 8), Beto lee el bit de Alicia; donde no, obtiene un resultado al azar. La clave cribada es `0 1 1 0 1`. Si Eva intercepta y reenvía, mide con la base equivocada la mitad de las veces y, en esos casos, Beto se equivoca con probabilidad 1/2: la clave cribada tiene un 25 % de errores.* ([ver el diagrama](https://aaramirez.github.io/criptografia/12-poscuantica.html#12-diagrama-7))

Por qué delata a Eva: si intercepta y reenvía, no sabe con qué base se preparó cada fotón. Acierta la base la mitad de las veces (y entonces no perturba nada). Cuando falla, su medición da un resultado al azar y reenvía un fotón en la base equivocada; si en esa posición Alicia y Beto usaron la misma base, Beto lee un bit equivocado la mitad de las veces. El error en la clave cribada sube a $\tfrac12 \cdot \tfrac12 = 25\,\%$, y la comparación de una muestra de unas decenas de bits lo delata casi con certeza. La garantía viene de la **física**, no de una suposición de dificultad.

> **Laboratorio interactivo: BB84 con fotones simulados: Alicia y Beto eligen bases al azar; activa a Eva y mira cómo sube la tasa de error en la clave comparada**
>
> Manda entre 20 y 400 fotones con Eva activa o no y un ruido natural del canal. La tabla muestra los primeros 12 fotones, qué bases usó cada uno, qué lee Beto y cuáles son parte de la clave cribada (los errores aparecen en rojo). A la derecha ves la tasa de error de la clave (**QBER**, *Quantum Bit Error Rate*, tasa de error de bits cuánticos) contra el umbral de abandono del 11 %. Sin Eva y sin ruido la clave coincide siempre; con Eva el error ronda el 25 %. «Promedio de 200 envíos» lo mide con muchas repeticiones.
>
> Cada fotón se manda en una de dos bases (+ rectilínea o × diagonal) y se mide en una base al azar: si coinciden, Beto lee el bit de Alicia; si no, un 0 o un 1 al azar. Por el canal público comparan solo las bases y se quedan con las posiciones coincidentes (la clave cribada); luego sacrifican una muestra de esa clave para estimar el error. Eva intercepta y reenvía: mide con una base al azar y manda un fotón nuevo en esa base; si falla la base (la mitad de las veces), el fotón reenviado da un resultado equivocado a Beto con probabilidad 1/2, de modo que el error de la clave sube al 25 %. El ruido natural del canal suma errores que no son de Eva, pero que Alicia y Beto no pueden distinguir de los suyos. Semilla fija en cada envío (cada pulsación usa la siguiente).
>
> Se usa en la página: https://aaramirez.github.io/criptografia/12-poscuantica.html#12-lab-3

Los **límites prácticos** explican por qué casi nadie lo usa fuera de la investigación: los fotones se pierden en la fibra (unos cientos de kilómetros sin repetidores cuánticos, así que hay que usar **nodos de confianza** que ven la clave, o satélites como el chino Micius, 2017); la tasa va de kilobits a unos megabits por segundo, así que la clave alimenta un AES; el canal clásico debe estar **autenticado** (si no, Eva es el intermediario del [capítulo 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html)), lo que exige un secreto previo o una firma: QKD **extiende** una clave, no la crea de la nada; y los detectores reales tienen canales laterales (ataques de cegamiento, Lydersen y otros, 2010). Además es punto a punto y con hardware dedicado.

Por eso las agencias de seguridad de varios países (la NSA, la **ANSSI** francesa, la **BSI** alemana y el **NCSC** británico: las agencias nacionales de ciberseguridad) recomiendan **criptografía poscuántica** sobre QKD para la mayoría de los casos: es software, escala y funciona sobre Internet. QKD tiene su lugar en enlaces especiales (entre centros de datos dentro de un país, redes de investigación), donde su garantía física compensa el costo.

## La idea clave

La clave pública del curso (RSA, Diffie-Hellman, curvas elípticas) cae con Shor y hay que **reemplazarla**; la simétrica y los hashes solo se debilitan y se salvan con **256 bits**. La amenaza es de hoy por «cosechar ahora, descifrar después», y el reemplazo se apoya en retículos (**LWE** en **ML-KEM** y **ML-DSA**) y en hashes (**SLH-DSA**), con claves y firmas de kilobytes. Como son algoritmos jóvenes (SIKE cayó en una hora), se migra con **híbridos** y con **agilidad criptográfica**: diseñar para poder cambiar de algoritmo **antes** de que haga falta. BB84 es otra respuesta, con física en vez de matemática, de alcance limitado.

## Pruébate

### Pruébate

- **¿Por qué alargar RSA de 2048 a 16 384 bits no protege de un computador cuántico, pero alargar AES de 128 a 256 sí?**
  Respuesta: Shor factoriza en tiempo **polinomial**: la clave larga solo exige una máquina algo mayor. Grover es **cuadrático**: $2^n$ baja a $2^{n/2}$, así que con 256 bits quedan $2^{128}$ pasos.
- **Un hospital cifra expedientes con TLS y deben seguir secretos 30 años; migrar le lleva 5 y el computador cuántico se estima en 20. ¿Está en riesgo, y por qué no lo salva el secreto hacia adelante?**
  Respuesta: Sí: $x + y = 35 > z = 20$. El secreto hacia adelante clásico protege contra el robo de la clave del servidor, no contra quien resuelve el logaritmo discreto de $g^a$ y $g^b$ de cada grabación, que es lo que hace Shor.
- **¿Por qué ML-KEM vuelve a cifrar y compara al decapsular?**
  Respuesta: Es la transformación de Fujisaki-Okamoto: si $ct$ no es lo que habría producido un encapsulador honesto, se entrega una clave falsa. Así no se responde distinto a textos cifrados mal formados, el material de los ataques de texto cifrado elegido.
- **¿Qué ventaja y qué costo tiene SLH-DSA frente a ML-DSA?**
  Respuesta: Solo depende de la seguridad de la función hash y su clave mide 32 a 64 bytes; pero sus firmas miden 7856 a 49 856 bytes y firmar es lento.
- **¿Qué protege el híbrido X25519MLKEM768 que no protege X25519 solo, y qué cubre que no cubriría ML-KEM solo?**
  Respuesta: Frente a X25519 solo, protege de un computador cuántico; frente a ML-KEM solo, de un fallo del esquema nuevo (como el de SIKE): hay que romper los dos. La autenticación del servidor no cambia.
- **En BB84, ¿por qué Eva produce un 25 % de error y no un 50 %?**
  Respuesta: Acierta la base la mitad de las veces y entonces no perturba nada; falla la otra mitad y Beto lee mal con probabilidad 1/2: $\tfrac12 \cdot \tfrac12 = \tfrac14$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se hacen certificados con firmas dobles (clásica y poscuántica) y por qué se proponen árboles de Merkle para comprimir las cadenas?
   Pista: busca «Merkle Tree Certificates» y «composite signatures ML-DSA».
2. ¿Qué pasa con QKD si la fuente manda dos fotones iguales en una pulsación?
   Pista: busca «photon number splitting attack decoy states».
3. ¿Cómo funciona HQC por dentro: qué es un código corrector de errores y qué papel juega allí el ruido, comparado con el de LWE?
   Pista: busca «HQC code-based KEM Hamming Quasi-Cyclic specification».
4. ¿Qué es SIS (*Short Integer Solution*) y qué relación tiene con LWE en ML-DSA?
   Pista: busca «Module-SIS Module-LWE Dilithium security».
5. ¿Qué relación tienen los retículos y LWE con el cifrado homomórfico?
   Pista: busca «fully homomorphic encryption LWE Gentry bootstrapping».

## Para saber más

### Para saber más

- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) · el estándar, en inglés
- [FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final) · el estándar de firmas
- [FIPS 205: Stateless Hash-Based Digital Signature Standard (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final) · el estándar de firmas con hashes
- [Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/abs/quant-ph/9508027) · Shor, 1994
- [How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917) · Gidney, 2025
- [An efficient key recovery attack on SIDH](https://eprint.iacr.org/2022/975) · Castryck y Decru, 2022: cómo cayó SIKE
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final) · el calendario de transición, versión final
- [Quantum Resistance and the Signal Protocol](https://signal.org/blog/pqxdh/) · PQXDH, el primer protocolo de mensajería con Kyber, precursor de ML-KEM
- [CryptoHack: retos de retículos](https://cryptohack.org/challenges/) · práctica con LLL y reducción de base
- [A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · Boneh y Shoup, en línea; el capítulo de criptografía de retículos
