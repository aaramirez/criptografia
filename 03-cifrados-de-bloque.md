---
titulo: "Cifrados de flujo y de bloque: ChaCha20 y AES por dentro"
curso: "Criptografía"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cifrados de flujo y de bloque: ChaCha20 y AES por dentro

*Alicia ya sabe qué significa que un cifrado sea seguro; ahora necesita uno que se pueda correr en un teléfono y que no pida una clave tan larga como el mensaje. Este capítulo abre las dos máquinas con las que casi todo Internet cifra: ChaCha20, que convierte una clave corta en un flujo de bytes y lo suma con XOR, y AES, una permutación de bloques de 16 bytes armada con rondas de sustitución y mezcla. Se ve cómo se construyen, por qué DES cayó, qué matemática sostiene a AES y por qué, aun siendo sólidos, pueden filtrar la clave por cómo se ejecutan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html.

El material de Computación está en proceso de curado: puede tener errores.

El [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html) dejó una promesa: un generador pseudoaleatorio convierte una clave corta en una libreta de un solo uso «suficientemente buena». Aquí se cumple. A la garantía de **secreto** del mensaje `Paga $100 a Beto`, que mide exactamente 16 bytes (un bloque de **AES**, *Advanced Encryption Standard*, estándar de cifrado avanzado), le damos por fin una máquina concreta que Alicia y Beto pueden ejecutar, mientras Eva escucha y Malorie, por ahora, solo mira. Todo lo de este capítulo vive entre dos personas que **ya comparten una clave**; cómo la acuerdan es asunto del [capítulo 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html), y cómo se cifran mensajes largos sin filtrar patrones, del [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html). La versión sin matemática de cifrar está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html).

Una advertencia que vale para todo el capítulo: los laboratorios implementan estas piezas para entenderlas. **En producción se usa una biblioteca revisada** (libsodium, la biblioteca `cryptography` de Python, la **API** —*application programming interface*, interfaz de programación de aplicaciones— de Web Crypto, BoringSSL), nunca código propio.

## Cifrados de flujo: un generador pseudoaleatorio y un XOR

> **Imagínalo así.** La libreta de un solo uso es un cuaderno de hojas con números al azar que Alicia y Beto copiaron antes de separarse: cada mensaje gasta una hoja, y la hoja se arranca. Un cifrado de flujo cambia el cuaderno por una **receta**: en vez de llevar mil hojas, comparten una clave corta, y cada uno, por su lado, puede escribir las hojas que hagan falta aplicando la receta. Quien no tiene la clave ve las hojas como puro azar. Quien la tiene escribe la misma hoja en el mismo momento.

Un **cifrado de flujo** (*stream cipher*) hace exactamente eso. Un **generador pseudoaleatorio** (*pseudorandom generator*, PRG; el [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html) lo define) toma una clave $K$ y un número de uso único, el **nonce** (*number used once*), y produce una cadena de bytes de la longitud que se pida, el **flujo de clave** (*keystream*). El cifrado es el **XOR** (*exclusive or*, o exclusivo: suma bit a bit sin acarreo, `⊕`) del mensaje con ese flujo:

$$
c = m \oplus G(K, \text{nonce}) \qquad\qquad m = c \oplus G(K, \text{nonce})
$$

Descifrar es la misma operación, porque $a \oplus b \oplus b = a$. La figura lo muestra con el mensaje del curso y los primeros 16 bytes del flujo de ChaCha20 con la clave y el *nonce* de la práctica de este capítulo.

*Diagrama: **Un cifrado de flujo, de punta a punta.** Arriba, Alicia: una clave de 32 bytes y un *nonce* entran al generador y sale el flujo de clave (primera fila, en azul). Su mensaje `Paga $100 a Beto` en hexadecimal (segunda fila, con cada carácter debajo) se combina con XOR byte a byte con el flujo y produce el cifrado (tercera fila). En el centro, Eva ve solo esa tercera fila. Abajo, Beto, con la misma clave y el mismo *nonce*, genera el mismo flujo, hace XOR con el cifrado y recupera el mensaje. Cada byte se lee de arriba abajo: `50 ⊕ 01 = 51`, `61 ⊕ 23 = 42`, y así.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-1))

Tres propiedades salen de esa construcción, y las tres reaparecen en los capítulos siguientes:

- **El cifrado mide lo mismo que el mensaje.** No hay relleno: 16 bytes entran, 16 salen.
- **Cada bit del mensaje se cifra por separado.** Si Malorie cambia un bit del cifrado, cambia *ese mismo* bit del mensaje descifrado. Un cifrado de flujo **no autentica**: es **maleable** (*malleable*). El [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html) convierte `$100` en `$900` sin conocer la clave, y el [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html) lo arregla con un **MAC** (*message authentication code*, código de autenticación de mensaje).
- **La pareja (clave, *nonce*) no se puede repetir.** Si dos mensajes se cifran con el mismo flujo, $c_1 \oplus c_2 = m_1 \oplus m_2$ y la clave desaparece de la cuenta. Es el error de «usar dos veces la libreta» del laboratorio del capítulo 2.

La seguridad de este diseño es, formalmente, la del [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html): si $G$ es un PRG, lo que sale es indistinguible del azar para un adversario eficiente que no conoce $K$. En la práctica nadie demuestra que ChaCha20 sea un PRG; se cree, porque nadie ha encontrado cómo distinguirlo del azar en años de intentarlo (un **supuesto de dureza** del tipo que el capítulo 2 describe).

El oficio ha pasado por malos generadores. RC4, de Ron Rivest (1987), fue durante décadas el cifrado de flujo más usado, en el protocolo **WEP** (*Wired Equivalent Privacy*, privacidad equivalente a la cableada) del Wi-Fi y en TLS (*Transport Layer Security*, el protocolo del candado). Sus sesgos estadísticos permitieron romper WEP en minutos (Fluhrer, Mantin y Shamir, 2001) y el **RFC** 7465 (*Request for Comments*, la serie de estándares de Internet; 2015) lo prohibió en TLS. La lección: el flujo debe ser tan limpio que ninguna estadística lo delate.

## ChaCha20: suma, rotación y XOR

ChaCha20 es un cifrado de flujo diseñado por Daniel J. Bernstein en 2008 como refinamiento de Salsa20 (2005). Está especificado en el [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) (2018, que reemplaza al [RFC 7539](https://www.rfc-editor.org/rfc/rfc7539) de 2015), y es uno de los cifrados de TLS 1.3, de **SSH** (*Secure Shell*, acceso remoto seguro), de WireGuard y del generador de números aleatorios de Linux. Su fuerza está en lo poco que usa: tres operaciones sobre palabras de 32 bits, ni una tabla.

- **Suma módulo $2^{32}$** (`+`): mezcla con acarreo, y el acarreo es lo que no es lineal.
- **XOR** (`⊕`): combina sin acarreo.
- **Rotación** (`≪ n`, *rotate left*): mueve los bits de una palabra en círculo para que lleguen a otras posiciones.

A esa familia (suma, rotación, XOR) se le llama **ARX** (*add-rotate-xor*). El estado de ChaCha20 son 16 palabras de 32 bits, 64 bytes, ordenadas en una matriz de 4×4: cuatro constantes fijas (las letras de «expand 32-byte k»), los 256 bits de la clave, un contador de bloque de 32 bits y un *nonce* de 96 bits.

*Diagrama: **El estado y el cuarto de ronda de ChaCha20.** A la izquierda, la matriz de 4×4 palabras: la primera fila son constantes, las dos siguientes la clave, y la última el contador (en verde, índice 12) y el *nonce*. Debajo, las dos clases de ronda: sobre las cuatro columnas y sobre las cuatro diagonales, y el ejemplo del [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439). A la derecha, el cuarto de ronda (*quarter round*) sobre cuatro palabras $a, b, c, d$: cada círculo es una operación (verde, suma; rojo, XOR; azul, rotación) y la flecha dice de qué palabra toma su otro operando.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-2))

El **cuarto de ronda** (*quarter round*) transforma cuatro palabras $(a, b, c, d)$ con doce operaciones:

```
a += b;  d ^= a;  d <<<= 16;
c += d;  b ^= c;  b <<<= 12;
a += b;  d ^= a;  d <<<= 8;
c += d;  b ^= c;  b <<<= 7;
```

El [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) da un ejemplo que se puede comprobar a mano: con `a = 11111111`, `b = 01020304`, `c = 9b8d6f43` y `d = 01234567`, el cuarto de ronda deja `a = ea2a92f4`, `b = cb1cf8ce`, `c = 4581472e` y `d = 5881c4bb`.

Una **ronda** aplica el cuarto de ronda a las cuatro columnas de la matriz; la siguiente, a las cuatro diagonales. Así, en dos rondas todas las palabras han hablado con todas. ChaCha20 hace 10 vueltas de ese par: **20 rondas**, de ahí el nombre. Al final suma el estado inicial al estado mezclado (sin esa suma sería una permutación y se podría invertir hacia atrás), y los 64 bytes resultantes son un bloque del flujo de clave. Para el bloque siguiente se incrementa el contador y se repite; con un contador de 32 bits caben $2^{32}$ bloques, unos 256 GiB, por *nonce*.

El generador es una función $f(K, \text{nonce}, i)$ que da el bloque $i$ del flujo: se puede calcular cualquier bloque sin los anteriores, y varios en paralelo.

**ChaCha20 frente a AES.** Con instrucciones de AES en el procesador (**AES-NI**, *AES New Instructions*, en x86; extensiones equivalentes en **ARM**, *Advanced RISC Machine*, la arquitectura de la mayoría de los teléfonos), AES es más rápido. En teléfonos baratos, relojes y microcontroladores sin esas instrucciones, ChaCha20 gana varias veces, y no tiene el problema de los canales laterales por tablas que se ve al final del capítulo.

> **En la práctica.** En 2014, Chrome y los servidores de Google empezaron a ofrecer ChaCha20-Poly1305 (con **Poly1305**, un código de autenticación de mensajes; [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html)) para los teléfonos Android sin aceleración de AES: el sitio elige el cifrado según lo que el cliente anuncie, y el teléfono sin hardware de AES recibe ChaCha. Hoy TLS 1.3 incluye ambos entre sus cifrados. Por eso un diseñador no «elige un cifrado» para siempre: ofrece dos, y el protocolo negocia (el [capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html) lo ve).

### Práctica (en la terminal): Cifra y descifra `Paga $100 a Beto` con AES-256-CTR y con ChaCha20 en la terminal

Vas a crear la carpeta `cripto` (la usarán los capítulos siguientes), guardar ahí el mensaje del curso, cifrarlo con dos cifrados de flujo, y comprobar que el cifrado mide lo mismo que el texto y que un bit cambiado en el cifrado cambia un bit en el descifrado. Necesitas OpenSSL 3. En Windows viene con Git for Windows (Git Bash lo tiene en el `PATH`; en PowerShell se añade la línea de abajo) o se instala con `winget install ShiningLight.OpenSSL.Light`. En macOS, el `openssl` del sistema es LibreSSL y le faltan opciones: instala `brew install openssl@3` y usa ese. En Linux sirve el de la distribución. Los comandos de OpenSSL de los capítulos siguientes dan por hecho que esto ya funciona.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\cripto | Out-Null
Set-Location $HOME\cripto
$env:Path += ";C:\Program Files\Git\mingw64\bin"

# macOS y Linux
mkdir -p ~/cripto
cd ~/cripto
```

Primero, el mensaje: tiene que ser **exactamente** `Paga $100 a Beto`, sin salto de línea al final (los editores y `echo` lo agregan, y el archivo mediría 17 bytes). Comprueba el tamaño.

```
# Windows (PowerShell)
[IO.File]::WriteAllText((Join-Path $PWD 'mensaje.txt'), 'Paga $100 a Beto')
(Get-Item mensaje.txt).Length

# macOS y Linux
printf 'Paga $100 a Beto' > mensaje.txt
wc -c mensaje.txt
```

Cifra con AES-256 en modo CTR (*counter*, contador; el [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html) lo explica y aquí se comporta como un cifrado de flujo) y con ChaCha20. Para que los resultados sean los mismos que los del libro se fijan a mano la clave (32 bytes: `00` a `1f`) y el **IV** (*initialization vector*, vector de inicialización; 16 bytes). En ChaCha20, OpenSSL toma esos 16 bytes como un contador de 4 bytes seguido del *nonce* de 12. Una clave así es solo para practicar: la de verdad sale de `openssl rand -hex 32`, y la pareja (clave, IV) no se repite jamás.

```
openssl enc -aes-256-ctr -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f -iv 00000000000000000000000000000001 -in mensaje.txt -out mensaje.ctr
openssl enc -chacha20 -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f -iv 00000000000000000000000000000001 -in mensaje.txt -out mensaje.chacha
```

Mira los tamaños y los bytes:

```
# Windows (PowerShell)
(Get-Item mensaje.ctr).Length
Format-Hex mensaje.chacha

# macOS y Linux
wc -c mensaje.ctr
xxd mensaje.chacha
```

1. Los dos archivos miden 16 bytes. El de ChaCha20 empieza por `5142de803adeb896…` (el de la figura 1) y el de AES-CTR por `a03c11cf6a9daed5…`.
2. Descifra: es el mismo comando con `-d`. Debe mostrarte `Paga $100 a Beto`.
3. Cambia un solo bit del cifrado (el menos significativo del primer byte) con Python, sin tocar nada más, y vuelve a descifrar.

```
openssl enc -d -aes-256-ctr -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f -iv 00000000000000000000000000000001 -in mensaje.ctr
python -c "d=bytearray(open('mensaje.ctr','rb').read());d[0]^=1;open('roto.ctr','wb').write(d)"
openssl enc -d -aes-256-ctr -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f -iv 00000000000000000000000000000001 -in roto.ctr
```

(En macOS y Linux, si `python` no existe, usa `python3`.)

**Qué observar:** que el cifrado mide lo mismo que el texto (16 bytes, sin relleno ni cabecera) y que con un bit cambiado en el cifrado el descifrado sale `Qaga $100 a Beto`: solo cambió un bit (`P` es `0x50` y `Q` es `0x51`) y nada avisó del cambio. Un cifrado de flujo da secreto, no integridad: `openssl enc` no detecta el cambio. El [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html) lo aprovecha y el [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html) lo cierra.

## Redes de Feistel y DES: el estándar que cayó por su clave corta

Un cifrado de flujo tiene un detalle incómodo: cada bit del mensaje solo afecta al mismo bit del cifrado. Un **cifrado de bloque** (*block cipher*) hace lo contrario: toma un bloque de $n$ bits y una clave, y produce otro bloque de $n$ bits tal que **cada bit de la salida depende de todos los bits de la entrada y de la clave**. Para cada clave es una **permutación** (*permutation*) de los $2^n$ bloques posibles, y su seguridad se expresa como una **permutación pseudoaleatoria** (*pseudorandom permutation*, PRP): sin la clave, es indistinguible de una permutación elegida al azar (el [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html) lo plantea como juego).

El problema es construirla: una tabla que dé la permutación de un bloque de 64 bits tendría $2^{64}$ entradas. La respuesta de Horst Feistel, en IBM a principios de los setenta, fue construir una permutación complicada repitiendo una operación sencilla. Una **red de Feistel** (*Feistel network*) parte el bloque en dos mitades, $L$ y $R$, y en cada **ronda** (*round*) hace:

$$
L_i = R_{i-1} \qquad\qquad R_i = L_{i-1} \oplus F(R_{i-1}, k_i)
$$

donde $k_i$ es la **subclave** (*round key*) de la ronda, derivada de la clave, y $F$ es la **función de ronda**, que puede ser cualquier cosa. La red **siempre es invertible, aunque $F$ no lo sea**. Despejando de las dos ecuaciones: $R_{i-1} = L_i$ y $L_{i-1} = R_i \oplus F(L_i, k_i)$. Para descifrar se corre la misma red con las subclaves en orden inverso.

*Diagrama: **Una ronda de Feistel y lo que fue DES.** A la izquierda, una ronda: $R_{i-1}$ baja a la función $F$ junto con la subclave $k_i$; el resultado se combina con XOR con $L_{i-1}$ y da la nueva mitad derecha; $R_{i-1}$ pasa, cruzada, a ser la nueva mitad izquierda. Abajo, la fórmula que invierte la ronda sin invertir $F$. A la derecha, la ficha de DES (bloque de 64 bits, 56 bits efectivos de clave, 16 rondas) y la historia de su ruptura: una máquina de la EFF en 1998 y la ayuda de una red voluntaria en 1999.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-3))

**DES** (*Data Encryption Standard*, estándar de cifrado de datos) es una red de Feistel de 16 rondas, publicada como estándar federal de Estados Unidos en 1977 (**FIPS** 46: *Federal Information Processing Standards*, estándares federales de procesamiento de información). Su bloque es de 64 bits y su clave de 64, de los cuales 8 son de paridad: **56 bits efectivos**, $2^{56} \approx 7{,}2 \times 10^{16}$ claves. Su función $F$ expande los 32 bits de $R$ a 48, les suma la subclave de 48 bits con XOR, los pasa por ocho **cajas S** (*S-boxes*, tablas de 6 bits de entrada y 4 de salida, la única parte no lineal) y finalmente permuta los 32 bits resultantes. Nació de Lucifer, un diseño de IBM; su clave se acortó al estandarizarlo, y las decisiones del **NIST** (*National Institute of Standards and Technology*, instituto de estándares de Estados Unidos; entonces **NBS**, *National Bureau of Standards*) y de la **NSA** (*National Security Agency*, agencia de seguridad nacional) siguen discutiéndose.

DES no cayó por un defecto de diseño, sino por su **clave corta**. En 1998, la *Electronic Frontier Foundation* (EFF) construyó **Deep Crack**, una máquina de menos de 250.000 dólares con chips hechos a la medida que probaba unos 90.000 millones de claves por segundo y encontró la de un reto público de RSA (*Rivest-Shamir-Adleman*, [capítulo 7](https://aaramirez.github.io/criptografia/07-rsa.html)) en 56 horas; en enero de 1999, junto con las computadoras voluntarias de la red distributed.net, bajó a poco más de 22 horas. La respuesta provisional fue **3DES** (cifrar tres veces con DES, que no llega a 168 bits de seguridad sino a unos 112 por un ataque de encuentro en el medio), y la definitiva, AES. Además, el bloque de 64 bits de DES y 3DES permite el ataque de cumpleaños **Sweet32** (2016) tras unos $2^{32}$ bloques cifrados, unos 32 GiB con la misma clave. El NIST retiró 3DES para cifrar a fines de 2023.

Mira cómo se arma y se deshace una red de Feistel, con un bloque de 8 bytes y una función $F$ que puedes romper a propósito.

> **Laboratorio interactivo: Una red de Feistel de juguete: arma las rondas y comprueba que se descifra con las mismas piezas en orden inverso**
>
> Parte de «Paga $10» y la clave «clave-ab» con 4 rondas: el descifrado devuelve el bloque original. Elige «R AND k» (una F que no es invertible) y comprueba que sigue descifrando bien. Cambia el orden de las subclaves a «el mismo que al cifrar» y mira cómo el descifrado falla. Baja a 1 o 2 rondas y mira en la gráfica de abajo cuántos bits cambian si alteras un bit del bloque: con pocas rondas casi ninguno; con 4 o más, cerca de la mitad. Elige «F = 0» y comprueba que se descifra pero que no hay difusión.
>
> La red es de juguete: bloque de 64 bits en dos mitades de 32, subclaves tomadas de la clave rotándola y una función F inventada. Sirve para ver la estructura de DES, no para proteger nada. Las filas verdes del descifrado son las mismas mitades que aparecieron al cifrar, en orden inverso y con L y R intercambiadas.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-lab-1

## Redes de sustitución y permutación

DES quedó chico, y el concurso que lo reemplazó (el del NIST, de 1997 a 2000) eligió una familia distinta. Una **red de sustitución y permutación** (*substitution-permutation network*, SPN) no deja la mitad del bloque quieta en cada ronda: toca todo el bloque. Cada ronda tiene tres capas:

1. **Mezcla de clave:** XOR del estado con la subclave de la ronda.
2. **Sustitución:** el estado se reparte en trozos pequeños y cada uno se reemplaza con una **caja S** (*S-box*), una tabla no lineal que debe ser **biyectiva** (para que se pueda descifrar).
3. **Permutación (o mezcla lineal):** los bits o bytes se reordenan y combinan para que cada caja S de la ronda siguiente reciba salidas de varias cajas anteriores.

Shannon, en su artículo de 1949, ya había pedido dos cosas de un buen cifrado, y las dos capas se corresponden con ellas. La **confusión** (*confusion*) esconde la relación entre la clave y el cifrado: la hace la caja S, con una función no lineal. La **difusión** (*diffusion*) reparte la influencia de cada bit de entrada por toda la salida: la hace la permutación. Ninguna de las dos sirve sola. Sin difusión, cada trozo del bloque se cifra por separado; sin confusión, todo es una función lineal que se resuelve como un sistema de ecuaciones (el [capítulo 1](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html) presentó las dos ideas).

*Diagrama: **Una red de sustitución y permutación de 16 bits, tres rondas (juguete).** De arriba abajo, cada ronda hace XOR con una subclave, pasa los 16 bits por cuatro cajas S de 4 bits (S1 a S4) y reordena los bits con una permutación. El primer bit de entrada está cambiado (rojo) y se sigue su influencia: en la primera ronda alcanza a una sola caja S; después de la permutación, sus cuatro salidas se reparten entre las cuatro cajas de la segunda ronda; desde la tercera ronda, todo el bloque puede haber cambiado. A la derecha, qué hace cada capa y cómo se compara con una red de Feistel.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-4))

Las dos familias repiten pocas operaciones simples muchas veces: el diseñador no demuestra que el conjunto sea seguro, sino que cada ronda aporta mezcla y que suficientes rondas la acumulan hasta que ningún ataque conocido llega.

|  | Feistel (DES) | Sustitución y permutación (AES) |
|---|---|---|
| Qué toca por ronda | media pieza, la otra pasa | toda la pieza |
| ¿$F$ o las capas deben ser invertibles? | $F$ no | todas las capas sí |
| Descifrar | misma red, subclaves al revés | capas inversas, en orden contrario |
| Difusión | lenta: se necesitan varias rondas | rápida: en AES, completa en dos |

## AES por dentro: `SubBytes`, `ShiftRows`, `MixColumns` y `AddRoundKey`

**AES**, el estándar FIPS 197 del NIST, es **Rijndael**, el diseño de los belgas Joan Daemen y Vincent Rijmen, ganador del concurso abierto del NIST (cinco finalistas: MARS, RC6, Rijndael, Serpent y Twofish). Se publicó como FIPS 197 en noviembre de 2001. Rijndael admitía bloques de varios tamaños; AES lo fija en **128 bits (16 bytes)** y admite claves de 128, 192 o 256 bits, con 10, 12 o 14 rondas. Es una red de sustitución y permutación que trabaja con **bytes**.

El bloque de 16 bytes se coloca en una matriz de 4×4 llamada **estado** (*state*), **por columnas**: el byte 0 es la esquina superior izquierda, el byte 1 está justo debajo, y el 4 es la primera fila de la segunda columna. Una ronda aplica cuatro operaciones:

- **`SubBytes`**: cada byte se reemplaza con su valor en la caja S de AES, una tabla fija de 256 entradas. Es la única parte no lineal. Por ejemplo, `53` pasa a `ed`.
- **`ShiftRows`**: la fila 0 no se mueve; la 1 rota un byte a la izquierda, la 2 dos y la 3 tres. Así, los cuatro bytes de cada columna de salida vienen de cuatro columnas distintas.
- **`MixColumns`**: cada columna (4 bytes) se multiplica por una matriz fija, y la cuenta se hace en un campo finito (la próxima sección). Cada byte de salida depende de los cuatro de entrada. Por ejemplo, la columna `db 13 53 45` pasa a `8e 4d a1 bc`.
- **`AddRoundKey`**: XOR del estado con la subclave de 16 bytes de la ronda.

Antes de la primera ronda hay un `AddRoundKey` con la clave original, y la **última ronda no tiene `MixColumns`** (ahí no suma seguridad: lo único que haría es dar al atacante una capa más fácil de deshacer). Las subclaves salen de la **expansión de clave** (*key schedule*), que desdobla la clave en 11, 13 o 15 subclaves de 16 bytes con la misma caja S, rotaciones y XOR. La clave del ejemplo de la guía del FIPS, `2b7e151628aed2a6abf7158809cf4f3c`, produce como segunda subclave `a0fafe1788542cb123a339392a6c7605`.

*Diagrama: **Una ronda de AES.** Cuatro paneles con el estado de 4×4 bytes: `SubBytes` (cada byte por la caja S; el ejemplo `53 → ed`), `ShiftRows` (las filas giran 0, 1, 2 y 3 bytes), `MixColumns` (una matriz fija sobre cada columna; el ejemplo `db 13 53 45 → 8e 4d a1 bc`) y `AddRoundKey` (XOR con la subclave). Abajo, el cifrado completo de AES-128: un `AddRoundKey` inicial, nueve rondas completas y una décima sin `MixColumns`, y la tabla de tamaños de clave y rondas.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-5))

Cada operación es invertible, así que AES se descifra aplicando las inversas en orden contrario (`InvSubBytes`, `InvShiftRows`, `InvMixColumns`). Y la mezcla es rápida: después de **dos rondas**, cada byte de salida depende de los 16 bytes de entrada. `ShiftRows` reparte los bytes entre columnas y `MixColumns` los combina dentro de cada columna.

El laboratorio calcula AES-128 de verdad, con el mensaje del curso `Paga $100 a Beto` y la clave de 16 caracteres `clave-de-alicia-` (los 16 bytes de las letras tal cual, en **ASCII**: *American Standard Code for Information Interchange*, código estándar estadounidense para intercambio de información). Con ellas el cifrado de ese bloque es `12575f99451abbf886fd0551f5d991c6`.

> **Laboratorio interactivo: AES ronda por ronda: cambia un bit del texto o de la clave y mira el efecto avalancha extenderse por el estado de 4×4**
>
> Deja el valor inicial: el bit 3 del byte 6 es justo el que separa `1` (0x31) de `9` (0x39). Avanza con «Paso» y mira cómo el cambio es de un solo bit hasta `SubBytes`, que cambia un byte entero, y `MixColumns`, que lo reparte por la columna. En la gráfica de abajo, después de la ronda 2 ya cambian unos 53 de 128 bits, y desde entonces oscilan alrededor de 64, la mitad: el **efecto avalancha** (*avalanche effect*). Cambia a «En la clave» y comprueba que el efecto es igual de fuerte.
>
> El AES de este laboratorio está escrito a mano y se comprueba solo contra el vector del apéndice C.1 del FIPS 197 (clave `000102…0f`, texto `00112233…ff`, cifrado `69c4e0d86a7b0430d8cdb78070b4c55a`). Los bytes se ven por columnas, como en el estándar: el byte 0 es la esquina superior izquierda y el byte 1 está debajo. Es para entender; en producción se usa una biblioteca revisada.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-lab-2

Con el cambio por defecto, los bits distintos de 128 tras cada ronda son 1, 17, 53, 70, 76, 57, 52, 65, 62, 75 y 62: de un bit a casi la mitad en dos rondas, y a partir de ahí, ruido. Un cifrado de bloque **debe** comportarse así: si cambiar un bit de la entrada cambiara pocos bits de la salida, un atacante podría ir recuperando la clave de a trocitos.

## El campo finito GF(2⁸) que sostiene a AES

`MixColumns` y la caja S necesitan multiplicar bytes con una propiedad que la multiplicación de enteros módulo 256 no tiene: que **todo byte distinto de cero tenga un inverso** (para poder deshacer la mezcla y para construir la caja S). Eso lo da un **campo finito** (*finite field*) de 256 elementos, $\mathrm{GF}(2^8)$ (*Galois field*, por Évariste Galois). Para los cuerpos y los anillos en general, mira [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html); aquí solo se usa lo que AES necesita.

Un byte $b_7 b_6 \dots b_0$ es el **polinomio** $b_7 x^7 + b_6 x^6 + \dots + b_1 x + b_0$ con coeficientes 0 o 1. Por ejemplo `57` es `0101 0111`, o sea $x^6 + x^4 + x^2 + x + 1$.

- **Sumar** es sumar los polinomios con coeficientes módulo 2, es decir, **XOR**: `57 ⊕ 83 = d4`. Sin acarreo, y la resta es la misma operación.
- **Multiplicar** es multiplicar los polinomios y **reducir módulo** el polinomio irreducible de AES, $m(x) = x^8 + x^4 + x^3 + x + 1$ (`0x11b`). Irreducible quiere decir que no se factoriza, y por eso todo elemento distinto de cero tiene inverso.

*Diagrama: **El campo GF(2⁸).** Arriba a la izquierda, un byte como polinomio (`57` = $x^6 + x^4 + x^2 + x + 1$) y la suma como XOR. Debajo, la cadena de multiplicaciones por $x$ desde `57`: `57`, `ae`, `47`, `8e`, `07`, con los bytes en binario, y el ejemplo `57 · 13 = fe`. A la derecha, de dónde sale la caja S (inverso del byte y una transformación afín) y la matriz de `MixColumns` aplicada a la columna `db 13 53 45`.* ([ver el diagrama](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html#03-diagrama-6))

Multiplicar por $x$ es la operación básica, y se llama **`xtime`**: se desplaza el byte un bit a la izquierda y, **si se salió un 1** por el extremo, se hace XOR con `1b` (los bits bajos de $m(x)$). Con `57`: `57 → ae` (sin 1 que salga) `→ 47` (`ae` desplazado es `15c`, y `15c ⊕ 11b = 47`) `→ 8e → 07`. Cualquier otra multiplicación se arma sumando potencias: como `13` $= x^4 + x + 1$, `57 · 13` $=$ `57 · x⁴` $\oplus$ `57 · x` $\oplus$ `57` $=$ `07 ⊕ ae ⊕ 57` $=$ `fe`, el ejemplo del FIPS 197.

`MixColumns` multiplica cada columna $(a_0, a_1, a_2, a_3)$ por una matriz circulante con las constantes 2, 3, 1 y 1, y usa esas multiplicaciones y sumas del campo. Por ejemplo, el primer byte de salida de `db 13 53 45` es `2·db ⊕ 3·13 ⊕ 53 ⊕ 45 = 8e`. Los coeficientes son tan pequeños a propósito: multiplicar por 2 es un `xtime`, por 3 un `xtime` y un XOR, y por 1 nada. La matriz se escogió para que la mezcla sea **óptima** en un sentido preciso: cualquier cambio en $k$ bytes de entrada de una columna cambia al menos $5 - k$ bytes de salida.

La caja S es el **inverso multiplicativo** del byte en este campo (con el `00` enviado a sí mismo), seguido de una transformación afín. La inversa es una función muy poco lineal: la probabilidad diferencial más alta de la caja S de AES es $4/256 = 2^{-6}$, y su mayor sesgo lineal $2^{-4}$. La transformación afín (suma de la constante `63`) evita que la caja S tenga puntos fijos, de modo que $S(x) \neq x$ y $S(x) \neq \bar{x}$. El inverso de `53` es `ca` (comprueba que `53 · ca = 01`), y su imagen por la caja S es `ed`.

## Criptoanálisis diferencial y lineal a grandes rasgos

Un diseñador no puede demostrar que un cifrado de bloque sea seguro; lo que hace es **conocer los ataques generales y mostrar que el diseño los esquiva con margen**. Los dos ataques generales de la criptografía de bloque se descubrieron en la academia en la década de 1990 y cambiaron cómo se diseña.

**El criptoanálisis diferencial** (*differential cryptanalysis*, Eli Biham y Adi Shamir, publicado a comienzos de los noventa) mira **pares** de textos con una diferencia conocida $\Delta P = P \oplus P'$ y estudia cuánto vale $\Delta C$ en los cifrados. En una caja S, ciertas diferencias de entrada producen ciertas diferencias de salida con probabilidad más alta que la uniforme. Encadenando esas «trayectorias» por varias rondas, el atacante arma una diferencia que se mantiene con una probabilidad $p$, junta unos $1/p$ pares y descubre la subclave de la última ronda. Contra DES completo hacen falta unos $2^{47}$ textos elegidos: mejor que $2^{56}$, pero poco práctico. Las cajas S de DES, diseñadas quince años antes, ya resistían ese ataque mejor de lo que cabría por azar; luego se supo que el equipo de IBM lo conocía y lo había tenido en cuenta.

**El criptoanálisis lineal** (*linear cryptanalysis*, Mitsuru Matsui, 1993) busca **aproximaciones lineales**: una relación entre unos pocos bits del texto, del cifrado y de la clave que se cumple con probabilidad $\tfrac12 + \varepsilon$ en lugar de $\tfrac12$. Con unos $1/\varepsilon^2$ pares conocidos, el sesgo $\varepsilon$ aparece. Matsui lo aplicó a DES: unos $2^{43}$ pares de texto conocido bastan para recuperar la clave, y lo demostró en la práctica con un ataque real en 1994.

Rijndael se diseñó contra ambos desde el principio, con la **estrategia de la ruta ancha** (*wide trail strategy*): `ShiftRows` y `MixColumns` garantizan que en cualquier cuatro rondas consecutivas haya al menos 25 cajas S «activas» (cajas S por las que pasa la trayectoria de la diferencia o de la aproximación). Con una probabilidad diferencial máxima de $2^{-6}$ por caja S activa, una trayectoria de cuatro rondas tiene probabilidad como mucho $2^{-150}$: no hay datos suficientes en el universo. Con 10 rondas en AES-128 hay un margen amplio.

Qué se sabe hoy: el mejor ataque publicado a AES completo de clave (los de tipo **biclique**, de 2011) mejora la búsqueda exhaustiva por un factor de apenas cuatro, de $2^{128}$ a $2^{126,1}$ operaciones. Es una curiosidad teórica: no hace práctico romper AES. Los que rompen AES en la vida real no tocan las matemáticas: atacan cómo se implementa, que es el último tema.

## Ataques de canal lateral: tiempo, caché y consumo

Todo lo anterior supone que el atacante ve entradas y salidas. Pero un cifrado corre en un procesador real, que gasta tiempo, calienta, consume corriente y deja huellas en la memoria. Un **ataque de canal lateral** (*side-channel attack*) mide algo de esa ejecución en vez de atacar el algoritmo. Por eso hay cifrados «seguros en papel» que caen contra una implementación concreta.

- **Tiempo** (*timing*). Si la operación tarda distinto según la clave o según el dato, medir la duración filtra información. Paul Kocher lo mostró en 1996 con Diffie-Hellman y RSA; también sirve contra una comparación de MAC que se detiene en el primer byte distinto, como se verá en el [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html).
- **Caché** (*cache*). Una implementación de AES con tablas (la caja S en una tabla de 256 bytes, o tablas de 1 KiB que juntan `SubBytes` y `MixColumns`) consulta posiciones que dependen de la clave XOR el texto. Si esa tabla comparte la caché del procesador con otro programa, el otro programa puede deducir **qué líneas** de la tabla se usaron, y con ellas, bits de la clave. Daniel Bernstein lo demostró en 2005 midiendo tiempos de AES contra un servidor, y Osvik, Shamir y Tromer, en 2006, lo refinaron con ataques de caché que recuperan una clave con muy pocas muestras. La jerarquía de memoria detrás de esto está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html).
- **Consumo** (*power analysis*). En un chip de tarjeta o de dispositivo, la corriente que consume cada operación depende de los bits que se manipulan. Kocher, Jaffe y Jun (1999) mostraron que con muchas trazas de consumo se recupera la clave de un cifrado de bloque como DES en hardware desprotegido.

Las defensas no cambian el algoritmo, cambian cómo se ejecuta:

1. **Tiempo constante** (*constant time*): ni los ciclos, ni las ramas, ni los accesos a memoria dependen de datos secretos.
2. **Instrucciones dedicadas**, como AES-NI, que hacen una ronda de AES en hardware, sin tablas y en tiempo fijo.
3. **Implementaciones sin tablas** (cortes de bits, *bitslicing*), o un diseño que de entrada no las necesite: ChaCha20 usa solo ARX y no tiene este problema de origen.
4. **Enmascaramiento** (*masking*) y otras contramedidas físicas en el hardware que debe resistir mediciones.

Por eso no se escribe criptografía propia: la diferencia entre una implementación correcta y una que filtra es invisible en las pruebas ordinarias.

## La idea clave

**Confusión y difusión en rondas repetidas.** Un cifrado de flujo (ChaCha20) convierte una clave corta en un flujo de bytes que se suma con XOR al mensaje, y exige que la pareja (clave, *nonce*) no se repita. Un cifrado de bloque (AES) es una permutación de 128 bits que se construye repitiendo 10, 12 o 14 veces una ronda sencilla: una caja S que da **confusión** y una mezcla que da **difusión**, de modo que cada bit de salida depende de todos los de entrada y de la clave (el **efecto avalancha**). DES cayó por su clave de 56 bits, no por su diseño, y AES resiste el criptoanálisis diferencial y lineal con un margen enorme. Lo que sí rompe un cifrado sólido es su implementación (tiempo, caché, consumo) y su uso (repetir el *nonce*, no autenticar): los dos temas del [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html).

## Pruébate

### Pruébate

- **¿Por qué un cifrado de flujo no puede usar nunca la misma pareja (clave, *nonce*) para dos mensajes?**
  Respuesta: Porque el flujo de clave sería el mismo y $c_1 \oplus c_2 = m_1 \oplus m_2$: el XOR de los cifrados es el XOR de los mensajes y la clave desaparece de la ecuación. Con texto en español, y suponiendo parte de un mensaje, el resto se recupera.
- **ChaCha20 hace 20 rondas y cada ronda son 4 cuartos de ronda. ¿Cuántos cuartos de ronda calcula para cifrar 1.000 bytes?**
  Respuesta: Un bloque de flujo son 64 bytes, así que 1.000 bytes necesitan $\lceil 1000/64 \rceil = 16$ bloques, y cada uno son $20 \times 4 = 80$ cuartos de ronda: $16 \times 80 = 1.280$.
- **En una red de Feistel, ¿hace falta que $F$ sea invertible para poder descifrar?**
  Respuesta: No. Se descifra con la misma red y las subclaves en orden inverso, porque $L_{i-1} = R_i \oplus F(L_i, k_i)$ solo calcula $F$ hacia adelante.
- **¿Cuánto tarda, en promedio, recorrer la mitad del espacio de claves de DES a 90.000 millones de claves por segundo?**
  Respuesta: $2^{55}/(9 \times 10^{10}) \approx 4 \times 10^5$ segundos, unos 4,6 días. Una clave afortunada puede caer antes: Deep Crack tardó 56 horas.
- **Calcula `xtime(0x80)` en GF(2⁸).**
  Respuesta: `0x80` desplazado un bit a la izquierda es `0x100`; salió un 1, así que se hace XOR con `0x11b` y da `0x1b`.
- **Si el cifrado de AES-128 cambia en unos 64 bits al cambiar un bit del texto, ¿es una falla?**
  Respuesta: No: es lo que se busca, el efecto avalancha. Una diferencia mucho menor (o mucho mayor y sistemática) sería la falla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un ataque biclique y por qué mejora solo en un factor de cuatro la búsqueda exhaustiva contra AES?
   Pista: busca «biclique cryptanalysis of the full AES Bogdanov Khovratovich Rijmen».
2. ¿Qué dice el teorema de Luby y Rackoff sobre las redes de Feistel?
   Pista: busca «Luby-Rackoff theorem four rounds Feistel pseudorandom permutation».
3. ¿Cómo se ejecuta el ataque de encuentro en el medio (*meet-in-the-middle*) contra el doble DES, con una tabla de $2^{56}$ entradas, y por qué 3DES queda en unos 112 bits?
   Pista: busca «meet in the middle attack double DES».
4. ¿Cómo funcionan las instrucciones `AESENC` y `AESENCLAST` de AES-NI?
   Pista: busca «Intel AES-NI white paper Gueron».
5. En un ataque de caché contra AES con tablas, ¿por qué una línea de caché revela solo unos pocos bits de la clave y cómo se reúnen muchas mediciones?
   Pista: busca «Osvik Shamir Tromer cache attacks AES Prime+Probe».
6. ¿Qué es el *bitslicing* y cómo permite calcular AES sin tablas?
   Pista: busca «bitsliced AES constant time implementation».

## Para saber más

### Para saber más

- [NIST: FIPS 197, el estándar AES](https://doi.org/10.6028/NIST.FIPS.197-upd1) · la especificación, con el ejemplo completo del apéndice B y los vectores del C, en inglés
- [RFC 8439: ChaCha20 y Poly1305 para protocolos de la IETF](https://www.rfc-editor.org/rfc/rfc8439) · con el cuarto de ronda y los vectores de prueba, en inglés
- [Daemen y Rijmen: The Design of Rijndael](https://link.springer.com/book/10.1007/978-3-662-60769-5) · el libro de los autores, con la estrategia de la ruta ancha, en inglés
- [Boneh y Shoup: A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · el capítulo de cifrados de bloque, gratis en línea, en inglés
- [Heys: «A Tutorial on Linear and Differential Cryptanalysis»](https://www.engr.mun.ca/~howard/PAPERS/ldc_tutorial.pdf) · el ataque sobre una SPN de juguete, paso a paso, en inglés
- [Bernstein: «Cache-timing attacks on AES» (2005)](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf) · el ataque de caché original, en inglés
- [Cryptopals: conjunto 1](https://cryptopals.com/sets/1) · retos de cifrado; el reto 7 descifra un archivo con AES-128-ECB, en inglés
