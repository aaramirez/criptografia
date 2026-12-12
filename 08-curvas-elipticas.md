---
titulo: "Curvas elípticas"
curso: "Criptografía"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/criptografia/08-curvas-elipticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Curvas elípticas

*El capítulo 6 acordó claves con potencias dentro del grupo multiplicativo módulo un primo, y el capítulo 7 usó la factorización. Ambos tienen una debilidad: existen algoritmos subexponenciales contra ellos, y por eso las claves crecen tanto (2.048 y 3.072 bits). Este capítulo cambia el grupo por otro hecho de los puntos de una curva, donde esos algoritmos no funcionan: el mismo Diffie-Hellman da la misma seguridad con claves unas diez veces más cortas. Dibujas la suma de puntos, la recorres sobre un campo pequeño, calculas un ECDH a mano y ves por qué implementarlo mal filtra la clave.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/08-curvas-elipticas.html.

El material de Computación está en proceso de curado: puede tener errores.

## La curva y = x³ + ax + b sobre los reales: la suma de puntos dibujada

Diffie-Hellman (capítulo 6) funciona en cualquier **grupo** (*group*) donde elevar a una potencia sea fácil y deshacerlo sea difícil. El grupo multiplicativo módulo $p$ fue el primero. Neal **Koblitz** y Victor **Miller** propusieron, cada uno por su cuenta en 1985, usar otro: el de los puntos de una **curva elíptica** (*elliptic curve*), y la idea ha resistido cuarenta años de criptoanálisis sin ataques generales: hoy la usan **TLS** (*Transport Layer Security*), Signal, **SSH** (*Secure Shell*), Bitcoin y las llaves de acceso.

Una curva elíptica, en su forma de Weierstrass, es el conjunto de puntos $(x, y)$ que cumplen

$$
y^2 = x^3 + ax + b, \qquad 4a^3 + 27b^2 \ne 0,
$$

más un punto especial $\mathcal{O}$, el **punto en el infinito** (*point at infinity*). La condición del discriminante pide que la curva no tenga picos ni cruces. (No tiene nada que ver con una elipse: el nombre viene de las integrales elípticas que sirven para medir el arco de una elipse y que se resuelven con estas curvas.) Para dibujarla se usa $y^2 = x^3 - x + 1$ sobre los números reales: dos ramas simétricas respecto del eje $x$.

> **Imagínalo así.** Imagina la curva como una pista sobre una mesa, y suma puntos con una regla de carpintero. Para sumar dos puntos $P$ y $Q$, apoyas la regla sobre los dos y miras dónde corta la pista por **tercera** vez (una recta corta una curva de este tipo en tres puntos, contados con repetición). Ese tercer punto no es la suma: la suma es su **reflejo** en el eje horizontal, como si doblaras la mesa por el eje. Dos movimientos de regla y un espejo, y obtienes un tercer punto de la misma curva. Esa regla de tres pasos es la operación del grupo.

La operación es una suma, $P + Q$, y se define así:

1. Si $P = \mathcal{O}$, $P + Q = Q$ (y al revés): $\mathcal{O}$ es el **neutro**.
2. Si $Q = -P$, donde $-(x, y) = (x, -y)$, la recta por $P$ y $Q$ es vertical y no corta la curva en un tercer punto: $P + Q = \mathcal{O}$.
3. En otro caso, se traza la recta por $P$ y $Q$ (o la tangente en $P$ si $P = Q$), se toma su tercer punto de corte $R$ y se define $P + Q = -R$.

Para calcular el tercer punto no hace falta dibujar. Con $P = (x_1, y_1)$ y $Q = (x_2, y_2)$ distintos, la recta tiene pendiente $\lambda = \frac{y_2 - y_1}{x_2 - x_1}$ y ecuación $y = \lambda x + \nu$. Al sustituirla en la curva queda $x^3 - \lambda^2 x^2 + \cdots = 0$, un polinomio cúbico cuyas tres raíces son $x_1$, $x_2$ y la $x_3$ buscada; por las fórmulas de Vieta, la suma de las raíces es $\lambda^2$, o sea $x_3 = \lambda^2 - x_1 - x_2$. Y el reflejo cambia el signo de la $y$:

$$
x_3 = \lambda^2 - x_1 - x_2, \qquad y_3 = \lambda(x_1 - x_3) - y_1,
$$

con $\lambda = \dfrac{y_2 - y_1}{x_2 - x_1}$ si $P \ne Q$ y $\lambda = \dfrac{3x_1^2 + a}{2y_1}$ si $P = Q$ (la pendiente de la tangente, que sale derivando $y^2 = x^3 + ax + b$ de forma implícita). Un ejemplo con números enteros en $y^2 = x^3 - x + 1$: $P = (-1, 1)$ y $Q = (0, 1)$ están en la curva ($1 = -1 + 1 + 1$ y $1 = 0 - 0 + 1$); la recta es $y = 1$, con $\lambda = 0$, que corta en $(1, 1)$; entonces $P + Q = (1, -1)$.

*Diagrama: **Sumar dos puntos.** En la curva $y^2 = x^3 - x + 1$, la recta por $P = (-1, 1)$ y $Q = (0, 1)$ corta la curva en un tercer punto $(1, 1)$ (círculo hueco); su reflejo respecto del eje $x$ es $P + Q = (1, -1)$ (círculo verde). A la derecha, las fórmulas con estos números y por qué el neutro es el infinito.* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-1))

Hay dos casos especiales que el laboratorio permite probar. **Doblar** un punto ($P = Q$) usa la tangente: con $P = (0, 1)$ la pendiente es $\lambda = (3 \cdot 0 - 1)/2 = -\tfrac12$, la tangente corta de nuevo en $(\tfrac14, \tfrac78)$ y $2P = (\tfrac14, -\tfrac78)$. Y sumar $P$ con su opuesto da $\mathcal{O}$.

*Diagrama: **Los dos casos especiales.** A la izquierda, doblar $P = (0, 1)$: la tangente corta la curva en $(\tfrac14, \tfrac78)$ y su reflejo es $2P = (\tfrac14, -\tfrac78)$. A la derecha, $P = (1, 1)$ y $-P = (1, -1)$ están en la misma vertical, que no corta la curva en un tercer punto: $P + (-P) = \mathcal{O}$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-2))

Con esta operación, la curva más $\mathcal{O}$ forma un **grupo abeliano** (*abelian group*): hay neutro, cada punto tiene inverso y la suma es conmutativa y asociativa. La asociatividad ($(P+Q)+R = P+(Q+R)$) es la única propiedad que no es evidente de la definición geométrica; se demuestra con el teorema de Bézout sobre las intersecciones de curvas, o con un cálculo algebraico largo que se hace una vez. Aquí se acepta; lo que importa es que, gracias a ella, se puede hablar de «$3P$» sin ambigüedad.

> **Laboratorio interactivo: Suma de puntos en vivo: arrastra P y Q sobre la curva y mira la recta, el tercer punto y su reflejo**
>
> Arrastra $P$ (azul sólido) y $Q$ (azul claro) por la curva $y^2 = x^3 - x + 1$, o mueve los deslizadores. Verás la recta, el tercer punto de corte (círculo hueco) y su reflejo, que es $P + Q$, junto con la pendiente $\lambda$ y las fórmulas con los números actuales. Prueba «$Q = P$» para doblar con la tangente y «$Q = -P$» para ver que la recta vertical da el infinito.
>
> Se puede arrastrar P y Q con el puntero, o mover los deslizadores. P y Q siempre se quedan sobre la curva: se elige la x y la rama (arriba o abajo). Para que no sea un truco visual, la suma se calcula con las fórmulas del capítulo y la figura solo la dibuja.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-lab-1

## La misma curva sobre un campo finito

Una criptografía con números reales sería inútil: la computadora redondea, y la suma de $P$ muchas veces no sería exacta. Se usan **campos finitos** (*finite fields*): se toma un primo $p$ y se hace todo módulo $p$. Los puntos son los pares $(x, y)$ con $x, y \in \{0, \dots, p-1\}$ que cumplen $y^2 \equiv x^3 + ax + b \pmod p$, más $\mathcal{O}$. Las **mismas fórmulas** valen: la división se vuelve multiplicar por el inverso módulo $p$ (con el algoritmo extendido de Euclides, de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)), y las propiedades del grupo se conservan, porque su demostración es algebraica y no usa dibujos.

La curva de juguete del curso es $y^2 = x^3 + 2x + 2$ sobre $\mathbb{F}_{17}$ (el campo de enteros módulo 17). Tiene 18 puntos con coordenadas y $\mathcal{O}$: 19 en total, un número primo. Un grupo cuyo orden es primo es **cíclico** (*cyclic*) y cualquier punto distinto de $\mathcal{O}$ lo genera. Con el punto $G = (5, 1)$:

- $2G$: $\lambda = (3 \cdot 5^2 + 2) \cdot (2 \cdot 1)^{-1} = 77 \cdot 2^{-1} \equiv 9 \cdot 9 = 81 \equiv 13 \pmod{17}$, así que $x_3 = 13^2 - 10 = 159 \equiv 6$ y $y_3 = 13(5 - 6) - 1 = -14 \equiv 3$: $2G = (6, 3)$.
- $3G = G + 2G$: $\lambda = (3 - 1)/(6 - 5) = 2$, $x_3 = 4 - 5 - 6 \equiv 10$, $y_3 = 2(5 - 10) - 1 \equiv 6$: $3G = (10, 6)$.
- Y así sucesivamente: $4G = (3, 1)$, $5G = (9, 16)$, $6G = (16, 13)$, $7G = (0, 6)$, ..., $18G = (5, 16) = -G$ y $19G = \mathcal{O}$.

Cuántos puntos tiene una curva sobre $\mathbb{F}_p$ lo acota el **teorema de Hasse** (1933): el número $N$ de puntos cumple $|N - (p + 1)| \le 2\sqrt p$. Con $p = 17$, $N$ está entre 10 y 26, y vale 19. Para $p$ de 256 bits, $N$ es casi $p$, con un error de unos 128 bits. Calcular $N$ exactamente para una curva dada es posible con el algoritmo de Schoof (1985), y los estándares publican curvas cuyo orden ya se conoce.

*Diagrama: **La curva sobre $\mathbb{F}_{17}$.** Los 18 puntos con coordenadas, en una cuadrícula de $17 \times 17$, cada uno con el $k$ para el que es $kG$, $G = (5, 1)$. Parecen caer al azar: el orden de los múltiplos no sigue ningún patrón visible, y eso es lo que se aprovecha. Son simétricos respecto de $y = 8{,}5$ ($P$ y $-P$).* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-3))

> **Laboratorio interactivo: La curva sobre un campo pequeño: mira los puntos dispersos y recorre el ciclo que genera un punto**
>
> Elige el primo $p$, los coeficientes $a$ y $b$ y un punto de partida; el laboratorio cuenta los puntos, comprueba el teorema de Hasse y recorre los múltiplos $kG$ uno por uno. Con la curva del curso (17, 2, 2) y $G = (5, 1)$, el ciclo tiene 19 puntos. Abajo, calcula un **ECDH** (*Elliptic Curve Diffie-Hellman*, Diffie-Hellman con curvas elípticas) completo con la curva elegida: Alicia con $a = 3$ y Beto con $b = 7$ obtienen el mismo secreto $(6, 3)$.
>
> Sobre un campo finito no hay curva que dibujar: son puntos sueltos que parecen dispersos al azar, pero cumplen la misma suma (la fórmula de λ, ahora con inversos módulo p). Cada punto es (x, y) con 0 ≤ x, y < p. Con la curva del curso, G = (5, 1) genera 19 puntos y 19G = O.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-lab-2

## Multiplicar un punto por un escalar: doblar y sumar

La operación que importa en criptografía no es la suma de dos puntos distintos, sino la **multiplicación por un escalar** (*scalar multiplication*): dado un punto $G$ y un entero $k$, calcular

$$
kG = \underbrace{G + G + \cdots + G}_{k \text{ veces}}.
$$

Sumar $G$ consigo mismo $k$ veces sería exponencial en el tamaño de $k$ (para $k$ de 256 bits, $2^{256}$ sumas). Se hace como en la exponenciación rápida del capítulo 6, con otro nombre: **doblar y sumar** (*double-and-add*). Se recorre $k$ en binario de izquierda a derecha; en cada bit se dobla el acumulador, y si el bit es 1 se suma $G$. Con $k = 11 = 1011_2$ y la curva de juguete:

| bit | operación | acumulador |
|---|---|---|
| 1 | empezar | $G = (5, 1)$ |
| 0 | doblar | $2G = (6, 3)$ |
| 1 | doblar y sumar $G$ | $4G = (3, 1)$, luego $5G = (9, 16)$ |
| 1 | doblar y sumar $G$ | $10G = (7, 11)$, luego $11G = (13, 10)$ |

Un $k$ de 256 bits cuesta unos 256 doblados y, en promedio, 128 sumas: unos cientos de operaciones con números de 256 bits, en microsegundos. **Calcular $kG$ es fácil.** La pregunta es qué tan fácil es deshacerlo.

## El logaritmo discreto en la curva y por qué no hay criba

Si $G$ y $kG$ son públicos, ¿puede Eva recuperar $k$? Ese es el **problema del logaritmo discreto en curvas elípticas** (*elliptic curve discrete logarithm problem*, ECDLP). Es el análogo del logaritmo discreto módulo $p$ del capítulo 6, y la seguridad de todo lo que viene (ECDH, **ECDSA**, *Elliptic Curve Digital Signature Algorithm*, algoritmo de firma digital con curvas elípticas, y Ed25519, una firma sobre una curva de Edwards) descansa en que sea difícil.

Los algoritmos del capítulo 6 que funcionan en **cualquier** grupo valen aquí: el paso de bebé y paso de gigante, y el **rho de Pollard** (1978), que encuentra el logaritmo en unos $\sqrt{\pi n / 4}$ pasos con memoria casi constante, para un grupo de orden primo $n$. Con $n \approx 2^{256}$, son unos $2^{128}$ pasos: fuera de alcance. **Pohlig-Hellman** descompone el problema en los factores primos del orden, y por eso se eligen curvas de **orden primo** (o casi): no hay nada que descomponer.

Lo notable es lo que **no** funciona. Módulo $p$, el logaritmo discreto cae ante la **criba de cuerpo de números** y otros métodos de **cálculo de índices** (*index calculus*) en tiempo subexponencial, y por eso hacen falta claves de 2.048 bits o más. Esos métodos funcionan porque los enteros se factorizan en primos pequeños: se buscan muchas relaciones entre potencias «suaves» (que solo tienen factores pequeños) y se resuelve un sistema de ecuaciones. En una curva elíptica no hay un análogo de «factorizar en primos pequeños»: un punto no se descompone en puntos más pequeños, y nadie ha encontrado una noción de suavidad que funcione. Para grupos genéricos se sabe además una **cota inferior**: ningún algoritmo que solo use la operación del grupo puede ir mejor que $\Omega(\sqrt n)$ (Nechaev, 1994, y Shoup, 1997). Eso no prueba que el ECDLP en una curva concreta sea difícil, pero explica por qué, en cuarenta años, el mejor ataque general sigue siendo el rho de Pollard.

La consecuencia práctica, según la comparación del **NIST** (*National Institute of Standards and Technology*, de EE. UU.), es la de la figura: para la misma seguridad, una curva de 256 bits equivale a un RSA o Diffie-Hellman de 3.072 bits.

*Diagrama: **Tamaño de clave para el mismo nivel de seguridad** (NIST SP 800-57, parte 1): 112 bits de seguridad piden RSA de 2.048 bits o una curva de 224; 128 bits, 3.072 contra 256; 192 bits, 7.680 contra 384; y 256 bits, 15.360 contra 512. La diferencia se abre a medida que sube el nivel.* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-6))

Hay excepciones, y conviene conocerlas porque definen qué curvas se aceptan (sección 7): en las **curvas anómalas** (con $N = p$) el ataque de Smart (1999) resuelve el logaritmo en tiempo polinómico; en las **supersingulares** y en otras de «grado de inmersión» bajo el ataque MOV (Menezes, Okamoto y Vanstone, 1993) lo reduce a un logaritmo discreto en un campo, donde sí hay criba. Las curvas estándar se eligen para evitar todos esos casos. Como ocurre con RSA, la computadora cuántica los rompe a todos: el algoritmo de Shor resuelve el ECDLP, por lo que la migración del capítulo 12 también incluye a las curvas.

## ECDH y las curvas que se usan: P-256 y Curve25519

El **Diffie-Hellman con curvas elípticas** (ECDH) es el protocolo del capítulo 6 con las potencias reemplazadas por múltiplos: cada $g^a$ se vuelve $aG$. Alicia elige un escalar secreto $a$ y publica $A = aG$; Beto elige $b$ y publica $B = bG$; el secreto compartido es $aB = bA = (ab)G$. Con la curva de juguete: $a = 3$ da $A = 3G = (10, 6)$ y $b = 7$ da $B = 7G = (0, 6)$; Alicia calcula $3 \cdot (0, 6)$ y Beto $7 \cdot (10, 6)$, y los dos llegan a $21G = 2G = (6, 3)$, porque el orden es 19 y $21 \equiv 2$. Eva ve $G$, $A$ y $B$, y necesita $a$ o $b$. En un uso real, la coordenada $x$ del punto compartido no se usa directamente como clave: pasa por una función de derivación (HKDF, derivación de claves basada en HMAC, capítulo 5).

*Diagrama: **ECDH con la curva de juguete.** Alicia publica $A = 3G = (10, 6)$ y Beto $B = 7G = (0, 6)$. Cada uno multiplica el punto del otro por su secreto y obtienen $21G = 2G = (6, 3)$. Como en el capítulo 6, Eva solo ve los puntos públicos, y aquí también falta el intermediario: sin autenticar, Malorie puede hacerse pasar por cada lado (capítulo 9).* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-5))

Dos curvas dominan hoy, y las dos están en TLS 1.3 (capítulo 10):

- **P-256** (también llamada `secp256r1` o `prime256v1`), del NIST (**FIPS**, *Federal Information Processing Standards*, 186-4 y la publicación especial, *Special Publication*, SP 800-186): $y^2 = x^3 - 3x + b$ sobre $p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$, de orden primo (cofactor 1) y con una $b$ de 256 bits generada con una **semilla** publicada. Es la curva de la mayoría de los certificados que usan ECDSA y de muchas llaves de acceso. Un punto se escribe sin comprimir como `04 ‖ x ‖ y` (65 bytes) o comprimido, con la $x$ y un bit de signo (33 bytes).
- **Curve25519** (Daniel J. **Bernstein**, 2006), con el protocolo **X25519** (**RFC** 7748, de *Request for Comments*, los documentos que estandarizan Internet): una curva de Montgomery, $y^2 = x^3 + 486662\,x^2 + x$, sobre $p = 2^{255} - 19$. Un punto se representa solo con la coordenada $x$ (32 bytes), y las claves públicas y secretas miden 32 bytes. Tiene cofactor 8, así que X25519 «sujeta» el escalar (*clamping*: borra los tres bits bajos, pone a 0 el bit 255 y a 1 el bit 254) para que siempre sea múltiplo de 8 y caiga en el subgrupo de orden primo. Se diseñó para ser rápida y difícil de implementar mal.

Para las firmas se usa la forma de Edwards de la misma curva, Ed25519 (capítulo 9). También existen `secp384r1` (P-384, el nivel de 192 bits) y `secp256k1`, la curva de Bitcoin.

Una advertencia de validación: si Beto recibe un «punto» de Alicia que **no está en la curva**, y lo multiplica por su secreto sin comprobarlo, Malorie puede elegir puntos de otra curva con orden pequeño y recuperar la clave de Beto trozo a trozo: es el **ataque de la curva inválida** (*invalid curve attack*, Biehl, Meyer y Müller, 2000). Se evita comprobando que el punto cumpla la ecuación (para P-256) o usando una curva y una representación donde cualquier cadena de 32 bytes es válida (X25519).

### Práctica (en la terminal): Genera claves de curva elíptica con OpenSSL, haz el ECDH de Alicia y Beto en tu computador y compara los tamaños con RSA

Vas a crear dos pares X25519 (Alicia y Beto), derivar el secreto compartido en cada lado y comprobar que es el mismo, y luego medir cuánto ocupa una clave pública de curva frente a una de RSA. Trabaja en la carpeta `cripto`. Si todavía no tienes `alicia-rsa.key` (capítulo 7), la primera línea de abajo la crea; si ya la tienes, sáltatela. En macOS usa el `openssl` de `brew install openssl@3`, no el del sistema (LibreSSL).

```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out alicia-rsa.key
openssl genpkey -algorithm X25519 -out alicia-x.key
openssl pkey -in alicia-x.key -pubout -out alicia-x.pub
openssl genpkey -algorithm X25519 -out beto-x.key
openssl pkey -in beto-x.key -pubout -out beto-x.pub
openssl pkeyutl -derive -inkey alicia-x.key -peerkey beto-x.pub -out secreto-alicia.bin
openssl pkeyutl -derive -inkey beto-x.key -peerkey alicia-x.pub -out secreto-beto.bin
openssl dgst -sha256 secreto-alicia.bin secreto-beto.bin
openssl pkey -in alicia-x.key -text -noout
```

Después, mide tamaños: la clave pública de RSA, la de X25519 y la de P-256, todas en formato DER (el formato binario estándar de claves), que incluye unos pocos bytes de cabecera.

```
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out alicia-p256.key
openssl pkey -in alicia-rsa.key -pubout -outform DER -out alicia-rsa.der
openssl pkey -in alicia-x.key -pubout -outform DER -out alicia-x.der
openssl pkey -in alicia-p256.key -pubout -outform DER -out alicia-p256.der
```

```
# Windows (PowerShell)
Get-Item alicia-rsa.der, alicia-p256.der, alicia-x.der | Select-Object Name, Length

# macOS y Linux
wc -c alicia-rsa.der alicia-p256.der alicia-x.der
```

**Qué observar:** el `dgst` da el **mismo** SHA-256 (*Secure Hash Algorithm*, hash de 256 bits) para `secreto-alicia.bin` y `secreto-beto.bin`: cada uno multiplicó el punto del otro por su secreto y llegaron al mismo punto, igual que el $21G$ del ejemplo. El último comando muestra la clave secreta (`priv`) de 32 bytes y la pública (`pub`) de 32 bytes. Los tamaños DER salen alrededor de 294 bytes para RSA de 2.048, 91 para P-256 y 44 para X25519: la misma familia de seguridad (de 112 a 128 bits) con una fracción del tamaño, que es lo que mide la figura del NIST.

## Implementar sin filtrar: la escalera de Montgomery y el tiempo constante

El doblar y sumar de arriba tiene un defecto que el algoritmo en papel no muestra: **hace cosas distintas según los bits del secreto**. Un bit 0 cuesta un doblado y un bit 1 cuesta un doblado y una suma. Con un cronómetro (o un osciloscopio que mida el consumo, o una medición de la caché, capítulo 3 sección 8), alguien puede leer la clave escalar bit a bit. Estos son los **ataques de canal lateral** (*side-channel attacks*) por tiempo y consumo. El Diffie-Hellman y las firmas están llenos de casos reales: implementaciones de OpenSSL y de bibliotecas de tarjetas inteligentes han filtrado claves privadas de curva por el tiempo de la multiplicación escalar.

La contramedida estándar es la **escalera de Montgomery** (*Montgomery ladder*, Peter Montgomery, 1987). Mantiene dos puntos, $R_0$ y $R_1$, con la invariante $R_1 - R_0 = G$, y **en cada bit hace una suma y un doblado, sea cual sea el bit**: si el bit es 0, hace $R_1 \leftarrow R_0 + R_1$ y $R_0 \leftarrow 2R_0$; si es 1, hace $R_0 \leftarrow R_0 + R_1$ y $R_1 \leftarrow 2R_1$. La secuencia de operaciones es idéntica; solo cambia qué registro recibe cada resultado.

*Diagrama: **Calcular $11G$ de dos maneras.** Izquierda: doblar y sumar, donde un bit 0 cuesta un doblado y un bit 1 cuesta un doblado más una suma, así que el tiempo delata los bits. Derecha: la escalera de Montgomery, que en cada bit hace una suma y un doblado con la misma forma y mantiene $R_1 - R_0 = G$. Las dos terminan en $11G = (13, 10)$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html#08-diagrama-4))

La escalera no basta sola: también hay que evitar que **la elección de registro** sea una rama (`if`) o un acceso a memoria que dependa del bit, y se resuelve con un intercambio condicional hecho con máscaras de bits. Se dice que el código corre en **tiempo constante** (*constant time*): ni el tiempo, ni las ramas, ni las direcciones de memoria dependen de datos secretos. X25519 se diseñó para esto: la escalera sobre la sola coordenada $x$, con aritmética de enteros de tamaño fijo y sin casos especiales (fórmulas «completas»). Las curvas de Weierstrass como P-256 tienen casos especiales (doblar, sumar el infinito) que complican el código, y por eso las bibliotecas modernas usan fórmulas completas o implementaciones verificadas. La regla práctica es la de siempre: **usa una biblioteca revisada** (libsodium, BoringSSL, la biblioteca `cryptography` de Python, la Web Crypto **API**, *Application Programming Interface*, interfaz de programación) y nunca escribas tu propia aritmética de curvas para producción.

El mismo error cuesta más en otra parte: en las firmas ECDSA, un *nonce* con unos pocos bits sesgados o repetido entrega la clave (capítulo 9).

## Curvas débiles y la desconfianza en las constantes elegidas

Una curva con un orden «malo» se rompe (las anómalas y las supersingulares de arriba), así que ¿cómo se sabe que una curva estándar no es una de esas? Por un lado, se verifica: Bernstein y Lange mantienen el sitio **SafeCurves** con una lista de criterios (el orden primo, un grado de inmersión alto, resistencia a ataques de torsión y a la curva inválida, y un diseño que facilite el tiempo constante), y Curve25519 los cumple.

Por otro, hay una desconfianza más sutil: **¿quién eligió las constantes y por qué?** Los coeficientes de P-256 (y de las demás curvas del NIST) se generaron a partir de una **semilla**, publicada en el estándar: `c49d3608 86e70493 6a6678e1 139d26b7 819f7e90`, que pasa por SHA-1 (*Secure Hash Algorithm 1*) para producir $b$. Ese procedimiento deja a quien lo hizo preguntarse si probó muchas semillas hasta encontrar una curva con una propiedad secreta que sirviera para un ataque que el resto del mundo no conoce. Nada demuestra que ocurriera, y no se conoce ningún ataque a esas curvas; pero el procedimiento no permite descartarlo, porque la semilla no se explica. Con $b$ **fijo** y un diseño «sin nada en la manga» (*nothing up my sleeve*, que quiere decir sin parámetros libres que alguien haya podido ajustar), la desconfianza desaparece: las constantes de Curve25519 salen de reglas simples (el primo $2^{255} - 19$ es el mayor primo de ese tamaño de la forma $2^{255} - c$, y el coeficiente 486662 es el menor que cumple los criterios de seguridad).

La desconfianza tiene un fundamento concreto, y no es de la curva sino del generador de números aleatorios **Dual_EC_DRBG**, estandarizado por el NIST en 2006 (SP 800-90A). Usaba dos puntos fijos, $P$ y $Q$ (el estándar los definía para P-256, P-384 y P-521), sin explicar cómo se eligieron. En 2007, Shumow y Ferguson mostraron que quien conociera la relación entre $P$ y $Q$ podía predecir la salida del generador con pocos bytes. En 2013, documentos filtrados por Edward Snowden indicaron que la **NSA** (*National Security Agency*, agencia de seguridad de EE. UU.) habría influido en el diseño, el NIST recomendó dejar de usarlo en septiembre de 2013 y lo quitó de la norma en la revisión 1 de la SP 800-90A (2015). Nada de esto rompió las curvas, pero explica por qué, tras 2013, muchos diseñadores prefieren curvas con constantes explicables (Curve25519, los parámetros de Brainpool del [RFC 5639](https://www.rfc-editor.org/rfc/rfc5639) y las de Bernstein y Lange), y por qué los estándares de hoy piden que las constantes se justifiquen.

> **Un caso real.** En agosto de 2013 se advirtió que las billeteras de Bitcoin para Android generaban los *nonces* de ECDSA con el generador `SecureRandom` de la plataforma, que por un error de inicialización devolvía a veces el mismo valor: dos transacciones firmadas con el mismo *nonce* permitían recuperar la clave privada de la billetera y vaciarla. No se rompió ninguna curva ni se factorizó nada: se rompió el uso (ver el capítulo 9, donde se hace el mismo cálculo).

> **En la práctica.** En un diseño nuevo, **X25519 para acordar claves y Ed25519 para firmar** son la opción por defecto: rápidas, de 32 bytes y difíciles de implementar mal. P-256 sigue siendo imprescindible donde mandan los certificados o el cumplimiento (FIPS) y se usa con una biblioteca que valide los puntos. Las dos caerán ante una computadora cuántica suficientemente grande: los sistemas nuevos las combinan con un esquema poscuántico (capítulo 12).

## La idea clave

Diffie-Hellman no depende de los números módulo $p$: sirve en cualquier grupo donde multiplicar por un escalar sea fácil y deshacerlo sea difícil. En los puntos de una curva elíptica sobre un campo finito, el único ataque conocido es genérico (rho de Pollard, de coste $\sqrt n$), sin criba subexponencial, así que **el mismo protocolo da la misma seguridad con claves unas diez veces más cortas** (256 bits en lugar de 3.072). El precio es el cuidado de implementarlo: tiempo constante, puntos validados, curvas con constantes que se puedan justificar y un generador de aleatoriedad fiable.

## Pruébate

### Pruébate

- **¿Por qué se refleja el tercer punto de corte para definir $P + Q$?**
  Respuesta: Porque así el neutro es el infinito y cada punto tiene su inverso: $P$ y $-P$ están en una recta vertical que no corta en un tercer punto, así que $P + (-P) = \mathcal{O}$. Sin el reflejo no habría inversos con la misma regla.
- **En $\mathbb{F}_{17}$ con $G = (5, 1)$, ¿cuánto vale $2G$ y qué fórmula se usó?**
  Respuesta: $2G = (6, 3)$, con $\lambda = (3x_1^2 + a)/(2y_1) = 77/2 \equiv 13 \pmod{17}$, $x_3 = \lambda^2 - 2x_1 = 6$ y $y_3 = \lambda(x_1 - x_3) - y_1 = 3$.
- **¿Cuántas operaciones aproximadas cuesta calcular $kG$ con $k$ de 256 bits?**
  Respuesta: Unos 256 doblados y, en promedio, 128 sumas (doblar y sumar), en lugar de $2^{256}$ sumas.
- **¿Por qué no hay una criba para el logaritmo discreto en curvas elípticas?**
  Respuesta: Los métodos de cálculo de índices necesitan descomponer los elementos en «factores pequeños» (suavidad), y un punto de una curva no tiene una descomposición análoga. Solo se conocen ataques genéricos de raíz cuadrada del orden.
- **¿Qué tiene de malo el doblar y sumar con un secreto y qué lo corrige?**
  Respuesta: Hace operaciones distintas según el bit del secreto (un 1 suma y un 0 no), y el tiempo o el consumo delatan el bit. La escalera de Montgomery hace lo mismo en cada bit, con selección condicional sin ramas, para correr en tiempo constante.
- **¿Por qué desconfiaron algunos de las constantes de las curvas del NIST?**
  Respuesta: Porque salen de una semilla que no se explica, y no se puede descartar que se probaran semillas hasta una con una propiedad oculta; el caso de Dual_EC_DRBG, con puntos fijos sin justificar, mostró que es posible. Curve25519 usa constantes con una regla explícita.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo recupera el ataque de la curva inválida (Biehl, Meyer y Müller) la clave de Beto trozo a trozo con puntos de orden pequeño y el teorema chino del resto?
   Pista: busca «invalid curve attack Biehl Meyer Müller small order points CRT».
2. ¿Qué es una curva de Edwards y por qué sus fórmulas de suma son «completas»?
   Pista: busca «Edwards curve complete addition law Bernstein Lange».
3. ¿Cómo funciona el algoritmo de Schoof para contar los puntos de una curva?
   Pista: busca «Schoof algorithm counting points elliptic curve».
4. ¿Qué es un emparejamiento (*pairing*) y qué se puede hacer con él que no se puede con ECDH?
   Pista: busca «bilinear pairing cryptography BLS signatures».
5. ¿Qué es el ataque de torsión (*twist attack*) y cómo lo evita una curva «segura contra torsión»?
   Pista: busca «SafeCurves twist security».

## Para saber más

### Para saber más

- [RFC 7748: Elliptic Curves for Security (X25519 y X448)](https://www.rfc-editor.org/rfc/rfc7748) · el estándar de X25519, en inglés
- [SafeCurves: choosing safe curves for elliptic-curve cryptography](https://safecurves.cr.yp.to/) · los criterios de Bernstein y Lange, en inglés
- [NIST SP 800-186: Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters](https://doi.org/10.6028/NIST.SP.800-186) · las curvas P-256, P-384 y las demás del NIST, en inglés
- [Boneh y Shoup, A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · el libro en línea, con el capítulo de criptografía de curvas elípticas, en inglés
- [CryptoHack, curso «Elliptic Curves»](https://cryptohack.org/courses/elliptic/) · retos de curvas elípticas, incluida la suma de puntos y ECDH (gratuito, pide cuenta), en inglés
