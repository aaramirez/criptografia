---
titulo: "RSA: cifrado y firma con la factorización"
curso: "Criptografía"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/criptografia/07-rsa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# RSA: cifrado y firma con la factorización

*El capítulo 6 le dio a Alicia y a Beto una manera de acordar una clave sin verse. RSA agrega otra: Beto publica un candado que cualquiera puede cerrar y que solo él sabe abrir, y Alicia cifra directamente el mensaje con él. En este capítulo armas el sistema pieza por pieza con números pequeños que se ven, demuestras que descifra lo que cifra, aceleras el descifrado con el teorema chino del resto, rompes el «RSA de libro de texto» con dos trucos y estudias por qué la factorización sostiene todo y qué errores de uso lo han derribado en la práctica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/07-rsa.html.

El material de Computación está en proceso de curado: puede tener errores.

## El teorema de Euler y la función φ (repaso)

Hasta aquí, Alicia y Beto resolvieron el secreto con una clave compartida (capítulos 3 y 4) y con un acuerdo a gritos (capítulo 6). Falta una tercera forma de lograr la confidencialidad: que Alicia pueda cifrar un mensaje para Beto **sin haber acordado nada antes**, usando solo algo que Beto publicó. Eso es la **criptografía de clave pública** o **asimétrica** (*public-key cryptography*): cada persona tiene un par de claves, una pública que cualquiera conoce y una privada que nunca sale de sus manos.

> **Imagínalo así.** Piensa en un candado abierto. Beto fabrica muchos candados idénticos y los deja en una mesa de la plaza; la llave solo la tiene él. Alicia toma uno, mete su carta en una caja, cierra el candado con un clic (cerrar es fácil y no necesita la llave) y la deja. Eva ve el candado, la caja y a Alicia cerrándolo, pero abrirlo exige la llave de Beto. **RSA** (por sus autores, *Rivest-Shamir-Adleman*) es ese candado hecho con aritmética: **cerrar es elevar a una potencia módulo un número grande, y abrir es elevar a otra potencia que solo conoce quien sabe factorizar ese número**.

RSA lo describieron Ron **Rivest**, Adi **Shamir** y Leonard **Adleman** en 1977 y lo publicaron en 1978 («A Method for Obtaining Digital Signatures and Public-Key Cryptosystems»). Clifford Cocks, de la agencia británica **GCHQ** (*Government Communications Headquarters*, cuartel general de comunicaciones del gobierno), había llegado a la misma idea en 1973, pero se mantuvo secreta hasta 1997. La idea de la clave pública, sin el mecanismo, ya la habían planteado Diffie y Hellman en 1976 (capítulo 6).

La matemática que se usa es de teoría de números elemental; si necesitas repasar las congruencias, los inversos modulares y el teorema chino del resto, están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html), y la divisibilidad y el algoritmo de Euclides, en [su capítulo previo](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html). Aquí solo se repasa lo que se va a usar.

La **función φ de Euler** (*Euler's totient function*), $\varphi(n)$, cuenta cuántos números entre 1 y $n$ son primos relativos con $n$. Para un primo $p$, $\varphi(p) = p-1$, y es multiplicativa para primos distintos: si $n = pq$, entonces $\varphi(n) = (p-1)(q-1)$. Con los primos del curso, $p = 61$ y $q = 53$, $n = 3233$ y $\varphi(n) = 60 \cdot 52 = 3120$. El **teorema de Euler** dice que si $\gcd(a, n) = 1$, entonces $a^{\varphi(n)} \equiv 1 \pmod n$; el **pequeño teorema de Fermat** es el caso $n = p$ primo: $a^{p-1} \equiv 1 \pmod p$ para todo $a$ que no sea múltiplo de $p$.

La asimetría que RSA explota es esta: **multiplicar dos primos es fácil, pero recuperar los dos primos a partir del producto es difícil** (el **problema de la factorización de enteros**, *integer factorization problem*). Sin conocer $\varphi(n)$ no se puede calcular el exponente que invierte la potencia, y calcular $\varphi(n)$ equivale a factorizar $n$.

## Generar las claves: primos grandes con Miller-Rabin

Beto fabrica su par de claves así:

1. Elige dos primos grandes y distintos, $p$ y $q$ (de 1.024 bits cada uno para un módulo de 2.048).
2. Calcula el **módulo** $n = pq$ y $\varphi(n) = (p-1)(q-1)$.
3. Elige un **exponente público** $e$ con $1 < e < \varphi(n)$ y $\gcd(e, \varphi(n)) = 1$. En la práctica casi siempre $e = 65537 = 2^{16}+1$ (el cuarto número de Fermat): es primo y tiene solo dos unos en binario, así que elevar a $e$ cuesta 16 cuadrados y una multiplicación.
4. Calcula el **exponente privado** $d = e^{-1} \bmod \varphi(n)$ con el algoritmo extendido de Euclides.

La **clave pública** es $(n, e)$ y la **privada**, $d$ (junto con $p$ y $q$). Con los números del curso: $e = 17$ y $d = 2753$, porque $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$.

*Diagrama: **El protocolo de RSA con los números del curso.** Beto elige $p = 61$ y $q = 53$, calcula $n = 3233$, $\varphi(n) = 3120$, $e = 17$ y $d = 2753$, y publica $(3233, 17)$ (paso 2). Alicia cifra $m = 65$ como $65^{17} \bmod 3233 = 2790$ y lo envía (pasos 3 y 4). Eva ve $n$, $e$ y $c$ (en rosa), pero para el mensaje necesita $d$, es decir, factorizar $n$. Beto descifra con $d$ (paso 5).* ([ver el diagrama](https://aaramirez.github.io/criptografia/07-rsa.html#07-diagrama-1))

Queda una pregunta práctica: ¿de dónde salen los primos de 1.024 bits? No existe una fórmula; se **buscan**. Se escoge al azar un número impar de 1.024 bits y se le pregunta si es primo; si no, se prueba otro. El **teorema de los números primos** dice que entre los números de $b$ bits uno de cada $\ln(2^b) \approx 0{,}69\,b$ es primo, o sea, uno de cada 710 para 1.024 bits (uno de cada 355 si solo miras los impares). Así que en promedio se prueban unos cientos de candidatos. Lo que hace falta es una prueba de primalidad rápida.

La prueba más usada es la de **Miller-Rabin** (*Miller-Rabin primality test*; Miller, 1976, la versión determinista bajo una hipótesis no demostrada, y Rabin, 1980, la probabilística). Parte del teorema de Fermat, que dice que si $n$ es primo, $a^{n-1} \equiv 1$. El recíproco falla: hay compuestos que pasan esa prueba para todas las bases coprimas, los **números de Carmichael**, el menor de los cuales es $561 = 3 \cdot 11 \cdot 17$. Miller-Rabin cierra esa grieta con una observación sobre las raíces cuadradas de 1. Si $n$ es primo, el único $x$ con $x^2 \equiv 1 \pmod n$ distinto de $\pm 1$ no existe (en un campo, $x^2-1 = (x-1)(x+1)$ solo se anula en $\pm1$). Entonces, escribe $n - 1 = 2^s d$ con $d$ impar y mira la sucesión

$$
a^d,\; a^{2d},\; a^{4d},\; \dots,\; a^{2^{s}d} = a^{n-1} \pmod n.
$$

Si $n$ es primo, la sucesión es o bien $1, 1, \dots, 1$, o bien contiene un $-1$ justo antes del primer 1. Si no cumple ninguna de las dos formas, $a$ es un **testigo** (*witness*) de que $n$ es compuesto. Un compuesto que pasa la prueba con la base $a$ es un **mentiroso fuerte** (*strong liar*) para $a$.

**Teorema 7.1** (Rabin y Monier). Si $n$ es un impar compuesto, a lo sumo la cuarta parte de las bases $a \in \{1, \dots, n-1\}$ son mentirosas fuertes. Por tanto $k$ bases elegidas al azar dejan pasar a un compuesto con probabilidad menor que $4^{-k}$.

Un primo nunca falla (ninguna base lo delata), así que repetir la prueba con $k = 40$ bases deja un error menor que $4^{-40} \approx 2^{-80}$, despreciable; en la práctica la cota real es mucho mejor para candidatos al azar. El laboratorio siguiente deja que lo compruebes con números pequeños.

> **Laboratorio interactivo: Miller-Rabin: prueba candidatos y mira cuántos testigos hacen falta para descartar un compuesto**
>
> Escribe un candidato impar y una base, o usa los botones. Con $n = 561$ (Carmichael) y $a = 2$, la prueba de Fermat dice «primo» para todas las bases coprimas, pero Miller-Rabin lo descarta con 550 de las 558 bases. Prueba 2047 (para la base 2 es mentiroso), 3233 (el módulo del curso) y 7919 (primo, ninguna base lo delata), y usa «Siguiente base al azar» para ver cuántas rondas hacen falta en la práctica.
>
> Un **testigo** es una base con la que la prueba demuestra que n es compuesto; un **mentiroso** es una base con la que un compuesto pasa por primo. Para todo compuesto impar, al menos 3/4 de las bases son testigos (Rabin, 1980). Las bases «al azar» salen de una semilla fija: siempre la misma secuencia.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/07-rsa.html#07-lab-2

En producción esto lo hace la biblioteca: OpenSSL combina divisiones por primos pequeños con varias rondas de Miller-Rabin (más una prueba de Lucas en algunas versiones), y los estándares como **FIPS** (*Federal Information Processing Standards*, normas federales de EE. UU.) 186-5 fijan el número de rondas según el tamaño. Nunca se implementa a mano para un uso real; lo importante es entender por qué funciona.

## Cifrar y descifrar, y la demostración de que funciona

Para cifrar, Alicia toma el mensaje como un número $m$ con $0 \le m < n$ y calcula $c = m^e \bmod n$. Para descifrar, Beto calcula $m = c^d \bmod n$. Con los números del curso: $m = 65$ se cifra en $c = 65^{17} \bmod 3233 = 2790$, y $2790^{2753} \bmod 3233 = 65$. Calcular $65^{17}$ no exige multiplicar 17 veces: se **eleva al cuadrado y se multiplica** (exponenciación rápida, capítulo 6), con las cinco vueltas del bit de $e = 10001_2$.

Falta lo importante: ¿por qué descifrar devuelve $m$? Es un teorema, y la demostración usa solo el pequeño teorema de Fermat y el teorema chino del resto.

**Teorema 7.2** (Corrección de RSA). Sea $n = pq$ con $p \ne q$ primos, y sean $e, d$ tales que $ed \equiv 1 \pmod{\varphi(n)}$. Entonces, para todo entero $m$ con $0 \le m < n$, $(m^e)^d \equiv m \pmod n$.

**Demostración · [Teorema 7.2](https://aaramirez.github.io/criptografia/07-rsa.html#c7-correccion).** Como $ed \equiv 1 \pmod{\varphi(n)}$, existe $k \ge 1$ con $ed = 1 + k\varphi(n) = 1 + k(p-1)(q-1)$. Se prueba la congruencia módulo $p$ y módulo $q$ por separado.

*Módulo $p$.* Hay dos casos. Si $p \mid m$, entonces $m \equiv 0$ y $m^{ed} \equiv 0 \equiv m \pmod p$. Si $p \nmid m$, el pequeño teorema de Fermat da $m^{p-1} \equiv 1 \pmod p$, y entonces

$$
m^{ed} = m \cdot m^{k(p-1)(q-1)} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1^{k(q-1)} = m \pmod p.
$$

*Módulo $q$.* El mismo argumento, intercambiando $p$ y $q$, da $m^{ed} \equiv m \pmod q$.

Como $p$ y $q$ son primos distintos, $\gcd(p, q) = 1$ y el teorema chino del resto dice que una congruencia módulo $p$ y módulo $q$ equivale a una congruencia módulo $pq = n$. Luego $m^{ed} \equiv m \pmod n$, y como $0 \le m < n$, el residuo es el propio $m$. $\blacksquare$

∎

Nótese que la demostración **no** supone que $m$ sea primo relativo con $n$: cubre los pocos mensajes que son múltiplos de $p$ o de $q$, que son justo los que, si se descubrieran, entregarían un factor. También se ve por qué el exponente se calcula módulo $\varphi(n)$ y por qué **conocer $d$ equivale a factorizar $n$**: a partir de $d$ y $e$ se obtiene un múltiplo de $\varphi(n)$ ($ed - 1$) y, con un algoritmo aleatorizado, los factores de $n$.

Un detalle de nombre: la teoría moderna usa $\lambda(n) = \operatorname{mcm}(p-1, q-1)$ (función de Carmichael) en lugar de $\varphi(n)$ para calcular $d$, y da un $d$ más pequeño. Con los números del curso, $\lambda(3233) = 780$ y $d = 413$ también descifra. Los dos sirven.

> **Laboratorio interactivo: RSA con números que se ven: elige p y q, mira n, φ(n), e y d, y cifra un mensaje paso a paso**
>
> Cambia $p$, $q$, $e$ y $m$, o usa los valores del curso (61, 53, 17, 65). Verás el cálculo de cada clave, la tabla de cuadrados y multiplicaciones que cifra $m$, el descifrado con el teorema chino del resto y qué sabe cada personaje. Pulsa «Malorie multiplica» para ver el ataque de maleabilidad de la sección siguiente, y el botón de $e = 3$ con mensaje corto para ver otro fallo del RSA de libro de texto.
>
> Todo se calcula con `BigInt` en tu navegador. Con primos de juguete (hasta cinco cifras) n se factoriza a mano: es a propósito, para que veas cada número. Si p y q son los del curso, n = 3233, φ(n) = 3120, d = 2753 y m = 65 se cifra como 2790.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/07-rsa.html#07-lab-1

## Acelerar con el teorema chino del resto

Descifrar con $d$ es caro: $d$ tiene tantos bits como $n$ (2.048), así que $c^d \bmod n$ son unos 2.048 cuadrados de números de 2.048 bits. Cifrar es barato porque $e$ es corto; descifrar es dos órdenes de magnitud más lento. Como Beto **conoce $p$ y $q$**, puede dividir el trabajo en dos exponenciaciones módulo números de 1.024 bits y recombinar con el **teorema chino del resto** (*Chinese remainder theorem*, CRT).

Se guardan $d_p = d \bmod (p-1)$, $d_q = d \bmod (q-1)$ y $q_{\text{inv}} = q^{-1} \bmod p$. Para descifrar:

$$
m_p = c^{d_p} \bmod p, \qquad m_q = c^{d_q} \bmod q, \qquad h = q_{\text{inv}}\,(m_p - m_q) \bmod p, \qquad m = m_q + h\,q.
$$

Es correcto porque $m \equiv m_q \pmod q$ por construcción y $m \equiv m_q + q_{\text{inv}}(m_p - m_q) q \equiv m_q + (m_p - m_q) = m_p \pmod p$. Con los números del curso: $d_p = 2753 \bmod 60 = 53$, $d_q = 2753 \bmod 52 = 49$, $q_{\text{inv}} = 53^{-1} \bmod 61 = 38$. Para $c = 2790$: $m_p = 45^{53} \bmod 61 = 4$ y $m_q = 34^{49} \bmod 53 = 12$, así que $h = 38\,(4-12) \bmod 61 = 1$ y $m = 12 + 1 \cdot 53 = 65$.

*Diagrama: **Descifrar con el teorema chino del resto.** El cifrado $c = 2790$ se reduce módulo $p = 61$ (da 45) y módulo $q = 53$ (da 34). Se calculan $m_p = 4$ y $m_q = 12$ con los exponentes pequeños $d_p$ y $d_q$, y se recombinan con $h = 1$ en $m = 65$. Con primos de 1.024 bits, son dos exponenciaciones de 1.024 bits en lugar de una de 2.048, unas cuatro veces menos trabajo.* ([ver el diagrama](https://aaramirez.github.io/criptografia/07-rsa.html#07-diagrama-2))

Por eso la clave privada de RSA que guarda OpenSSL no es solo $d$: trae $p$, $q$, $d_p$, $d_q$ y $q_{\text{inv}}$, justo los valores del teorema chino del resto. La práctica de esta sección lo muestra con una clave real.

### Práctica (en la terminal): Genera una clave RSA con OpenSSL e inspecciónala: encuentra n, e, d, p y q, y cifra el mensaje del curso

Vas a crear la clave RSA de Alicia (`alicia-rsa.key`), que reutiliza el capítulo 9 para firmar, y a mirar por dentro lo que acabas de leer. Trabaja en la carpeta `cripto` de tu carpeta personal. OpenSSL viene con Git for Windows (usa Git Bash) y, si PowerShell no lo encuentra, ejecútalo desde Git Bash o instálalo con `winget install ShiningLight.OpenSSL.Light`; en macOS el `openssl` del sistema es LibreSSL y le faltan opciones, así que instala `brew install openssl@3` y usa ese. El generador imprime puntos y signos `+` mientras busca los primos: es su progreso, no un error.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\cripto" | Out-Null
Set-Location "$HOME\cripto"
Set-Content -NoNewline -Path mensaje.txt -Value 'Paga $100 a Beto'

# macOS y Linux
mkdir -p ~/cripto
cd ~/cripto
printf 'Paga $100 a Beto' > mensaje.txt
```

```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out alicia-rsa.key
openssl pkey -in alicia-rsa.key -text -noout
openssl pkey -in alicia-rsa.key -pubout -out alicia-rsa.pub
openssl pkeyutl -encrypt -pubin -inkey alicia-rsa.pub -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -in mensaje.txt -out mensaje.rsa1
openssl pkeyutl -encrypt -pubin -inkey alicia-rsa.pub -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -in mensaje.txt -out mensaje.rsa2
openssl dgst -sha256 mensaje.rsa1 mensaje.rsa2
openssl pkeyutl -decrypt -inkey alicia-rsa.key -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -in mensaje.rsa1
```

Si ya hiciste el capítulo 3, `mensaje.txt` ya existe: los dos primeros comandos de cada grupo solo crean la carpeta y el archivo otra vez, y puedes saltarlos.

**Qué observar:** el segundo comando imprime la clave con los nombres de este capítulo: `modulus` es $n$ (2.048 bits, unos 256 bytes), `publicExponent` es $e$ (65537), `privateExponent` es $d$ (del tamaño de $n$), `prime1` y `prime2` son $p$ y $q$, y `exponent1`, `exponent2` y `coefficient` son $d_p$, $d_q$ y $q_{\text{inv}}$: la clave guarda los valores del teorema chino del resto para descifrar más rápido. Los dos cifrados `mensaje.rsa1` y `mensaje.rsa2` son del mismo mensaje y tienen 256 bytes, pero sus huellas SHA-256 (*Secure Hash Algorithm*, hash de 256 bits) son **distintas**: **OAEP** (relleno de cifrado, sección siguiente) mete un valor al azar en cada cifrado, y por eso RSA con relleno no es determinista (la sección siguiente explica por qué importa). El último comando descifra y devuelve `Paga $100 a Beto`.

## Por qué el RSA de libro de texto es inseguro: determinismo y maleabilidad

Todo lo anterior describe el **RSA de libro de texto** (*textbook RSA*): cifrar es $c = m^e \bmod n$ y nada más. Es correcto, pero inseguro de varias formas, que se ven sin factorizar nada.

**Es determinista.** El mismo mensaje y la misma clave pública dan siempre el mismo cifrado. Eva no necesita $d$ si los mensajes posibles son pocos: si sabe que Alicia manda `Paga $100 a Beto` o `Paga $500 a Beto`, cifra los dos candidatos con la clave pública de Beto y compara. Es un **ataque de diccionario** (en el lenguaje de los juegos del capítulo 2, el adversario gana **IND-CPA**, *indistinguishability under chosen-plaintext attack*, indistinguibilidad bajo texto elegido, con ventaja casi 1: cifra los dos mensajes que elige y compara con el desafío). Ningún esquema determinista de clave pública puede ser seguro frente a texto elegido, porque la clave pública es de todos.

**Es maleable.** Como $(m_1 m_2)^e = m_1^e m_2^e$, el cifrado conserva la multiplicación: si Malorie intercepta $c = m^e$, calcula $c' = c \cdot 2^e \bmod n$ y se lo manda a Beto, que descifra $c'^d = m \cdot 2 \bmod n$: **el doble del mensaje original**, sin que Malorie conozca $m$ ni $d$. Con $m = 65$ y los números del curso, $c' = 2790 \cdot 2^{17} \bmod 3233 = 3017$ y Beto descifra 130. El botón de Malorie del laboratorio de arriba lo hace. En el capítulo 4 viste la maleabilidad de CTR (cambiar `1` por `9` con un **XOR**, *exclusive or*, o exclusivo); esta es la maleabilidad **multiplicativa** de RSA, y las dos se cierran de la misma manera: con un esquema que autentique o que ate los bytes del mensaje.

**Con exponente y mensaje pequeños, no hay módulo.** Con $e = 3$ y un mensaje corto, $m^3 < n$ y nunca ocurre la reducción: el cifrado es $m^3$ en los enteros, y su raíz cúbica real devuelve $m$ sin tocar $d$ (el botón de $e = 3$ del laboratorio lo muestra con $m = 14$, $c = 2744$). El **ataque de difusión de Håstad** (*Håstad's broadcast attack*, 1985) lo generaliza: si el mismo mensaje se cifra con $e = 3$ para tres destinatarios distintos, el teorema chino del resto recompone $m^3$ en los enteros y la raíz cúbica lo entrega.

Las dos primeras fallas piden lo mismo: **aleatorizar el cifrado**. La idea es de Goldwasser y Micali (1984, «Probabilistic Encryption»), y es el primer ejemplo de un esquema con seguridad semántica demostrable (capítulo 2).

## Relleno OAEP y el ataque de Bleichenbacher (1998)

Para cifrar bien con RSA se **rellena** el mensaje antes de elevarlo. El relleno más antiguo y todavía muy extendido es el de **PKCS #1 v1.5** (*Public-Key Cryptography Standards*, estándares de criptografía de clave pública): el bloque a cifrar es `00 02 ‖ bytes aleatorios no nulos ‖ 00 ‖ mensaje`. Es de 1993 y tiene un problema que Bleichenbacher expuso en 1998 (y que el ataque ROBOT, en 2017, mostró que seguía vivo casi veinte años después), de los que enseñan la lección más importante del capítulo: **el que descifra no debe decir por qué falló**.

En 1998, Daniel **Bleichenbacher** (en «Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1») mostró que un servidor de **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) que responde de manera distinta cuando el descifrado **no empieza por `00 02`** es un **oráculo** (*oracle*) que Malorie puede explotar. Si ella tiene un cifrado $c$ de un mensaje que le interesa, manda al servidor $c' = c \cdot s^e \bmod n$ para valores $s$ que elige; el servidor descifra $c'$, que es el cifrado de $s \cdot m \bmod n$, y responde si el resultado tiene el relleno correcto (empieza por `00 02`) o no. Un «sí» dice que $s \cdot m \bmod n$ cae en un intervalo estrecho, $[2B, 3B)$ con $B = 2^{8(k-2)}$, y cada «sí» recorta el intervalo donde puede estar $m$. Con del orden de un millón de consultas en el artículo original para un módulo de 1.024 bits (los ataques posteriores necesitan bastantes menos), el intervalo se reduce a un valor: $m$.

Es parecido al ataque de oráculo de relleno de **CBC** (*Cipher Block Chaining*, encadenamiento de bloques) del capítulo 4 (Vaudenay, 2002): una pregunta de «sí o no» sobre el relleno, repetida miles de veces, descifra un mensaje sin conocer la clave. La figura muestra el ataque a grandes rasgos; no se implementa aquí porque un servidor vulnerable de verdad no es tuyo.

*Diagrama: **El oráculo de Bleichenbacher a grandes rasgos.** Malorie envía al servidor cifrados modificados $c' = c \cdot s^e \bmod n$ (1). El servidor descifra y responde «relleno válido» o «error» (2), y esa respuesta le dice a Malorie que $s \cdot m$ está en el intervalo $[2B, 3B)$ (3). Repetida con valores $s$ cada vez más cuidadosos, converge a $m$. No se rompe el RSA ni se factoriza nada: se explota la respuesta del servidor.* ([ver el diagrama](https://aaramirez.github.io/criptografia/07-rsa.html#07-diagrama-3))

El ataque no es historia antigua. En 2016, **DROWN** (*Decrypting RSA with Obsolete and Weakened eNcryption*) lo reutilizó contra servidores que aún aceptaban el SSLv2, y en 2017 el ataque **ROBOT** (*Return Of Bleichenbacher's Oracle Threat*) encontró oráculos de este tipo en implementaciones de TLS de varios fabricantes conocidos. La defensa de TLS 1.0 a 1.2 (cuando el relleno es incorrecto, seguir como si hubiera funcionado, con un valor al azar) es frágil: cualquier diferencia de tiempo o de mensaje la abre. TLS 1.3 eliminó por completo el intercambio de claves con RSA (capítulo 10).

La solución de fondo es OAEP (*Optimal Asymmetric Encryption Padding*, relleno asimétrico óptimo; Bellare y Rogaway, 1994; PKCS #1 versión 2.x, [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)). Mezcla el mensaje con una semilla aleatoria con dos pasadas de una función de máscara (*mask generation function*, MGF, construida con un hash como los del [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html)): es una red de Feistel de dos rondas (capítulo 3) sobre el bloque. Si algo del bloque se altera, el descifrado produce basura y falla el chequeo del hash de la etiqueta, **sin pistas sobre dónde**. Con OAEP, RSA es seguro frente a texto elegido bajo el supuesto de que RSA es una permutación de trampilla y el hash se comporta como un oráculo aleatorio (la demostración original tenía un fallo que Shoup corrigió en 2001, y Fujisaki, Okamoto, Pointcheval y Stern la probaron para RSA). Aun así, una implementación de OAEP puede filtrar por tiempo (Manger, 2001, atacó un detalle de implementación), así que se usa una biblioteca revisada.

*Diagrama: **El relleno OAEP.** El bloque $DB$ junta un hash de la etiqueta, ceros, un byte `01` y el mensaje. Una semilla aleatoria pasa por la función de máscara (MGF) para enmascarar $DB$, y el resultado enmascarado pasa por otra MGF para enmascarar la semilla: dos rondas de Feistel. El bloque $EM = 00 \,\|\, \text{maskedSeed} \,\|\, \text{maskedDB}$ es lo que se eleva a $e$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/07-rsa.html#07-diagrama-4))

En la práctica, RSA se usa para cifrar solo una clave de sesión de 16 o 32 bytes (que cabe de sobra en un bloque con OAEP) y esa clave cifra el mensaje con **AES-GCM** (*Advanced Encryption Standard* en modo *Galois/Counter*) o ChaCha20-Poly1305 (capítulo 4): es el **cifrado híbrido** (*hybrid encryption*). Nadie cifra archivos enteros con RSA.

## Factorizar: de la división por tentativa a la criba de cuerpo de números

Toda la seguridad de RSA descansa en que Eva no pueda factorizar $n$. (La dirección contraria, que romper RSA exija factorizar, es una pregunta abierta: no se sabe si existe otra manera de invertir $m \mapsto m^e$; pero nadie la conoce.) Los algoritmos de factorización, de menor a mayor sofisticación:

- **División por tentativa**: probar los primos hasta $\sqrt n$. Para $n$ de 2.048 bits son $2^{1024}$ divisiones: absurdo. Con $n = 3233$ basta probar hasta 56.
- **Rho de Pollard** (1975): encuentra un factor $p$ en unos $\sqrt p$ pasos, con memoria constante. Sirve para primos de unos 60 bits, no para los de RSA.
- **Método $p-1$ de Pollard** (1974) y **curvas elípticas de Lenstra** (*elliptic curve method*, ECM, 1987): encuentran factores pequeños de un número grande. Por eso los primos de RSA no deben ser de «forma especial» (por ejemplo, con $p-1$ de factores pequeños).
- **Criba cuadrática** (Pomerance, 1981): la primera con tiempo subexponencial; con ella se factorizó el RSA-129 (un módulo de 129 cifras decimales, propuesto como reto en 1977) en 1994.
- **Criba de cuerpo de números general** (*general number field sieve*, GNFS, años 1988 a 1990): el mejor algoritmo clásico conocido, con tiempo

$$
L_n\!\left[\tfrac13, c\right] = \exp\!\Big( \big(c + o(1)\big)\,(\ln n)^{1/3}\,(\ln\ln n)^{2/3} \Big), \qquad c = \left(\tfrac{64}{9}\right)^{1/3} \approx 1{,}92.
$$

No es polinómico (por eso RSA sigue en pie), pero tampoco es exponencial en los bits: cada bit que se agrega al módulo cuesta menos que el anterior. El récord público con GNFS es el **RSA-250** (829 bits, 250 cifras decimales), factorizado en febrero de 2020 por Boudot, Gaudry, Guillevic, Heninger, Thomé y Zimmermann con unos 2.700 años de un núcleo de procesador; antes, el RSA-768 (768 bits), en diciembre de 2009 por Kleinjung y su equipo, con del orden de 2.000 años de un núcleo. Las cifras de núcleo-años no son comparables entre sí (los equipos de referencia cambian).

*Diagrama: **Tamaño del módulo y seguridad equivalente.** Según el **NIST** (*National Institute of Standards and Technology*, instituto de estándares de EE. UU.; SP 800-57, *Special Publication*, publicación especial, parte 1), un módulo RSA de 2.048 bits ofrece unos 112 bits de seguridad, de 3.072 bits unos 128, de 7.680 unos 192 y de 15.360 unos 256. Duplicar el módulo no duplica la seguridad. Una curva de 256 bits (capítulo 8) da 128 bits de seguridad.* ([ver el diagrama](https://aaramirez.github.io/criptografia/07-rsa.html#07-diagrama-5))

De ahí la regla práctica: 1.024 bits ya no se acepta, **2.048 es el mínimo actual** y 3.072 es lo que se pide si debe durar más allá de 2030. Cada duplicación del módulo multiplica por unas ocho veces el costo de descifrar, así que no se compensa subiendo a 15.360 bits: para ese nivel se pasa a curvas elípticas (capítulo 8). Y el algoritmo de Shor (1994) factoriza en tiempo polinómico en una computadora cuántica suficientemente grande: ninguna cantidad de bits salva a RSA de eso, y por eso el capítulo 12 trata la migración. Los algoritmos cuánticos están en [Computación cuántica](https://aaramirez.github.io/computacion-cuantica/temario.html).

## Errores reales: primos compartidos, exponentes pequeños y aleatoriedad pobre

La matemática de RSA casi nunca se rompe. Lo que se rompe es la generación de las claves: un generador de números aleatorios débil produce claves que **no son tan independientes como deberían**.

**Primos compartidos.** Si dos módulos $n_1 = p q_1$ y $n_2 = p q_2$ comparten un primo, el **máximo común divisor** (MCD, *greatest common divisor*) $\gcd(n_1, n_2) = p$ se calcula en microsegundos con Euclides, y las dos claves caen sin factorizar nada. En 2012, dos equipos lo midieron en Internet. Heninger, Durumeric, Wustrow y Halderman («Mining Your Ps and Qs») revisaron millones de claves públicas de TLS y **SSH** (*Secure Shell*), hallaron que alrededor del 0,5 % de los servidores de TLS (unos 64.000) usaban claves factorizables, y rastrearon la causa: dispositivos embebidos (routers, cortafuegos) que generaban su clave **al arrancar**, antes de que el sistema operativo reuniera suficiente entropía. Lenstra y otros («Ron was wrong, Whit is right», 2012) llegaron a una conclusión parecida con otra colección. Comparar todas las parejas es cuadrático, pero con un **árbol de productos** se calcula en tiempo casi lineal, y así se revisaron millones de claves en horas. El tercer laboratorio lo reproduce con módulos de 32 bits.

> **Laboratorio interactivo: Primos compartidos: calcula el máximo común divisor entre miles de módulos públicos de juguete y mira cuáles caen**
>
> Elige cuántas claves públicas recoge Eva y cuántos primos distintos llega a producir un generador de aleatoriedad pobre. Al pulsar «Calcular» se compara cada pareja con el algoritmo de Euclides (cientos de miles de MCD en unos instantes) y las claves que comparten un primo con otra se pintan y se factorizan, junto con la tabla de los primeros $n = p \cdot q$ rotos. Con 1.000 claves y 1.500 primos disponibles, cae una gran parte; con mucha más variedad de primos, casi ninguna.
>
> Cada módulo es n = p·q con primos de 16 bits (entre 32.768 y 65.535: hay unos 3.000), así que cada n cabe en un número de JavaScript. El «generador pobre» solo alcanza a producir tantos primos distintos como marca el segundo deslizador. En la vida real los primos tienen 1.024 bits y hay unos 10^305 posibles: con aleatoriedad buena, dos claves no comparten primo jamás.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/07-rsa.html#07-lab-3

**Exponente público pequeño.** Con $e = 65537$ no hay riesgo conocido; con $e = 3$ y un relleno mal hecho, sí (el ataque de difusión de Håstad de arriba y falsificaciones de firmas con el relleno v1.5, como la de Bleichenbacher en 2006). **Exponente privado pequeño**: si $d < n^{1/4}/3$, el ataque de **Wiener** (1990) recupera $d$ con fracciones continuas. Por eso se elige $e$ pequeño y $d$ sale grande, y no al revés.

**Estructura en la generación.** En octubre de 2017, el ataque **ROCA** (**CVE**, *Common Vulnerabilities and Exposures*, identificador público de vulnerabilidades: CVE-2017-15361) mostró que la biblioteca de un fabricante de chips (Infineon) generaba primos con una forma especial que permitía factorizar claves de 1.024 y 2.048 bits con un método de Coppersmith: las claves de millones de tarjetas inteligentes y llaves de seguridad quedaron comprometidas aunque pasaban todas las pruebas de primalidad.

> **Un caso real.** Entre septiembre de 2006 y mayo de 2008, el paquete de OpenSSL de una distribución de Linux muy usada incluía una modificación que, por querer silenciar una advertencia de una herramienta de análisis, dejó al generador de números aleatorios sin su fuente de entropía casi por completo: lo único que variaba era el identificador del proceso, así que cada tipo y tamaño de clave solo podía tomar unos 32.000 valores (CVE-2008-0166). Un atacante podía generar las 32.768 claves posibles de antemano y comparar. Se supo en mayo de 2008, y hubo que regenerar todas las claves de SSH, de TLS y de **VPN** (*Virtual Private Network*, red privada virtual) hechas con esa versión: la matemática de RSA no falló; falló el origen de los números aleatorios.

> **En la práctica.** Una clave RSA se genera **una vez, con una biblioteca revisada y entropía real** (en un servidor, después de arrancar del todo; en un dispositivo, con un generador de hardware). Nunca la mezcles con trozos escritos a mano. En producción hoy se prefiere RSA con módulos de 3.072 bits o curvas elípticas (capítulo 8), con relleno OAEP al cifrar y **PSS** (*Probabilistic Signature Scheme*, esquema de firma probabilístico) al firmar (capítulo 9); y se puede revisar una colección propia de claves con un MCD por lotes antes de ponerla en servicio. Para cifrar datos grandes: cifrado híbrido, con RSA solo para la clave simétrica.

## La idea clave

RSA convierte la dificultad de factorizar $n = pq$ en un candado: cualquiera cierra con $(n, e)$, solo quien conoce $p$ y $q$ abre con $d$, y el teorema de Euler y el teorema chino del resto demuestran que abrir devuelve el mensaje. Pero la fórmula $m^e \bmod n$ por sí sola es determinista y maleable, y el relleno PKCS #1 v1.5 convirtió la respuesta del servidor en un oráculo. **Nunca RSA a secas: siempre con un relleno demostrado (OAEP para cifrar, PSS para firmar)**, y con primos generados con aleatoriedad buena: las claves reales se han roto casi siempre por eso, no por la factorización.

## Pruébate

### Pruébate

- **Con $p = 61$, $q = 53$ y $e = 17$, ¿cuánto vale $d$ y cómo se comprueba?**
  Respuesta: $d = 2753$, porque $e \cdot d \equiv 1 \pmod{\varphi(n)}$ con $\varphi(n) = 3120$: $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$.
- **¿Por qué la demostración de corrección de RSA no supone que $m$ sea primo relativo con $n$?**
  Respuesta: Porque se prueba módulo $p$ y módulo $q$ por separado: si $p \mid m$ ambos lados valen 0 módulo $p$, y si no, se usa Fermat. El teorema chino del resto junta los dos resultados.
- **¿Por qué el número 561 engaña a la prueba de Fermat pero no a Miller-Rabin?**
  Respuesta: Es un número de Carmichael: pasa $a^{n-1} \equiv 1$ para toda base coprima. Miller-Rabin además exige que la sucesión de cuadrados llegue a 1 pasando por $-1$, y para 561 la gran mayoría de las bases (550 de 558) lo incumple.
- **Malorie multiplica un cifrado RSA por $2^e$. ¿Qué descifra Beto y qué lo evita?**
  Respuesta: Beto descifra el doble del mensaje original (módulo $n$). Lo evita un relleno con estructura comprobable, como OAEP, que hace que el resultado de la manipulación no tenga el formato correcto y se rechace.
- **¿Qué es un oráculo de relleno y qué tiene en común el de Bleichenbacher con el de Vaudenay?**
  Respuesta: Es un servidor que responde, aunque sea indirectamente, si un relleno es válido. Las dos veces, una pregunta de «sí o no» repetida muchas veces descifra un mensaje sin la clave; las dos se cierran no distinguiendo los errores y usando cifrado autenticado u OAEP.
- **¿Cómo caen dos claves RSA que comparten un primo?**
  Respuesta: $\gcd(n_1, n_2)$ da el primo común $p$; $q_1 = n_1/p$ y $q_2 = n_2/p$ completan los dos factores, y de ahí salen las dos claves privadas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la conjetura de la «hipótesis RSA» (*RSA assumption*) y en qué se diferencia de «factorizar es difícil»?
   Pista: busca «RSA problem vs factoring problem Boneh».
2. ¿Qué es un primo seguro y por qué algunos estándares los pedían para RSA?
   Pista: busca «safe prime RSA p-1 method».
3. ¿Cómo funciona el ataque de Wiener con fracciones continuas?
   Pista: busca «Wiener attack small private exponent continued fractions».
4. ¿Qué es la ventana deslizante en la exponenciación modular y cómo difiere del cuadrar y multiplicar básico?
   Pista: busca «sliding window exponentiation Menezes».
5. ¿Qué es el ataque de fallos (Bellcore) sobre el descifrado con teorema chino del resto (RSA-CRT)?
   Pista: busca «Bellcore attack RSA-CRT fault».
6. ¿Qué es RSA-KEM (*Key Encapsulation Mechanism*, mecanismo de encapsulación de claves) y por qué no necesita relleno para cifrar una clave de sesión?
   Pista: busca «RSA-KEM ISO 18033 key encapsulation».

## Para saber más

### Para saber más

- [Katz y Lindell, Introduction to Modern Cryptography, 3.ª ed., capítulos sobre teoría de números y RSA](https://www.cs.umd.edu/~jkatz/imc.html) · el texto de referencia, en inglés
- [Boneh, «Twenty Years of Attacks on the RSA Cryptosystem» (1999)](https://crypto.stanford.edu/~dabo/papers/RSA-survey.pdf) · un recorrido por los ataques, en inglés
- [Bleichenbacher, «Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1» (CRYPTO 1998)](https://archiv.infsec.ethz.ch/education/fs08/secsem/bleichenbacher98.pdf) · el artículo original, en inglés
- [RFC 8017: PKCS #1 versión 2.2](https://www.rfc-editor.org/rfc/rfc8017) · el estándar de RSA, con OAEP y PSS, en inglés
- [factorable.net: «Mining Your Ps and Qs»](https://factorable.net/) · el estudio de las claves factorizables de 2012, en inglés
- [Cryptopals, conjunto 5](https://cryptopals.com/sets/5) · los retos 39 (implementar RSA) y 40 (la difusión con e = 3), en inglés
