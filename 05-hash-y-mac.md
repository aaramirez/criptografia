---
titulo: "Funciones hash, MAC y derivación de claves"
curso: "Criptografía"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/criptografia/05-hash-y-mac.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones hash, MAC y derivación de claves

*En el capítulo 4 el mensaje de Alicia ya viaja cifrado, pero Malorie lo cambia sin que Beto se entere: cifrar no autentica. Este capítulo construye la pieza que falta debajo de la etiqueta de un cifrado autenticado: una huella corta de cualquier dato (la función hash), un modo de usarla con una clave para que solo Alicia y Beto puedan producirla (el MAC y HMAC), cómo sacar varias claves de un secreto (HKDF) y cómo estirar una contraseña (Argon2). Al final, la garantía que se le agrega al mensaje es la integridad: Beto sabe que nadie lo tocó.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/05-hash-y-mac.html.

El material de Computación está en proceso de curado: puede tener errores.

## Resistencia a preimagen, a segunda preimagen y a colisiones

Una **función hash criptográfica** (*cryptographic hash function*) toma datos de cualquier largo y devuelve una huella de largo fijo, el **resumen** o *hash* (*digest*): 256 bits en SHA-256 (*Secure Hash Algorithm*, algoritmo de hash seguro), sin importar si la entrada es un mensaje de 16 bytes o una película. Sin clave, sin secretos y determinista: la misma entrada da siempre la misma huella. La huella del mensaje de Alicia es

```
SHA-256("Paga $100 a Beto") = da37c23462336902c3e8d83c187d19dc9a8aa28c731b20e2c8c51a07e7849135
```

> **Imagínalo así.** Una huella dactilar identifica a una persona sin contener a la persona: es corta, se calcula en un segundo y, por razones prácticas, no hay dos iguales. Pero no se puede reconstruir un rostro a partir de ella, y es muy difícil encontrar a otra persona con la misma huella. Eso mismo se le pide a un hash, con la salvedad de que aquí hablamos de «difícil» en un sentido computacional preciso.

Para que sirva de huella tiene que cumplir tres propiedades, cada una con su costo de ataque. Con una función $H$ de $n$ bits de salida:

- **Resistencia a la preimagen** (*preimage resistance*): dada una huella $h$, es difícil hallar algún mensaje $m$ con $H(m) = h$. Probar mensajes al azar cuesta del orden de $2^n$.
- **Resistencia a la segunda preimagen** (*second-preimage resistance*): dado un mensaje $m$, es difícil hallar otro $m' \neq m$ con $H(m') = H(m)$. También del orden de $2^n$.
- **Resistencia a colisiones** (*collision resistance*): es difícil hallar **cualquier** par $m \neq m'$ con la misma huella. Cuesta del orden de $2^{n/2}$, por la paradoja de la sección siguiente.

*Diagrama: **Tres preguntas sobre una huella.** En la preimagen el atacante conoce solo $h$ y busca el mensaje; en la segunda preimagen conoce un mensaje y busca otro con su misma huella; en la colisión es él quien elige los dos. Cada pregunta tiene su costo genérico: $2^n$, $2^n$ y $2^{n/2}$, que para SHA-256 son $2^{256}$, $2^{256}$ y $2^{128}$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-1))

Las tres no son independientes: una función resistente a colisiones es resistente a segunda preimagen (si pudieras hallar $m'$ para un $m$ dado, tendrías una colisión). Lo contrario no vale, y por eso la colisión es la propiedad que primero cae cuando una función envejece. Las huellas sirven para comprobar que un archivo descargado es el que publicó su autor, para identificar contenido sin compararlo byte a byte, para los compromisos del capítulo 11, y como paso previo a una firma digital: no se firma el documento entero, se firma su huella ([capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)). Un hash **no** es un cifrado (no hay llave ni forma de volver) y tampoco es una forma segura de guardar contraseñas, como se verá en la sección 7.

No hay que confundir un hash criptográfico con el de una tabla hash, el de `dict` en Python o el de `HashMap` en Java: aquellos solo reparten claves en cubetas y no resisten a un adversario ([Tablas hash, en Algoritmos](https://aaramirez.github.io/algoritmos/05-tablas-hash.html)). Con los criptográficos se cuenta además una propiedad que no está en la lista: el **efecto avalancha** (*avalanche effect*), que cambiar un solo bit de la entrada cambia, en promedio, la mitad de los bits de la salida. Cambia `Paga $100 a Beto` por `Paga $900 a Beto` y la huella pasa de `da37c234…` a `78a20854…`: 57 de los 64 dígitos hexadecimales son distintos, y 114 de los 256 bits.

### Práctica (en la terminal): Calcula el hash de un archivo, cambia un carácter y vuelve a calcularlo

Vas a calcular el SHA-256 del mensaje de Alicia en un archivo, con la herramienta que trae tu sistema. Trabaja en la carpeta `cripto`. Si `mensaje.txt` no existe, créalo sin salto de línea final (si tiene un salto, la huella no será la del capítulo):

```
# Windows (PowerShell)
Set-Location $HOME\cripto
Set-Content -NoNewline -Encoding ascii -Path mensaje.txt -Value 'Paga $100 a Beto'
Get-FileHash mensaje.txt -Algorithm SHA256

# macOS
cd ~/cripto
printf 'Paga $100 a Beto' > mensaje.txt
shasum -a 256 mensaje.txt

# Linux
cd ~/cripto
printf 'Paga $100 a Beto' > mensaje.txt
sha256sum mensaje.txt
```

Ahora cambia un carácter, el `1` por un `9`, y calcula de nuevo:

```
# Windows (PowerShell)
Set-Content -NoNewline -Encoding ascii -Path mensaje900.txt -Value 'Paga $900 a Beto'
Get-FileHash mensaje900.txt -Algorithm SHA256

# macOS
printf 'Paga $900 a Beto' > mensaje900.txt
shasum -a 256 mensaje900.txt

# Linux
printf 'Paga $900 a Beto' > mensaje900.txt
sha256sum mensaje900.txt
```

**Qué observar:** la primera huella es

```
da37c23462336902c3e8d83c187d19dc9a8aa28c731b20e2c8c51a07e7849135
78a2085405f85919e4ae56dc0b2e0d72243fa36d5a6b4fe3a7403b49c7de562c
```

(en Windows, en mayúsculas; la segunda línea es la del archivo con `$900`). Compara las dos a ojo: no queda ningún trozo reconocible, aunque la entrada cambió en un solo carácter, y de los 64 dígitos hexadecimales cambian 57. Si tu primera huella no coincide, revisa que el archivo mida 16 bytes.

## La paradoja del cumpleaños y el límite de 2ⁿ/²

¿Cuántas personas hacen falta en una sala para que haya, con probabilidad mayor que un medio, dos con el mismo cumpleaños? No 183: **23**. Hay $\binom{23}{2} = 253$ parejas, y cada una tiene una probabilidad de $1/365$ de coincidir. Con $k$ valores al azar entre $N$ posibles, la probabilidad de que haya al menos una coincidencia es aproximadamente

$$
P(k) \approx 1 - e^{-k^2/(2N)}.
$$

Es del 50 % cuando $k \approx 1{,}18\sqrt{N}$, y la espera típica hasta la primera coincidencia es unas $1{,}25\sqrt{N}$ intentos. La clave es que el número de pares crece como $k^2$. Para un hash de $n$ bits, $N = 2^n$, y el atacante guarda las huellas que va viendo en una tabla y se detiene en la primera repetida: una **colisión** (*collision*) cuesta unos $2^{n/2}$ intentos, no $2^n$. Por eso un hash de 128 bits solo ofrece 64 bits de seguridad contra colisiones, y SHA-256 ofrece 128. Es el límite genérico: ninguna función puede resistir mejor, y las que caen antes lo hacen porque tienen una debilidad de diseño.

El mismo cálculo explica ataques que no tienen nada que ver con hashes. En 2016, el ataque *Sweet32* (Bhargavan y Leurent) aprovechó que un cifrado de bloque de 64 bits en **CBC** (*Cipher Block Chaining*, encadenamiento de bloques; capítulo 4) repite un bloque de cifrado después de unos $2^{32}$ bloques, es decir, unos 32 GiB en la misma conexión (en la práctica, el ataque necesitó capturar unos 785 GB de tráfico), y recuperó una cookie de sesión de **HTTPS** (*HTTP Secure*, HTTP sobre una conexión cifrada).

> **Laboratorio interactivo: La paradoja del cumpleaños: recorta el hash a 8, 16 y 24 bits y busca colisiones; compara los intentos con √N**
>
> El laboratorio calcula de verdad el SHA-256 de mensajes `Paga $k a Beto` con $k$ creciente, se queda con los primeros 8, 12, 16, 20, 24 o 28 bits y se detiene en la primera huella repetida. Con 16 bits, la primera búsqueda termina en el intento 237, con `Paga $1 a Beto` y `Paga $236 a Beto`. Repite veinte búsquedas por cada tamaño y compara la media con $\sqrt{N}$: con 8 bits son unos 23 intentos (teoría: 20), con 16 bits unos 330 (teoría: 321) y con 24 bits unos 4.885 (teoría: 5.134). Mira en la gráfica logarítmica cómo la colisión crece con la mitad de los bits que una preimagen.
>
> Cada intento calcula el SHA-256 de un mensaje «Paga $k a Beto» con un k distinto y se queda con los primeros *n* bits. Se guarda una tabla con las huellas vistas; el primer intento cuya huella ya está en la tabla es la colisión. Cada búsqueda de un mismo tamaño empieza en un rango de k distinto (semilla fija: la primera búsqueda con 16 bits da siempre lo mismo, y las veinte primeras dan siempre la misma media). La teoría dice que la espera típica es de unas 1,25 veces la raíz de 2^*n*; encontrar un mensaje con una huella dada de antemano (una preimagen) cuesta 2^*n*.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-lab-1

Mira qué pasa con un tamaño real. Con 8 bits, la colisión llega a los 20 intentos; con 24 bits, a los 5.000; con 32 bits, a los 80.000 y con 64 bits ya son $2^{32}$, cuatro mil millones, al alcance de un computador común. Un hash de 128 bits es insuficiente hoy; uno de 160 bits (**SHA-1**, *Secure Hash Algorithm 1*, de 1995) tiene un límite genérico de $2^{80}$ que ya es caro; y uno de 256 bits tiene $2^{128}$, fuera de alcance. El atacante de verdad no necesita memoria: hay variantes de búsqueda de ciclos (Pollard, y van Oorschot y Wiener para hacerlas en paralelo) que logran el mismo $2^{n/2}$ sin guardar la tabla.

## Merkle-Damgård, SHA-256 y el ataque de extensión de longitud

¿Cómo se construye una función que acepta una entrada de cualquier largo? Ralph Merkle e Ivan Damgård demostraron, de forma independiente (1989), una receta que usan **MD5** (*Message-Digest Algorithm 5*), SHA-1 y SHA-2. Se parte de una **función de compresión** (*compression function*) $f$ que toma un estado y un bloque de longitud fija y devuelve un estado del mismo tamaño. El mensaje se rellena con un `1`, ceros y su propia longitud, se parte en bloques y se encadena desde un valor inicial constante, el **IV** (*initialization vector*, vector de inicialización):

$$
h_0 = IV, \qquad h_i = f(h_{i-1}, M_i), \qquad H(M) = h_k.
$$

*Diagrama: **Merkle-Damgård.** El estado empieza en un valor constante (el IV), cada bloque del mensaje pasa por la función de compresión $f$ junto con el estado anterior, y la salida del hash es el último estado. El último bloque lleva el relleno y la longitud del mensaje. La construcción hereda la resistencia a colisiones de $f$, y también hereda un defecto: el hash es el estado completo.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-2))

SHA-256 (de la familia SHA-2, que diseñó la **NSA**, *National Security Agency*, la agencia de seguridad de EE. UU., y se estandarizó en 2002; hoy en la norma **FIPS** [180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final), *Federal Information Processing Standards*, del **NIST**, *National Institute of Standards and Technology*, el instituto de estándares de EE. UU.) usa un estado de ocho palabras de 32 bits, bloques de 512 bits y 64 rondas por bloque. En cada ronda mezcla el estado con sumas módulo $2^{32}$, rotaciones y dos funciones booleanas (la de elección $Ch$ y la de mayoría $Maj$), y con una constante distinta por ronda. Las constantes no son arbitrarias: son las partes fraccionarias de las raíces cúbicas de los primeros 64 primos, y el estado inicial, las de las raíces cuadradas de los primeros ocho. Son los llamados «números sin nada bajo la manga» (*nothing-up-my-sleeve numbers*): constantes elegidas de modo que nadie pueda sospechar que escondían una puerta trasera. Es la misma idea que se retoma con las curvas elípticas en el capítulo 8.

El defecto está en la última línea de la receta: como $H(M) = h_k$ es el estado completo, quien conoce la huella de un mensaje puede **seguir calculando** desde ella, como si el mensaje original hubiera continuado. Esto es la **extensión de longitud** (*length extension*). Imagina que Alicia y Beto, sin saber más, autentican su mensaje con una etiqueta ingenua: $T = \text{SHA-256}(K \mathbin{+} m)$, la huella de la llave pegada al mensaje. Eva interviene:

1. Toma $m$ y $T$ (los dos viajan en claro).
2. Prueba una longitud para la llave y calcula el relleno que SHA-256 le puso a $K \mathbin{+} m$ (depende solo de la longitud total).
3. Usa $T$ como **estado inicial** del hash, procesa los datos nuevos que quiera agregar y obtiene $T'$.
4. Envía a Beto el mensaje $m \,\|\, \text{relleno} \,\|\, \text{datos nuevos}$ con la etiqueta $T'$. Beto calcula $\text{SHA-256}(K \,\|\, \ldots)$ con la llave de verdad y obtiene exactamente $T'$.

Eva nunca supo la llave. Si el mensaje original era `Paga $100 a Beto`, el falsificado es `Paga $100 a Beto`, un relleno ilegible y ` y $900 a Eva`. Con el relleno en medio, muchos formatos lo ignoran o lo toleran, y el sistema de Beto ve un pago más. No es teoría: en 2009, Duong y Rizzo falsificaron firmas de la **API** (*Application Programming Interface*, interfaz de programación) de Flickr, que usaba exactamente `hash(secreto + parámetros)`.

*Diagrama: **Extensión de longitud contra SHA-256(clave + mensaje).** Alicia envía $m$ y $T$; Eva usa $T$ como estado inicial del hash, calcula el relleno para su longitud de clave supuesta y agrega datos; Beto, con la llave verdadera, calcula la misma etiqueta $T'$ y acepta. La llave nunca estuvo expuesta.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-3))

> **Laboratorio interactivo: Extensión de longitud: agrega datos a un mensaje autenticado con `SHA-256(clave + mensaje)` sin conocer la clave, y mira por qué HMAC no cae**
>
> Alicia autentica `Paga $100 a Beto` con la etiqueta ingenua (`fa10f68b…`). Eva intenta una longitud de clave con el deslizador y escribe lo que quiere agregar (por defecto, ` y $900 a Eva`); el laboratorio calcula el relleno, retoma el SHA-256 desde la etiqueta y le pregunta a Beto si acepta. Mueve el deslizador hasta el 22, la longitud verdadera de `clave-de-alicia-y-beto`, o pulsa «Probar todas las longitudes». Después cambia a HMAC y repite: ninguna longitud funciona.
>
> La clave de Alicia y Beto es `clave-de-alicia-y-beto` (22 bytes; Eva no la conoce). Eva retoma el cálculo del SHA-256 desde la etiqueta: el estado interno final del hash es la etiqueta misma, así que puede seguir procesando datos nuevos como si el mensaje original hubiera tenido, por dentro, el relleno de SHA-256 en medio. Lo único que no conoce es la longitud de la clave, que decide cuántos bytes de relleno hay: por eso se prueba cada longitud. Con HMAC la etiqueta es el resultado de un segundo hash externo con otra clave derivada, y ese truco no sirve.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-lab-2

La defensa más corta es no hacerlo: no se autentica con $H(K \mathbin{+} m)$. Se puede usar HMAC (sección 6), una variante de SHA-2 que no entregue todo el estado (SHA-512/256 y SHA-384 truncan la salida, y el atacante no sabe el resto del estado), o una función con otra construcción, como la de la sección siguiente.

## La construcción de esponja: SHA-3

Entre 2004 y 2005 cayeron MD5 y SHA-1 (sección siguiente), y el NIST decidió no esperar a que cayera SHA-2: convocó en 2007 un concurso abierto para una función nueva con un diseño distinto. Ganó en octubre de 2012 **Keccak**, de Guido Bertoni, Joan Daemen, Michaël Peeters y Gilles Van Assche (Daemen es también uno de los autores de **AES**, *Advanced Encryption Standard*, estándar de cifrado avanzado; capítulo 3), y se estandarizó como SHA-3 en [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final) (2015).

La **esponja** (*sponge construction*) mantiene un estado grande de 1600 bits, dividido en dos partes: la **tasa** (*rate*) $r$ y la **capacidad** (*capacity*) $c$. En la fase de **absorción**, cada bloque del mensaje se combina con **XOR** (*exclusive or*, o exclusivo) **solo con la parte $r$**, y después se aplica una permutación fija de todo el estado (Keccak-$f$, 24 rondas). En la de **exprimido** (*squeezing*) se lee la parte $r$ como salida, y si hace falta más, se vuelve a aplicar la permutación.

*Diagrama: **La esponja de SHA-3.** El mensaje se mezcla con la parte exterior $r$ del estado y se aplica la permutación $f$ después de cada bloque; luego la salida se lee de $r$. La parte interior $c$ nunca se toca desde fuera, y de ahí sale la seguridad. En SHA3-256, $r = 1088$ y $c = 512$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-4))

El truco está en la capacidad: el atacante ve y controla solo $r$, nunca $c$. Aunque conozca el hash (parte de $r$), le falta $c$ para continuar el cálculo, así que **no hay extensión de longitud**. La seguridad contra colisiones es de $\min(n/2,\, c/2)$ bits: para SHA3-256, 128 (limitada por la salida), y contra preimagen, 256. Con la misma esponja se obtienen **SHAKE128** y **SHAKE256**, funciones de salida extensible (*extendable-output functions*, XOF) que dan tantos bits como se pidan, y se pueden usar para derivar claves o como generador de números pseudoaleatorios. SHA-3 no reemplaza a SHA-2, que sigue sin romperse: es un seguro con una construcción distinta, por si algún día cae.

## Las colisiones de MD5 y SHA-1 en la práctica

El 17 de agosto de 2004, en la sesión informal del congreso Crypto, Xiaoyun Wang y sus colaboradores presentaron colisiones de MD5 (de Ron Rivest, 1991; 128 bits). Se calculaban en horas con un computador de ese año, y hoy en segundos. La función que se usaba en certificados y firmas dejó de ser aceptable. Lo importante vino después: en 2007, Stevens, Lenstra y de Weger mostraron colisiones de **prefijo elegido** (*chosen-prefix*), en las que el atacante elige dos mensajes distintos de partida y la colisión agrega el resto; y en diciembre de 2008 un equipo (Sotirov, Stevens y otros) usó esa técnica para fabricar un certificado de autoridad intermedia falso, que cualquier navegador habría aceptado, porque una autoridad todavía firmaba certificados con MD5. En 2012, el *malware* Flame usó una variante nueva para falsificar un certificado de Microsoft y distribuirse como si fuera una actualización de Windows.

SHA-1 siguió el mismo camino, más despacio. En 2005 Wang, Yin y Yu bajaron la colisión teórica de $2^{80}$ a $2^{69}$; en febrero de 2017, un equipo del **CWI** (*Centrum Wiskunde & Informatica*, el instituto neerlandés de matemática e informática) y Google (Stevens, Bursztein, Karpman, Albertini y Markov) calculó la primera colisión real, **SHAttered**: dos archivos PDF distintos con el mismo SHA-1. Costó unos $2^{63}$ cálculos de SHA-1, el equivalente a 6.500 años de un procesador y 110 de una tarjeta gráfica, en paralelo. Y en 2019 y 2020 Leurent y Peyrin ([«SHA-1 is a Shambles»](https://sha-mbles.github.io/)) rebajaron una colisión de prefijo elegido a menos de unos 45.000 dólares de alquiler de tarjetas, y la usaron para falsificar una identidad en la red de confianza de **PGP** (*Pretty Good Privacy*, privacidad bastante buena). Los navegadores dejaron de aceptar certificados SHA-1 en 2017, Git agregó detección de los patrones de SHAttered y el NIST anunció en diciembre de 2022 que retirará SHA-1 antes de que termine 2030.

### Práctica (en la terminal): Comprueba tú mismo la colisión de SHAttered con dos archivos PDF públicos

Vas a bajar los dos PDF de la demostración de SHAttered (unos 420 KB cada uno), que son archivos distintos y con el mismo SHA-1, y a calcular su huella con SHA-1 y con SHA-256. No tocan nada de tu equipo: solo los lees.

```
# Windows (PowerShell)
Set-Location $HOME\cripto
curl.exe -O https://shattered.io/static/shattered-1.pdf
curl.exe -O https://shattered.io/static/shattered-2.pdf
Get-FileHash shattered-1.pdf, shattered-2.pdf -Algorithm SHA1
Get-FileHash shattered-1.pdf, shattered-2.pdf -Algorithm SHA256

# macOS
cd ~/cripto
curl -O https://shattered.io/static/shattered-1.pdf
curl -O https://shattered.io/static/shattered-2.pdf
shasum -a 1 shattered-1.pdf shattered-2.pdf
shasum -a 256 shattered-1.pdf shattered-2.pdf

# Linux
cd ~/cripto
curl -O https://shattered.io/static/shattered-1.pdf
curl -O https://shattered.io/static/shattered-2.pdf
sha1sum shattered-1.pdf shattered-2.pdf
sha256sum shattered-1.pdf shattered-2.pdf
```

**Qué observar:** con SHA-1 los dos archivos dan `38762cf7f55934b34d179ae6a4c80cadccbb7f0a` (en Windows, en mayúsculas); con SHA-256 dan huellas distintas, `2bb787a7…` y `d4488775…`. Ábrelos con un visor de PDF: son dos documentos con colores distintos. Las dos huellas SHA-1 son idénticas porque los archivos se fabricaron para colisionar con esa función; SHA-256 no tiene ese defecto, y por eso las huellas difieren.

## MAC y HMAC: integridad con clave

Un hash prueba que los datos no cambiaron **si la huella llega por un canal confiable**. Si Malorie controla el canal, cambia el mensaje y recalcula la huella: nada se rompe. Para que solo quienes comparten un secreto puedan producir la huella hace falta una clave. Un **MAC** (*Message Authentication Code*, código de autenticación de mensaje) es una función $T = \text{MAC}(K, m)$ que produce una **etiqueta** (*tag*), y que se verifica recalculándola. Su seguridad se define como **infalsificabilidad bajo ataque de mensaje elegido** (*existential unforgeability under chosen-message attack*, EUF-CMA): aunque Malorie pida las etiquetas de los mensajes que quiera, no puede producir una etiqueta válida para un mensaje nuevo.

La construcción estándar es **HMAC** (*Hash-based Message Authentication Code*, MAC basado en hash), de Bellare, Canetti y Krawczyk (1996) y [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (1997; **RFC**, *Request for Comments*, son los documentos que estandarizan Internet). Se usa con cualquier hash $H$ de bloque de $B$ bytes (64 para SHA-256), con la llave rellenada con ceros hasta $B$ bytes (si es más larga, se le aplica antes el hash):

$$
\text{HMAC}(K, m) = H\bigl((K \oplus \text{opad}) \,\|\, H((K \oplus \text{ipad}) \,\|\, m)\bigr),
$$

con $\text{ipad} = \texttt{36}$ repetido y $\text{opad} = \texttt{5c}$ repetido, dos constantes que difieren en muchos bits para que las dos llaves derivadas sean distintas.

*Diagrama: **HMAC-SHA256.** La llave se combina con $\text{ipad}$ y con $\text{opad}$ para obtener dos llaves distintas. El hash interno procesa $K \oplus \text{ipad}$ más el mensaje; el externo procesa $K \oplus \text{opad}$ más la salida del interno, y su resultado es la etiqueta. Con la llave `clave-de-alicia-y-beto` y `Paga $100 a Beto` sale `79cbcbbc…cdc6` (la etiqueta completa está en la práctica de la sección 7).* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-5))

Por qué resiste donde $H(K \mathbin{+} m)$ no: la salida de HMAC es el resultado de un **segundo** hash que mezcla una clave derivada con el interno, así que no es el estado de ninguna ejecución del hash sobre algo que Eva pueda continuar. Y está demostrado: si la función de compresión de $H$ se comporta como una función pseudoaleatoria, HMAC es un MAC seguro. Es más: HMAC siguió siendo seguro con MD5 y SHA-1 mientras sus colisiones caían, porque su seguridad no depende de la resistencia a colisiones del hash. (Hoy, de todos modos, se usa con SHA-256 o mayor.)

Hay otras construcciones: Poly1305 y GMAC (los de los **AEAD** del capítulo 4 (*Authenticated Encryption with Associated Data*, cifrado autenticado con datos asociados), que son MAC de un solo uso o con un nonce), CMAC (a partir de AES) y KMAC (a partir de SHA-3, que como no tiene extensión de longitud puede usar la forma simple con prefijo de clave). Dos precisiones de uso:

- **Compara etiquetas en tiempo constante.** Una comparación común (`==`) se detiene en el primer byte distinto, y la diferencia de tiempo le dice a Eva cuántos bytes de su etiqueta falsa fueron correctos. En Python se usa `hmac.compare_digest`; en otros lenguajes, la función equivalente de la biblioteca.
- **Un MAC no prueba quién fue.** La misma llave la tienen Alicia y Beto, así que Beto podría fabricar una etiqueta «de Alicia»: hay integridad y autenticidad entre los dos, pero no **no repudio**. Eso lo da la firma digital ([capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)). Tampoco evita la repetición: Malorie puede reenviar un mensaje y su etiqueta, y por eso los protocolos incluyen un número de secuencia dentro del mensaje autenticado.

## Derivar claves con HKDF y estirar contraseñas con Argon2

Un protocolo como Diffie-Hellman (capítulo 6) entrega **un** secreto compartido, y hacen falta varias claves: una de cifrado en cada dirección, una de MAC, un IV. Además, ese secreto es un elemento de un grupo, no una cadena de bits uniforme. **HKDF** (*HMAC-based Key Derivation Function*, función de derivación de claves basada en HMAC; Krawczyk y Eronen, [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869), 2010) resuelve las dos cosas en dos pasos. **Extraer** (*Extract*) concentra la aleatoriedad en una clave uniforme $PRK = \text{HMAC}(\text{sal}, IKM)$. **Expandir** (*Expand*) saca tantos bytes como haga falta: $T(i) = \text{HMAC}(PRK, T(i-1) \,\|\, \text{info} \,\|\, i)$, hasta $255 \times$ el tamaño del hash. El campo `info` ata cada clave a su uso (por ejemplo, `clave-de-cifrado` y `clave-de-mac`), de modo que nunca se reutiliza una clave para dos cosas. TLS 1.3 (*Transport Layer Security*, seguridad de la capa de transporte; capítulo 10) construye todo su calendario de claves con HKDF.

*Diagrama: **HKDF.** Extraer: HMAC con la sal como llave y el secreto como mensaje da una clave pseudoaleatoria uniforme. Expandir: HMAC con esa clave, el contexto y un contador produce los bloques $T(1)$, $T(2)$, $T(3)$, que se cortan en las claves necesarias.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-6))

Distinto es el caso de las contraseñas. Una contraseña tiene muy poca entropía (el capítulo de [seguridad informática](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html) mide cuántas caen con diccionario y reglas), y un hash rápido como SHA-256 deja a un atacante con una tarjeta gráfica probar miles de millones por segundo. La defensa es una función **lenta a propósito**, con una **sal** (*salt*) distinta por usuario (un valor al azar guardado junto al resultado, para que cada cuenta se ataque por separado). PBKDF2 ([RFC 8018](https://www.rfc-editor.org/rfc/rfc8018)) repite HMAC muchas veces, y bcrypt (1999) y scrypt (Percival, 2009, [RFC 7914](https://www.rfc-editor.org/rfc/rfc7914)) añaden un uso intensivo de memoria. **Argon2**, de Biryukov, Dinu y Khovratovich, ganó en 2015 la competencia de hashing de contraseñas (*Password Hashing Competition*) y se publicó como [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) en 2021. Es **dura en memoria** (*memory-hard*): obliga a usar, además de tiempo, una cantidad fija de memoria (**RAM**, *random-access memory*), y esa memoria es justo lo que encarece a las tarjetas gráficas y a los circuitos a medida. Tiene tres parámetros: memoria $m$, iteraciones $t$ y paralelismo $p$. La variante recomendada es **Argon2id**; la [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) sugiere, si hay poca memoria disponible, $t = 3$, $p = 4$ y $m = 64$ MiB, con sal de 128 bits y salida de 256 bits. Para ver el uso de contraseñas guardadas y su protección desde el lado de quien cuida un sistema, mira [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html).

HKDF no sirve para contraseñas (es rápida y no tiene costo ajustable), y Argon2 no sirve para derivar varias claves de un secreto que ya es uniforme (sería gastar memoria sin motivo). Cada una resuelve un problema distinto.

### Práctica (en la terminal): Con OpenSSL calcula el HMAC de Alicia, deriva claves con HKDF y mide Argon2id

Vas a reproducir el HMAC del capítulo, derivar dos claves distintas de un mismo secreto y comprobar cuánto cuesta una función lenta. Usa OpenSSL 3.2 o superior (el de Git for Windows, o `brew install openssl@3` en macOS; el de LibreSSL que trae macOS no tiene `kdf`; ver la nota del capítulo 3). En Windows, ejecútalo desde Git Bash, o ponle a `openssl` la ruta completa. Trabaja en `cripto`, con el `mensaje.txt` de la primera práctica:

```
openssl dgst -sha256 -hmac "clave-de-alicia-y-beto" mensaje.txt
openssl kdf -keylen 32 -kdfopt digest:SHA256 -kdfopt key:secreto-compartido -kdfopt salt:sal-publica -kdfopt info:clave-de-cifrado HKDF
openssl kdf -keylen 32 -kdfopt digest:SHA256 -kdfopt key:secreto-compartido -kdfopt salt:sal-publica -kdfopt info:clave-de-mac HKDF
```

Y ahora Argon2id con los parámetros de la [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) (64 MiB, 3 iteraciones, 4 carriles, sal de 16 bytes), cronometrado:

```
# Windows (PowerShell, con openssl en el PATH)
Measure-Command { openssl kdf -keylen 32 -kdfopt pass:contrasena -kdfopt salt:sal-0123456789ab -kdfopt iter:3 -kdfopt memcost:65536 -kdfopt lanes:4 ARGON2ID }

# macOS y Linux (o Git Bash en Windows)
time openssl kdf -keylen 32 -kdfopt pass:contrasena -kdfopt salt:sal-0123456789ab -kdfopt iter:3 -kdfopt memcost:65536 -kdfopt lanes:4 ARGON2ID
```

**Qué observar:** el primer comando imprime

```
HMAC-SHA2-256(mensaje.txt)= 79cbcbbc8fa4a0f56bf1a547953ad5dc38bf8d34bbe3748e4bd870312b6dcdc6
```

que es la cifra de la sección 6. Las dos claves de HKDF salen completamente distintas (`3A:2D:81:50:…` y `25:4C:9A:D4:…`) aunque el secreto y la sal son los mismos: solo cambia `info`. Argon2id imprime `8D:BE:DB:C8:…` y se toma de décimas de segundo a un segundo, según tu equipo, contra microsegundos de un SHA-256: ese costo es el que paga un atacante por cada contraseña que prueba. Cambia `iter` o `memcost` y mira cómo cambia el tiempo y toda la salida.

## Árboles de Merkle: Git, certificados y cadenas de bloques

Con un hash se verifica un archivo. ¿Y un conjunto de un millón de archivos, del que se quiere probar que uno pertenece sin entregar los demás? Un **árbol de Merkle** (*Merkle tree*, Ralph Merkle, 1979) resuelve eso con un hash por nivel. Cada hoja es el hash de un dato, cada nodo interno es el hash de la concatenación de sus dos hijos, y la raíz resume todo el conjunto: cambiar un dato cambia su hoja, y eso cambia todos los nodos hasta la raíz.

*Diagrama: **Un árbol de Merkle de ocho hojas.** Para probar que $D_3$ pertenece al conjunto basta con entregar los hashes hermanos $H_4$, $H_{12}$ y $H_{5678}$: quien verifica recalcula $H_3$, $H_{34}$, $H_{1234}$ y la raíz, y la compara con la que ya conoce. Con $N$ hojas, la prueba pesa $\log_2 N$ hashes.* ([ver el diagrama](https://aaramirez.github.io/criptografia/05-hash-y-mac.html#05-diagrama-7))

La prueba pesa $\log_2 N$ hashes y no $N$: con un millón de hojas, 20 hashes de 32 bytes. Hay una sutileza de diseño: para que nadie presente un nodo interno como si fuera una hoja, los hashes de hojas y de nodos se calculan con prefijos distintos (`00` y `01` en la [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) de transparencia de certificados). Los árboles de Merkle aparecen en tres lugares que se ven mucho:

- **Git** guarda los archivos, las carpetas y los *commits* identificados por su hash (SHA-1, con detección de colisiones, y SHA-256 en el formato nuevo); un *commit* contiene el hash de su carpeta raíz, que contiene los hashes de lo que hay dentro, y el del *commit* anterior. Cambiar cualquier archivo antiguo cambia el hash de todo lo que viene después. Es un grafo de Merkle más que un árbol binario.
- **La transparencia de certificados** (*Certificate Transparency*, [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) y [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162)): cada autoridad de certificación publica en registros públicos de solo agregar un árbol de Merkle de los certificados que emitió, y un navegador puede pedir una prueba de inclusión de $\log_2 N$ hashes de que el certificado de un sitio está en el registro (capítulo 9).
- **Las cadenas de bloques** (*blockchains*): el encabezado de cada bloque de Bitcoin contiene la raíz de Merkle de las transacciones del bloque, y un cliente ligero verifica que una transacción está incluida con una prueba corta. El consenso entre nodos es otro tema, en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html).

> **En la práctica.** Cuando un equipo necesita autenticar mensajes entre dos servicios que comparten una clave, o firmar un parámetro de una URL, la regla es corta: HMAC-SHA256 con una clave aleatoria de al menos 32 bytes, comparación en tiempo constante, y la clave guardada fuera del código (en un gestor de secretos o una variable de entorno, no en el repositorio). Nunca `hash(secreto + datos)`, ni un hash a secas para «firmar». Para contraseñas, Argon2id (o, si la plataforma no lo ofrece, PBKDF2 con muchas iteraciones) con una sal única por usuario, con el costo ajustado a unos cientos de milisegundos en el servidor. Y para derivar varias claves de un secreto compartido, HKDF con un `info` distinto por cada uso.

## La idea clave

Un hash da una huella corta de cualquier dato, pero su seguridad es de la mitad de los bits contra colisiones (el cumpleaños), y construcciones como Merkle-Damgård filtran su estado interno y permiten la extensión de longitud. Con una clave, el estándar es HMAC, que está demostrado y resiste donde `hash(clave + mensaje)` cae. **Para autenticar con una clave, HMAC; para contraseñas, una función lenta con sal; nunca un hash rápido a secas.** El capítulo 6 resuelve el problema que dejó pendiente todo lo anterior: cómo Alicia y Beto llegan a compartir una clave sin haberse visto jamás.

## Pruébate

### Pruébate

- **¿Por qué un hash de 128 bits solo da 64 bits de seguridad contra colisiones?**
  Respuesta: Por la paradoja del cumpleaños: con $k$ huellas hay del orden de $k^2/2$ pares, y la primera coincidencia aparece cuando $k \approx 1{,}25\sqrt{2^{128}} = 1{,}25 \cdot 2^{64}$. La colisión cuesta la raíz del tamaño del espacio de salida.
- **Si una función es resistente a colisiones, ¿es automáticamente resistente a la segunda preimagen? ¿Y al revés?**
  Respuesta: Sí en ese sentido: si pudieras hallar $m'$ para un $m$ dado, tendrías una colisión. Al revés no: hallar un par cualquiera es más fácil que hallar uno para un $m$ fijo, y por eso la colisión cae antes.
- **¿Por qué `SHA-256(clave + mensaje)` no sirve como MAC?**
  Respuesta: Porque el hash es el estado interno completo de Merkle-Damgård, y Eva puede retomar el cálculo desde la etiqueta y agregar datos, produciendo una etiqueta válida para un mensaje más largo sin conocer la clave.
- **¿Qué hace la capacidad $c$ de una esponja y por qué SHA-3 no sufre extensión de longitud?**
  Respuesta: La capacidad es la parte del estado que nunca se combina con el mensaje ni se entrega como salida. Quien conoce el hash conoce solo la parte $r$, y sin $c$ no puede continuar el cálculo.
- **¿Por qué HMAC siguió siendo seguro mientras caían MD5 y SHA-1?**
  Respuesta: Porque su seguridad depende de que la función de compresión sea pseudoaleatoria, no de que el hash resista colisiones, y las colisiones de MD5 y SHA-1 no rompían eso.
- **¿Por qué no se usa HKDF para guardar contraseñas, ni Argon2 para derivar claves de un secreto de Diffie-Hellman?**
  Respuesta: HKDF es rápida y sin costo ajustable, así que un atacante prueba miles de millones de contraseñas por segundo. Argon2 es lenta a propósito y gasta memoria: es el costo adecuado para una contraseña, y sobra para un secreto que ya es largo y uniforme.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el modelo del oráculo aleatorio (*random oracle model*) y por qué algunas demostraciones de seguridad lo usan aunque ninguna función real sea un oráculo aleatorio?
   Pista: busca «random oracle model Bellare Rogaway 1993».
2. ¿Cómo logran los puntos distinguidos de van Oorschot y Wiener repartir la búsqueda de colisiones entre muchos procesadores sin guardar una tabla gigante?
   Pista: busca «van Oorschot Wiener parallel collision search distinguished points».
3. ¿Cómo se diferencian Argon2d, Argon2i y Argon2id, y contra qué ataques de canal lateral se protege cada uno?
   Pista: busca «[RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) Argon2d Argon2i Argon2id».
4. ¿Qué es BLAKE2 o BLAKE3 y por qué son más rápidos que SHA-2 sin ser un estándar del NIST?
   Pista: busca «BLAKE3 hash tree hashing».
5. ¿Cómo funciona el modo de árbol de BLAKE3 y por qué permite calcular el hash de un archivo grande en paralelo y verificar solo un trozo?
   Pista: busca «BLAKE3 Merkle tree parallel verified streaming».

## Para saber más

### Para saber más

- [FIPS 180-4: Secure Hash Standard (SHS)](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) · la especificación de SHA-1 y SHA-2, con vectores de prueba, en inglés
- [FIPS 202: SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final) · la esponja y SHA-3, en inglés
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) · la definición de HMAC, corta y legible, en inglés
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) · la derivación de claves en dos pasos, con ejemplos, en inglés
- [RFC 9106: Argon2](https://www.rfc-editor.org/rfc/rfc9106) · la función y sus parámetros recomendados, en inglés
- [SHAttered](https://shattered.io/) · la primera colisión de SHA-1, con los dos PDF y el artículo, en inglés
- [Boneh y Shoup: A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · funciones hash, MAC y sus demostraciones, libro en línea y gratuito, en inglés
