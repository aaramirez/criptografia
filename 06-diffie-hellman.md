---
titulo: "Intercambio de claves: Diffie-Hellman y el logaritmo discreto"
curso: "Criptografía"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/criptografia/06-diffie-hellman.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Intercambio de claves: Diffie-Hellman y el logaritmo discreto

*Alicia y Beto ya saben cifrar con AES y autenticar con HMAC, pero ambos necesitan la misma clave y nunca se han visto. En 1976 se descubrió que no hace falta: dos personas pueden acordar un secreto gritando por un canal que Eva escucha entero. Este capítulo arma ese protocolo con un grupo pequeño que se ve a ojo, mide qué tan difícil es el problema que lo sostiene, rompe la versión sin autenticar con Malorie en el medio y termina con el ataque Logjam, que en 2015 aprovechó grupos demasiado chicos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/06-diffie-hellman.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema de distribuir claves y la idea de 1976

Con un cifrado simétrico, Alicia y Beto necesitan la **misma clave**, y alguien tiene que entregársela. Antes de 1976 eso se hacía con una valija diplomática, un mensajero o un libro de claves. El problema crece muy rápido: si $n$ personas quieren poder hablar en privado de a pares, hacen falta $n(n-1)/2$ claves, unas 500.000 para mil personas y unos 450 millones para treinta mil. Y cada clave tiene que viajar, o haberse acordado, en un encuentro previo. Internet no tiene encuentros previos: tu navegador nunca había visto a ese servidor.

> **Imagínalo así.** Es como querer mezclar con alguien un color de pintura secreto usando solo un cubo de pintura amarilla que ve todo el mundo. Cada uno agrega en privado una pizca de su color a la pintura común y pasa el cubo; después cada uno agrega su color a la mezcla del otro. Los dos terminan con la misma mezcla de tres colores, y quien miró solo vio dos mezclas parciales, de las que no se puede sacar el color agregado. Mezclar es fácil; separar, imposible.

Ralph Merkle propuso en 1974 (publicó en 1978) los **rompecabezas** (*Merkle's puzzles*): Alicia manda a Beto un millón de acertijos cifrados con claves débiles; Beto resuelve uno al azar, que contiene un identificador y una clave, y responde el identificador. Eva, que escucha, tendría que resolverlos todos. El esfuerzo de Eva es el cuadrado del de ellos: $N$ contra $N^2$. Funciona, pero con esa ventaja cuadrática, que es poca. Whitfield Diffie y Martin Hellman, en «New Directions in Cryptography» (1976), cambiaron la idea: en vez de un acertijo, una **función fácil de calcular y casi imposible de invertir**, la exponenciación modular. Con ella, la ventaja es exponencial. (El **GCHQ** británico (*Government Communications Headquarters*, cuartel general de comunicaciones del gobierno) había descubierto lo mismo antes, con James Ellis, Clifford Cocks y Malcolm Williamson, pero fue secreto hasta 1997.)

*Diagrama: **La analogía de las pinturas.** El amarillo es público; cada uno agrega su color secreto y manda la mezcla; al agregar su color a la mezcla del otro, los dos llegan al mismo color. Eva ve el amarillo y las dos mezclas parciales, pero no puede separar un color de una mezcla. En números, mezclar es elevar a una potencia, y separar es el logaritmo discreto.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-1))

> **Laboratorio interactivo: Diffie-Hellman con mezclas de colores y después con números: mira qué ve Eva en cada paso**
>
> El laboratorio tiene dos paneles. En el primero, Alicia y Beto eligen un color secreto, lo mezclan con el amarillo común e intercambian la mezcla: mira que los dos terminan con el mismo color final y que Eva, con todo lo público, no lo alcanza. En el segundo, el mismo protocolo con números: $p = 23$ y $g = 5$ públicos, y los secretos $a$ y $b$ que tú eliges (por defecto $a = 6$ y $b = 15$: $A = 8$, $B = 19$ y $s = 2$). Eva prueba exponentes $g^1, g^2, g^3\ldots$ hasta dar con $A$; cambia al grupo de 2039 y mira cuántos pasos necesita.
>
> Con pintura, mezclar es fácil y separar es imposible (la analogía se rompe en que aquí las mezclas se pueden promediar: es solo un dibujo). Con números, elevar *g* a la *a* módulo *p* es rápido y recuperar *a* desde *g^a* es el problema del logaritmo discreto. Los números del grupo de 32 bits se calculan con BigInt. Con *p* = 23, *g* = 5, *a* = 6 y *b* = 15 sale *A* = 8, *B* = 19 y el secreto 2; con *p* = 2039, *g* = 7, *a* = 1234 y *b* = 567 sale *A* = 24, *B* = 302 y el secreto 938.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-lab-1

## Grupos, generadores y el grupo multiplicativo módulo p

Hace falta la estructura precisa. Un **grupo** (*group*) es un conjunto con una operación que se puede combinar y deshacer: asociativa, con elemento neutro y con inverso para cada elemento. Los enteros $\{1, 2, \ldots, p-1\}$ con la multiplicación módulo un primo $p$ forman un grupo, $\mathbb{Z}_p^*$, de $p - 1$ elementos (las congruencias, los inversos y el teorema de Fermat están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)). El **orden** de un elemento $g$ es el menor $k > 0$ con $g^k \equiv 1 \pmod p$, y $g$ es un **generador** (*generator*) si su orden es $p - 1$: sus potencias recorren todo el grupo. Esos grupos se llaman **cíclicos**.

Ejemplo: $p = 23$. El grupo tiene 22 elementos, y $g = 5$ es un generador. Sus potencias son

$$
5,\ 2,\ 10,\ 4,\ 20,\ 8,\ 17,\ 16,\ 11,\ 9,\ 22,\ 18,\ 21,\ 13,\ 19,\ 3,\ 15,\ 6,\ 7,\ 12,\ 14,\ 1,
$$

y después empiezan otra vez. Si el elemento no fuera generador, por ejemplo $g = 2$ en $\mathbb{Z}_{23}^*$ (de orden 11), solo recorrería la mitad de los elementos, y el secreto saldría de un conjunto más chico: una pista para Eva.

*Diagrama: **El ciclo de las potencias de 5 módulo 23.** Los 22 puntos son $5^k \bmod 23$ para $k = 1, \ldots, 22$. Alicia elige $a = 6$ y publica $5^6 = 8$ (azul); Beto elige $b = 15$ y publica $5^{15} = 19$ (verde); el secreto es $5^{90}$, y como $90 \bmod 22 = 2$, es $5^2 = 2$ (rojo). Para Eva, hallar $a$ dado 8 es leer el $k$ de ese punto: el logaritmo discreto.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-3))

Para que el logaritmo sea difícil conviene un grupo sin atajos. Se usa un **primo seguro** (*safe prime*): $p = 2q + 1$ con $q$ también primo, de modo que $p - 1 = 2q$ solo tiene los factores 2 y $q$. Así el grupo no tiene subgrupos pequeños a los que reducir el problema (sección 6). El $p = 23 = 2 \cdot 11 + 1$ y el $p = 2039 = 2 \cdot 1019 + 1$ de este capítulo son primos seguros.

## Exponenciación rápida y el logaritmo discreto

Alicia tiene que calcular $g^a \bmod p$ con $a$ de 2048 bits. Multiplicar $g$ por sí mismo $a$ veces es imposible. La **exponenciación rápida** (*square-and-multiply*) usa los bits del exponente: se eleva al cuadrado en cada bit y se multiplica por $g$ cuando el bit es 1. Con $a = 6 = 110_2$: $g^6 = (g^3)^2 = ((g^2) \cdot g)^2$, tres pasos en lugar de seis. Para un exponente de $n$ bits bastan unas $n$ elevaciones al cuadrado y a lo sumo $n$ multiplicaciones, todas módulo $p$ (el número nunca crece). Para $n = 2048$, son unas 3.000 multiplicaciones de números de 2048 bits: milisegundos.

Invertirlo es otra cosa. El **logaritmo discreto** (*discrete logarithm problem*, DLP) es: dados $p$, $g$ y $h = g^x \bmod p$, hallar $x$. No se conoce un algoritmo eficiente para los grupos que se usan; los mejores son sub-exponenciales (sección 6). Es la **función de un solo sentido** (*one-way function*) de esta parte del curso: fácil hacia adelante, difícil hacia atrás. (Nadie ha demostrado que lo sea: es una suposición, como la factorización de **RSA** (*Rivest-Shamir-Adleman*, capítulo 7).)

### Práctica (en la terminal): Compara el cálculo de $g^a \bmod p$ con la búsqueda de $a$

Python ya trae la exponenciación rápida en `pow(g, a, p)`. En una terminal con Python, calcula con p = 2039 y g = 7 los valores del capítulo y mide la búsqueda a fuerza bruta de $a$ dado $A$:

```
# Windows (PowerShell)
python -c "p=2039;g=7;print(pow(g,1234,p),pow(g,567,p))"
python -c "p=2039;g=7;A=24;print(next(x for x in range(1,p) if pow(g,x,p)==A))"

# macOS y Linux
python3 -c "p=2039;g=7;print(pow(g,1234,p),pow(g,567,p))"
python3 -c "p=2039;g=7;A=24;print(next(x for x in range(1,p) if pow(g,x,p)==A))"
```

**Qué observar:** el primero imprime `24 302` (las claves públicas $A$ y $B$ de Alicia y Beto). El segundo imprime `1234`: probó 1234 exponentes para encontrar el de Alicia. Hacia adelante es un solo paso de `pow`; hacia atrás, un recorrido. Con $p$ de 2048 bits la ida sigue siendo instantánea y la vuelta, inviable.

## El protocolo Diffie-Hellman y los supuestos CDH y DDH

El protocolo cabe en cuatro líneas. Públicos: un primo $p$ y un generador $g$.

1. Alicia elige un secreto $a$ al azar y envía $A = g^a \bmod p$.
2. Beto elige un secreto $b$ al azar y envía $B = g^b \bmod p$.
3. Alicia calcula $s = B^a \bmod p$.
4. Beto calcula $s = A^b \bmod p$.

Los dos obtienen $g^{ab}$, porque $B^a = (g^b)^a = g^{ab} = (g^a)^b = A^b$. Eva ve $p$, $g$, $A$ y $B$, no $a$ ni $b$.

*Diagrama: **Diffie-Hellman con $p = 23$ y $g = 5$.** Alicia ($a = 6$) envía $A = 8$ y Beto ($b = 15$) envía $B = 19$. Alicia calcula $19^6 \bmod 23 = 2$; Beto, $8^{15} \bmod 23 = 2$. Eva ve todo lo que viaja y no puede llegar al 2 sin un logaritmo discreto.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-2))

El tamaño mediano que se usa en los laboratorios es $p = 2039$ y $g = 7$ (genera todo el grupo, de orden 2038): $a = 1234$ da $A = 24$, $b = 567$ da $B = 302$, y el secreto es $s = 938$. El secreto no se usa directo como clave: se pasa por HKDF (derivación de claves, [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html)) para obtener claves uniformes de cifrado y de autenticación (MAC, código de autenticación de mensaje).

Para qué le sirve a Eva el logaritmo discreto es claro: si lo resuelve, saca $a$ de $A$ y calcula $s = B^a$. Pero la implicación inversa no está probada. El problema que enfrenta Eva se llama **Diffie-Hellman computacional** (*Computational Diffie-Hellman*, CDH): dados $g$, $g^a$ y $g^b$, calcular $g^{ab}$. Está contenido en el DLP (quien resuelve el DLP resuelve el CDH) y se cree que es igual de difícil, aunque solo se ha demostrado en casos particulares. Más fino es el **supuesto de decisión** (*Decisional Diffie-Hellman*, DDH): dados $g^a$, $g^b$ y un tercer valor $z$, distinguir si $z = g^{ab}$ o si es un elemento al azar. La seguridad de varios esquemas, como el cifrado ElGamal (que este curso no desarrolla), se apoya en que el DDH sea difícil.

Una advertencia: **el DDH es falso en $\mathbb{Z}_p^*$ entero**. El símbolo de Legendre dice si un número es un cuadrado módulo $p$; $g^{ab}$ es cuadrado si $a$ o $b$ es par, y eso se lee de $A$ y $B$ (son cuadrados si $a$ y $b$ son pares). Con eso Eva distingue $g^{ab}$ de un valor al azar con ventaja de un bit. La corrección es trabajar en el subgrupo de orden primo $q$ (el de los cuadrados, si $p = 2q + 1$), donde el DDH sí se cree difícil: es lo que hacen los grupos estándar de la sección 7.

## El ataque del intermediario y por qué hace falta autenticar

Diffie-Hellman protege de quien **escucha** (Eva), no de quien **altera** (Malorie). Si Malorie controla el canal, hace dos intercambios, uno con cada lado: a Beto le envía su propio $M = g^m$ en lugar de $A$, y a Alicia le envía el mismo $M$ en lugar de $B$. Con los números del capítulo ($p = 2039$, $g = 7$, $m = 321$, $M = 1487$): Alicia termina con la clave $M^a = 1297$ y Beto con $M^b = 1449$, y Malorie conoce las dos. Descifra lo que manda Alicia, lo lee, lo vuelve a cifrar con la clave de Beto y lo reenvía. Ninguno de los dos nota nada: del protocolo no sale que el que responde sea quien dice ser.

*Diagrama: **El intermediario.** Malorie intercepta $A$ y $B$ y los reemplaza por su propio $M$. Alicia y Malorie comparten 1297; Beto y Malorie, 1449. Todo lo que Alicia cifra, Malorie lo descifra, lo lee o lo cambia, y lo recifra para Beto.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-4))

> **Laboratorio interactivo: Malorie en el medio: intercepta el intercambio y lee los mensajes de los dos lados**
>
> Pulsa «Sin Malorie» y observa el intercambio normal: Alicia y Beto comparten 938. Pasa a «Malorie en el medio» y avanza con «Paso» o «Todo el intercambio»: los dos creen haber acordado una clave y ninguno nota nada, pero Malorie descifra el mensaje de uno y lo recifra para el otro. Activa «Malorie también altera el monto» y mira cómo Beto recibe una cifra distinta. Luego activa «Alicia y Beto comparan la huella de su clave»: es la defensa más simple, y fíjate por qué detecta el ataque (las claves de los dos lados no coinciden).
>
> Alicia usa *a* = 1234 (*A* = 24), Beto usa *b* = 567 (*B* = 302) y Malorie usa *m* = 321 (*M* = 1487). La clave de cada lado se toma del secreto con un cifrador de juguete: el generador de flujo es SHA-256 del secreto, y el texto se combina con XOR; en un sistema real el secreto pasa por HKDF y el mensaje se cifra con un cifrado autenticado (cap. 4). La huella es el principio del SHA-256 de la clave derivada: si Alicia y Beto la leen por otro canal (una llamada, un código QR en persona) y no coincide, saben que alguien está en el medio.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-lab-3

La defensa es **autenticar**: que cada lado pruebe quién es. Hay tres caminos. Uno, **comparar por otro canal** una huella de la clave (por una llamada, un código **QR** (*Quick Response*, respuesta rápida), o los «números de seguridad» de Signal y WhatsApp). Dos, **firmar** el valor público con una clave que el otro ya conoce: es el **protocolo estación a estación** (*station-to-station*, STS) de Diffie, van Oorschot y Wiener (1992), y es lo que hace **TLS** (*Transport Layer Security*, seguridad de la capa de transporte): el servidor firma sus parámetros con su certificado ([capítulos 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html) y [10](https://aaramirez.github.io/criptografia/10-tls-13.html)). Tres, usar una **contraseña compartida** de baja entropía con un protocolo **PAKE** (*Password-Authenticated Key Exchange*, acuerdo de claves autenticado por contraseña), como **SRP** (*Secure Remote Password*, contraseña remota segura) u OPAQUE, que no dejan que Malorie pruebe contraseñas fuera de línea. Sin ninguno de los tres, Diffie-Hellman no basta.

## Algoritmos para el logaritmo discreto: paso de bebé y paso de gigante, Pohlig-Hellman y criba

Si un grupo tiene $N$ elementos, la búsqueda a fuerza bruta cuesta $N$ pasos. Hay mejores caminos, y su existencia dicta los tamaños que hay que usar.

**Paso de bebé y paso de gigante** (*baby-step giant-step*, BSGS; Daniel Shanks, 1971). Sea $m = \lceil \sqrt{N} \rceil$. Se escribe $x = i \cdot m + j$ con $0 \le j < m$, de modo que $h = g^{im + j}$, es decir, $h \cdot g^{-im} = g^j$. Se guarda en una tabla los **pasos de bebé** $g^j$ para $j = 0, \ldots, m-1$, y luego se recorren los **pasos de gigante** $h \cdot g^{-m i}$ hasta que uno esté en la tabla. Con $h = 24$, $g = 7$, $p = 2039$ y $m = 46$ la tabla tiene 46 valores, y en $i = 26$ el valor es $1686 = g^{38}$: $x = 26 \cdot 46 + 38 = 1234$. Cuesta $O(\sqrt{N})$ en tiempo **y** en memoria.

*Diagrama: **BSGS para $7^x \equiv 24 \pmod{2039}$.** Se guardan 46 pasos de bebé y se recorren pasos de gigante $24 \cdot 7^{-46 i}$ hasta que el resultado esté en la tabla: $i = 26$ da $1686 = 7^{38}$, así que $x = 26 \cdot 46 + 38 = 1234$. Unas 73 operaciones (46 + 27) en lugar de 1234.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-5))

**Pollard rho** (1978) logra el mismo tiempo $O(\sqrt{N})$ con memoria casi nula: recorre una sucesión pseudoaleatoria de elementos, que forma un ciclo (de ahí la forma de la letra griega rho), y detecta el choque con la misma lógica del cumpleaños del capítulo 5. Es lo que se usa en la práctica.

**Pohlig-Hellman** (1978) aprovecha la factorización del orden del grupo. Si $N = q_1^{e_1} \cdots q_r^{e_r}$, el logaritmo se resuelve por separado en cada subgrupo de orden $q_i^{e_i}$ y se recompone con el teorema chino del resto; el costo es del orden de la raíz del mayor factor primo (con paso de bebé y paso de gigante en cada subgrupo). Si el orden es **suave** (*smooth*, de factores pequeños), el logaritmo cae rápido aunque el grupo sea enorme. Por eso se usan primos seguros ($N = 2q$): el único factor grande es $q$ y no hay atajo.

> **Laboratorio interactivo: Paso de bebé y paso de gigante: mueve el tamaño del grupo y mira crecer el tiempo para encontrar el logaritmo**
>
> Elige el tamaño del primo (de 12 a 32 bits o más), si es un primo seguro o uno con $p - 1$ suave, y el algoritmo de Eva: fuerza bruta, BSGS o Pohlig-Hellman. Calcula el logaritmo y registra los pasos y el tiempo en una tabla. Con un primo seguro, cada bit que le agregas al primo duplica el trabajo de la fuerza bruta y multiplica por $\sqrt{2}$ el de BSGS. Con un primo suave, Pohlig-Hellman lo resuelve de golpe: el grupo es grande, pero el problema no.
>
> Eva ve *p*, *g*, *A* y *B* y quiere la *a* de Alicia con *g^a ≡ A* (mod *p*). El paso de bebé guarda en una tabla *g^j* para *j* de 0 a *m* − 1, con *m* = ⌈√(*p* − 1)⌉, y el de gigante multiplica *A* por *g*^−*m* hasta caer en la tabla. Pohlig-Hellman resuelve el logaritmo por separado en cada factor primo de *p* − 1 y junta las respuestas con el teorema chino del resto. El tiempo medido depende de tu computador; los pasos, no. La fuerza bruta se detiene a los 4.000.000 de pasos.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-lab-2

Los mejores algoritmos para $\mathbb{Z}_p^*$ no son genéricos, sino la **criba del cuerpo de números** (*number field sieve*, NFS), que usa que los elementos de $\mathbb{Z}_p^*$ son enteros que se pueden factorizar. Su costo es sub-exponencial, del orden de $L_p[1/3] = \exp\bigl(c\,(\ln p)^{1/3} (\ln\ln p)^{2/3}\bigr)$: mucho menos que $\sqrt{p}$, pero mucho más que un polinomio. Y lo importante: la mayor parte del trabajo del NFS depende **solo de $p$**, no de las claves de cada persona. Quien precalcula para un $p$ concreto lo reutiliza para todos los intercambios con ese $p$. De ahí la sección siguiente.

### Práctica (en la terminal): Compara fuerza bruta y paso de bebé y paso de gigante con un primo de 30 bits

Vas a escribir un programa corto en el archivo `dlog.py`, dentro de la carpeta `cripto`, y ejecutarlo. Primero la carpeta y el archivo (si ya tienes la carpeta `cripto` con su entorno `.venv`, actívalo como en el capítulo 3; el programa solo usa la biblioteca estándar):

```
# Windows (PowerShell)
Set-Location $HOME\cripto
notepad dlog.py

# macOS y Linux
cd ~/cripto
nano dlog.py
```

Pega este contenido y guarda:

```
import math, time

def fuerza_bruta(g, h, p):
    x, v = 0, 1
    while v != h:
        v = v * g % p
        x += 1
    return x

def bsgs(g, h, p):
    n = p - 1
    m = math.isqrt(n) + 1
    tabla = {}
    v = 1
    for j in range(m):
        tabla.setdefault(v, j)
        v = v * g % p
    paso = pow(g, -m, p)          # g^(-m) mod p
    y = h
    for i in range(m):
        if y in tabla:
            return i * m + tabla[y]
        y = y * paso % p
    return None

# 1) el caso del capítulo: p = 2039, g = 7, A = 24
print("p = 2039:", bsgs(7, 24, 2039), "(esperado 1234)")

# 2) un primo de unos 30 bits: p = 1000000007, g = 5
p, g = 1_000_000_007, 5
x = 987_654_321
h = pow(g, x, p)
t = time.perf_counter(); r1 = bsgs(g, h, p); t1 = time.perf_counter() - t
print(f"BSGS: x = {r1} en {t1:.3f} s ({math.isqrt(p-1)+1} pasos de cada tipo)")
t = time.perf_counter(); r2 = fuerza_bruta(g, pow(g, 20_000_000, p), p); t2 = time.perf_counter() - t
print(f"Fuerza bruta (x = 20.000.000): {r2} en {t2:.1f} s; para 987.654.321 serían unos {t2*987_654_321/20_000_000:.0f} s")
```

```
# Windows (PowerShell)
python dlog.py

# macOS y Linux
python3 dlog.py
```

**Qué observar:** la primera línea imprime `p = 2039: 1234 (esperado 1234)`. Con el primo de 30 bits, BSGS halla `987654321` en centésimas de segundo con unos 31.623 pasos de cada tipo, mientras la fuerza bruta tarda unos segundos para un exponente de veinte millones y, extrapolada, un par de minutos para el de verdad (el tiempo exacto depende de tu equipo). Cada bit que agregues al primo duplica la fuerza bruta y multiplica por $\sqrt{2}$ el trabajo de BSGS. Para 128 bits de seguridad con este método genérico habría que llegar a 256 bits de grupo, y solo con el NFS se justifican los 3072 de la tabla de la sección siguiente.

## Tamaños de grupo y grupos débiles: el ataque Logjam (2015)

Como el NFS es sub-exponencial, los primos deben ser mucho más largos que las claves simétricas con la misma fuerza. Con las recomendaciones del **NIST** (*National Institute of Standards and Technology*, instituto de estándares de EE. UU.; [SP 800-57](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final), *Special Publication*, publicación especial). La última columna es la clave simétrica equivalente: 3DES (*Triple DES*) o **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado) con claves de 128, 192 o 256 bits:

| Seguridad (bits) | $\mathbb{Z}_p^*$ (tamaño de $p$) | Curva elíptica (cap. 8) | Clave simétrica |
|---|---|---|---|
| 112 | 2048 | 224 | 3DES (112) |
| 128 | 3072 | 256 | AES-128 |
| 192 | 7680 | 384 | AES-192 |
| 256 | 15360 | 512 a 521 | AES-256 |

Pasar de 112 a 128 bits cuesta 1.024 bits más en $p$, pero solo 32 bits más en la curva; esa es la razón de que Diffie-Hellman sobre curvas elípticas (capítulo 8; **X25519**, el intercambio sobre la curva Curve25519, es un caso) haya desplazado al de $\mathbb{Z}_p^*$.

Los grupos débiles fueron la causa de **Logjam**, divulgado en mayo de 2015 por Adrian y otros (David Adrian, Karthikeyan Bhargavan, Zakir Durumeric, Pierrick Gaudry, Matthew Green, Alex Halderman, Nadia Heninger, Drew Springall, Emmanuel Thomé, Luke Valenta, Benjamin VanderSloot, Eric Wustrow, Santiago Zanella-Béguelin y Paul Zimmermann) y presentado en octubre de 2015 en la conferencia **ACM CCS** (*ACM Conference on Computer and Communications Security*). Tenía dos partes:

1. **Rebaja a 512 bits.** En los años noventa, las leyes de exportación de Estados Unidos obligaban a limitar la criptografía; quedaron suites TLS llamadas `DHE_EXPORT` (**DHE**, *Diffie-Hellman Ephemeral*, Diffie-Hellman efímero, en su versión de exportación), con primos de 512 bits, y muchos servidores seguían aceptándolas. Un atacante en el medio cambia el mensaje del cliente para pedir solo `DHE_EXPORT`; el servidor responde con un primo de 512 bits, firmado, y el cliente no nota la diferencia. El NFS calcula ese logaritmo en minutos, porque el precálculo (la parte que solo depende de $p$) se hizo una vez: la mayoría de los servidores usaba uno de dos primos de 512 bits.
2. **Primos compartidos de 1024 bits.** Muchos servidores usaban el mismo primo de 1024 bits, el de la **RFC** 2409 (*Request for Comments*, documento de estandarización de Internet). Un precálculo del NFS para ese único $p$ costaría cientos de millones de dólares y permitiría romper cada intercambio posterior en un tiempo corto. No se demostró, pero los autores estimaron que era plausible para un Estado y que concordaba con lo que mostraban los documentos filtrados sobre la capacidad de descifrado de **VPN** (*Virtual Private Network*, red privada virtual). Medidos entonces, el 8,4 % de los sitios del millón más visitado eran vulnerables a la rebaja, y cerca del 18 % de ese millón usaba el primo de 1024 bits más común.

*Diagrama: **Logjam.** Malorie, en el medio, convierte la oferta de DHE del navegador en una solicitud de DHE_EXPORT; el servidor la acepta, devuelve un primo de 512 bits firmado, y Malorie lo rompe con un precálculo; el navegador cree que usa un grupo fuerte.* ([ver el diagrama](https://aaramirez.github.io/criptografia/06-diffie-hellman.html#06-diagrama-6))

La defensa tiene tres partes: desactivar las suites de exportación (ya se había hecho con **FREAK**, *Factoring RSA Export Keys*, el ataque análogo contra RSA de ese año); usar primos de al menos 2048 bits y **generados por el propio servidor o tomados de una lista estándar**, como los grupos `ffdhe2048` a `ffdhe8192` de la [RFC 7919](https://www.rfc-editor.org/rfc/rfc7919), que están construidos con una constante «sin nada bajo la manga» (los dígitos de $e$) y son primos seguros; y preferir curvas elípticas. TLS 1.3 elimina el problema desde el diseño: solo permite grupos de una lista segura y firma toda la negociación ([capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html)).

### Práctica (en la terminal): Haz un intercambio Diffie-Hellman completo con OpenSSL, con un grupo estándar y con X25519

Vas a repetir el intercambio con dos «personas» simuladas, Alicia y Beto, que son dos pares de llaves en tu carpeta, y a comprobar que los dos derivan el mismo secreto. Usa OpenSSL 3 (en Windows, el de Git for Windows desde Git Bash). Es tu propio equipo: no se toca ningún servidor. Trabaja en `cripto`:

```
openssl genpkey -genparam -algorithm DH -pkeyopt group:ffdhe2048 -out grupo.pem
openssl genpkey -paramfile grupo.pem -out alicia.pem
openssl genpkey -paramfile grupo.pem -out beto.pem
openssl pkey -in alicia.pem -pubout -out alicia.pub
openssl pkey -in beto.pem -pubout -out beto.pub
openssl pkeyutl -derive -inkey alicia.pem -peerkey beto.pub -out s-alicia.bin
openssl pkeyutl -derive -inkey beto.pem -peerkey alicia.pub -out s-beto.bin
```

Compara los dos secretos y mira el tamaño de $p$ y del secreto:

```
# Windows (PowerShell)
Get-FileHash s-alicia.bin, s-beto.bin -Algorithm SHA256
(Get-Item s-alicia.bin).Length

# macOS
shasum -a 256 s-alicia.bin s-beto.bin
wc -c s-alicia.bin

# Linux
sha256sum s-alicia.bin s-beto.bin
wc -c s-alicia.bin
```

Y ahora lo mismo con curvas elípticas (X25519), con llaves de 32 bytes:

```
openssl genpkey -algorithm X25519 -out xa.pem
openssl genpkey -algorithm X25519 -out xb.pem
openssl pkey -in xa.pem -pubout -out xa.pub
openssl pkey -in xb.pem -pubout -out xb.pub
openssl pkeyutl -derive -inkey xa.pem -peerkey xb.pub -out sx-alicia.bin
openssl pkeyutl -derive -inkey xb.pem -peerkey xa.pub -out sx-beto.bin
```

**Qué observar:** las dos huellas SHA-256 (*Secure Hash Algorithm*, hash de 256 bits) de `s-alicia.bin` y `s-beto.bin` son idénticas (los dos derivaron el mismo secreto sin enviarlo), y el secreto mide 256 bytes (2048 bits). Lo mismo con X25519, cuyo secreto mide 32 bytes: compara el tamaño de las llaves públicas (`alicia.pub` pesa unos 800 bytes; `xa.pub`, unos 115) y recuerda la tabla de la sección 7. Las llaves privadas cambian en cada corrida, y por eso las huellas que veas serán distintas de las de otra persona: lo que importa es que coincidan entre sí. Prueba `openssl pkeyutl -derive -inkey alicia.pem -peerkey xb.pub` y verás el error de usar llaves de grupos distintos.

> **En la práctica.** Casi nadie implementa Diffie-Hellman a mano: lo hace la biblioteca de TLS, **SSH** (*Secure Shell*) o la VPN. Lo que sí decide un equipo es la configuración. Los servidores web modernos usan `ECDHE` con X25519 por defecto; si por compatibilidad se deja `DHE`, debe ser con grupos `ffdhe2048` o mayores (nunca el primo de 1024 bits de los archivos de ejemplo viejos) y con las suites de exportación desactivadas. Las herramientas de revisión de configuración de TLS marcan primos pequeños, y vale la pena probar la propia con ellas. Y para dispositivos de red, VPN y enlaces entre oficinas, la regla es la misma: grupos de al menos 2048 bits o curvas, y autenticación de los dos extremos con certificados o con llaves precompartidas fuertes, nunca un intercambio sin autenticar.

## La idea clave

Diffie-Hellman convierte una función fácil de calcular y difícil de invertir, la exponenciación modular, en un secreto compartido a la vista de todos: lo que se publica es $g^a$ y $g^b$, y lo que se comparte es $g^{ab}$, que Eva no puede calcular sin un logaritmo discreto. **Protege de quien escucha, no de quien altera: sin autenticación, Malorie en el medio se lo lleva todo; y su seguridad depende del tamaño del grupo, que debe ser de al menos 2048 bits (o una curva).** El capítulo 7 hace lo mismo con otra función de un solo sentido, la factorización, y de ahí sale el cifrado de clave pública y la firma.

## Pruébate

### Pruébate

- **¿Cuántas claves hacen falta para que 100 personas puedan hablar en privado de a pares, y cómo lo resuelve Diffie-Hellman?**
  Respuesta: $100 \cdot 99 / 2 = 4.950$ claves, cada una entregada de antemano. Con Diffie-Hellman cada par acuerda su clave en el momento, por un canal público, sin entrega previa.
- **En $\mathbb{Z}_{23}^*$ con $g = 5$, ¿cuál es el secreto compartido si Alicia elige $a = 6$ y Beto $b = 15$?**
  Respuesta: $A = 5^6 \bmod 23 = 8$ y $B = 5^{15} \bmod 23 = 19$; $s = 19^6 \bmod 23 = 2$ (igual a $8^{15} \bmod 23$).
- **¿Por qué Diffie-Hellman sin autenticación es vulnerable al intermediario?**
  Respuesta: Porque nada en el protocolo prueba quién envió $A$ o $B$. Malorie hace un intercambio con cada lado y queda con las dos claves, y descifra y recifra cada mensaje sin que nadie lo note.
- **¿Por qué un primo seguro $p = 2q + 1$ ayuda?**
  Respuesta: Porque $p - 1$ solo tiene los factores 2 y $q$, así que Pohlig-Hellman no puede reducir el logaritmo a subgrupos pequeños; el único factor grande es $q$.
- **Con BSGS en un grupo de $N$ elementos, ¿cuánto tiempo y memoria se necesitan, y por qué no sirve para $p$ de 2048 bits?**
  Respuesta: Unos $\sqrt{N}$ de tiempo y de memoria. Para $N \approx 2^{2047}$ serían unos $2^{1023}$ pasos y una tabla igual de grande: imposible. Por eso los ataques reales usan la criba del cuerpo de números, que no es genérica.
- **¿Qué fue Logjam y por qué el precálculo importa?**
  Respuesta: Una rebaja a primos de 512 bits (`DHE_EXPORT`) y un abuso de primos de 1024 bits compartidos. La mayor parte del trabajo de la criba depende solo de $p$, así que quien la hace una vez rompe todos los intercambios que usan ese $p$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el DDH es fácil en las curvas con emparejamientos (*pairings*) y qué se construye aprovechando eso?
   Pista: busca «pairing DDH easy gap Diffie-Hellman groups».
2. ¿Cómo funciona OPAQUE paso a paso, y qué papel tienen en él la función pseudoaleatoria oblivious y el intercambio de claves?
   Pista: busca «OPAQUE asymmetric PAKE oblivious PRF».
3. ¿Cómo funciona el algoritmo de cálculo de índices (*index calculus*) y por qué es el antecedente de la criba del cuerpo de números?
   Pista: busca «index calculus discrete logarithm».
4. ¿Qué es el secreto hacia adelante (*forward secrecy*) y por qué se logra con intercambios efímeros ($a$ y $b$ nuevos en cada sesión)?
   Pista: busca «perfect forward secrecy ephemeral Diffie-Hellman».
5. ¿Qué es el ataque de confinamiento en subgrupo pequeño (*small subgroup confinement*) contra Diffie-Hellman con un $g$ elegido por el atacante?
   Pista: busca «small subgroup attack Diffie-Hellman Lim Lee».

## Para saber más

### Para saber más

- [Diffie y Hellman: New Directions in Cryptography (1976)](https://ee.stanford.edu/~hellman/publications/24.pdf) · el artículo original, de apenas diez páginas, en inglés
- [Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice (Logjam)](https://weakdh.org/imperfect-forward-secrecy-ccs15.pdf) · el artículo de CCS 2015, con la medición completa, en inglés
- [weakdh.org](https://weakdh.org/) · la página del ataque Logjam, con la guía de defensa para servidores, en inglés
- [RFC 7919: Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for TLS](https://www.rfc-editor.org/rfc/rfc7919) · los grupos ffdhe y por qué se estandarizaron, en inglés
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) · X25519 y X448, para comparar con este capítulo, en inglés
- [CryptoHack: Modular Arithmetic](https://cryptohack.org/courses/modular/) · retos de aritmética modular y de Diffie-Hellman con práctica en vivo; el curso es gratuito, pero pide crear una cuenta, en inglés
