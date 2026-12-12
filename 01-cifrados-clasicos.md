---
titulo: "Cifrados clásicos y por qué fallan"
curso: "Criptografía"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cifrados clásicos y por qué fallan

*Alicia quiere mandarle un mensaje a Beto sin que Eva lo lea y sin que Malorie lo cambie. Durante dos mil años la respuesta fue esconder las letras con trucos cada vez más ingeniosos: correr el alfabeto, mezclarlo, usar varios alfabetos a la vez, construir una máquina de rotores. Cada uno cayó, y cada caída enseñó una regla que todavía gobierna la criptografía: las propiedades del idioma sobreviven al cifrado, un truco más complicado no es más seguro y la seguridad no puede depender de que el atacante ignore el método. Este capítulo presenta a los cuatro personajes que recorren el curso, rompe con tus propias manos un cifrado de sustitución y uno de Vigenère, y termina con lo que debe exigirle un cifrado moderno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Alicia, Beto, Eva y Malorie: los personajes y lo que quiere cada uno

La **criptografía** (*cryptography*, del griego «escritura oculta») es la ciencia de comunicarse y de probar cosas aunque alguien hostil controle el medio por el que viaja el mensaje. Todo el curso gira alrededor de un mensaje y cuatro personajes. Son los papeles clásicos de la disciplina y no tienen apellido ni vida privada: quien aparezca con un nombre distinto en otro texto, es el mismo papel.

- **Alicia** (*Alice*) quiere mandar un mensaje. En el capítulo 11 será la **probadora**, la que demuestra que sabe algo.
- **Beto** (*Bob*) lo recibe. En el capítulo 11 es el **verificador**.
- **Eva** (*Eve*, de *eavesdropper*, «escucha a escondidas») es la atacante **pasiva**: ve todo lo que viaja por el canal y no cambia nada.
- **Malorie** (*Mallory*, de *malicious*, «maliciosa») es la atacante **activa**: intercepta, altera, inyecta mensajes nuevos, repite mensajes viejos o se hace pasar por otra persona.

Fuera de ellos no hay más personajes con nombre: «la autoridad de certificación», «el servidor», «el navegador». El mensaje que Alicia le quiere mandar a Beto en los capítulos 1 y 2 es siempre el mismo:

```
EL ENCUENTRO ES EL MARTES A LAS NUEVE EN MIRADOR
```

Mirador es un barrio de Ciudad Ejemplo, la ciudad ficticia de otros cursos. Se usa el alfabeto de 26 letras de la A a la Z, sin Ñ ni tildes, como hacían los cifradores clásicos.

> **Imagínalo así.** Piensa en el correo de papel. Alicia mete su carta en un sobre y se la da al cartero; Beto la recibe al otro lado. El cartero y todos los que tocan el sobre en el camino son el **canal** (*channel*): no son de fiar. Eva es quien abre el sobre al vapor, lee y lo vuelve a cerrar sin que nadie note nada. Malorie es quien, además, cambia la fecha de la carta, la sustituye por otra o manda una carta nueva firmada como Alicia. Cifrar es mandar la carta en un idioma que solo Alicia y Beto entienden, porque comparten un secreto que el cartero nunca vio.

Ese secreto compartido tiene nombre. Con la terminología de siempre:

- el **texto claro** (*plaintext*) $m$ es el mensaje original;
- la **clave** (*key*) $k$ es el secreto compartido;
- el **cifrado** (*encryption*) $\mathrm{Enc}$ transforma el texto claro en un **texto cifrado** (*ciphertext*) $c = \mathrm{Enc}_k(m)$;
- el **descifrado** (*decryption*) $\mathrm{Dec}$ lo deshace con la misma clave.

**Definición 1.1** (esquema de cifrado simétrico). Un **esquema de cifrado simétrico** (*symmetric encryption scheme*) es una terna de algoritmos $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$: $\mathrm{Gen}$ elige una clave $k$, y se exige **corrección** (*correctness*): para todo mensaje $m$ y toda clave $k$,

$$
\mathrm{Dec}_k\bigl(\mathrm{Enc}_k(m)\bigr) = m .
$$

Se llama **simétrico** porque Alicia y Beto usan la misma clave. Los esquemas de clave pública, donde las claves son distintas, empiezan en el [capítulo 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html).

*Diagrama: **Los cuatro personajes y el canal.** Arriba, Alicia (azul) cifra el mensaje con la clave $k$ y manda el texto cifrado por un canal abierto, dibujado con borde punteado; Beto (verde) lo descifra con la misma clave. La clave viaja aparte, de antemano, por un camino secreto: ese problema, cómo acordarla sin verse, es el del capítulo 6. Debajo del canal, Eva (rojo, borde sólido) solo copia; Malorie (rojo, borde punteado grueso) puede cambiar lo que pasa. Abajo, las tres garantías que se le irán agregando al mensaje: confidencialidad, integridad y autenticidad.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-1))

¿Qué quiere cada uno? Alicia y Beto quieren tres cosas, que se parecen a las de la tríada de la seguridad informática (véase [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/01-que-es-la-seguridad.html)), pero aquí se definen para un mensaje:

- **confidencialidad** (*confidentiality*): que Eva no pueda leer $m$;
- **integridad** (*integrity*): que Malorie no pueda cambiar $m$ sin que Beto lo note;
- **autenticidad** (*authenticity*): que Beto sepa que el mensaje viene de Alicia y no de otra persona.

Los cifrados clásicos solo persiguen la primera, y como se verá fallan hasta en ella. Las otras dos tardan en llegar: la integridad y la autenticidad con clave compartida, en el [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html), y con firmas, en el [capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html). Eva y Malorie se distinguen por lo que pueden hacer: Eva es el modelo del **ataque pasivo** (*passive attack*) y Malorie, del **ataque activo** (*active attack*). Un cifrado que resiste a Eva y cae ante Malorie es un cifrado a medias, y el capítulo 4 enseñará un ejemplo.

## Sustitución: César y el cifrado monoalfabético

El cifrado más antiguo que se conserva con nombre es el de **César** (*Caesar cipher*): según Suetonio, Julio César cambiaba cada letra de sus mensajes militares por la que está tres lugares más adelante en el alfabeto, de modo que A pasa a ser D, B pasa a ser E, y al final del alfabeto se vuelve a empezar. Con $k = 3$, el mensaje de Alicia queda así:

```
EL ENCUENTRO ES EL MARTES A LAS NUEVE EN MIRADOR
HO HQFXHQWUR HV HO PDUWHV D ODV QXHYH HQ PLUDGRU
```

Si numeramos las letras de 0 (A) a 25 (Z), cifrar es sumar $k$ «en círculo» y descifrar es restar $k$. La suma en círculo es la aritmética modular que ya conoces de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html):

$$
c_i = (m_i + k) \bmod 26 , \qquad m_i = (c_i - k) \bmod 26 .
$$

> **Imagínalo así.** Es una tira de papel con el alfabeto, puesta sobre otra tira idéntica y corrida tres lugares. Para cifrar, buscas la letra en la tira de arriba y lees la de abajo; para descifrar, haces el camino contrario. El «secreto» es cuánto corriste la tira.

*Diagrama: **César con desplazamiento 3.** Dos tiras: arriba el alfabeto claro y abajo el cifrado, corrido tres lugares; la E y la L se resaltan para seguir cómo se convierten en H y O. Debajo, el mensaje de Alicia antes y después. Abajo, tres cajas comparan el espacio de claves: César tiene 25, una sustitución cualquiera tiene $26! \approx 4{,}03 \times 10^{26}$ (unas $2^{88}$), y aun así cae.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-2))

César tiene un defecto evidente: solo hay **25 claves útiles** (el desplazamiento 0 no cifra), de modo que Eva las prueba todas en un minuto y se queda con la que da un texto con sentido. Es una **búsqueda exhaustiva** (*brute-force search*) sobre el **espacio de claves** (*key space*). El remedio parece obvio: en lugar de correr el alfabeto, **mezclarlo**. Una **sustitución monoalfabética** (*monoalphabetic substitution*) usa cualquier permutación de las 26 letras como clave: por ejemplo, la A pasa a ser Q, la B pasa a ser V, la C pasa a ser O, y así hasta completar el alfabeto sin repetir ninguna letra.

El número de claves explota: es el de permutaciones de 26 letras, $26! \approx 4{,}03 \times 10^{26}$, unas $2^{88}$. Para ponerlo en perspectiva, un computador que probara mil millones de claves por segundo tardaría unos 12.800 millones de años en recorrerlas todas. A simple vista parece invulnerable, y durante siglos, en Europa, lo fue en la práctica. La próxima sección explica por qué ese número engaña.

## Análisis de frecuencias: Al-Kindi en el siglo IX

En el siglo IX, el filósofo y polímata Abu Yusuf Yaqub ibn Ishaq al-Kindi, que trabajaba en Bagdad, escribió el «Manuscrito sobre el descifrado de mensajes criptográficos», la descripción más antigua conservada del **análisis de frecuencias** (*frequency analysis*). La idea cabe en una frase: en un cifrado de sustitución, cada letra clara siempre se cifra igual, así que **la frecuencia de cada letra sobrevive** aunque cambie de aspecto. Si en español la E es la letra más frecuente (cerca del 13,7 % de un texto) y en el texto cifrado la que más se repite es la F, es casi seguro que la F es una E.

> **Imagínalo así.** Es lo que haces cuando resuelves un crucigrama o juegas al ahorcado: no pruebas las letras al azar, empiezas por la E y la A, que aparecen más. Un texto cifrado con sustitución es un ahorcado en el que ya sabes cuántas veces aparece cada letra. Quien conoce el idioma tiene una ventaja que ninguna cantidad de claves posibles le quita.

*Diagrama: **La forma de la gráfica sobrevive.** Arriba, la frecuencia aproximada de cada letra en español; abajo, la de cada letra del texto cifrado de la carta de Alicia (617 letras). Las barras rojas son los picos del cifrado: F, Q y W (aquí M empata con W, y el resto del trabajo lo hacen las palabras cortas). Las flechas punteadas unen cada pico con la letra clara que probablemente es: E, A y O.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-3))

El ataque no se queda en una letra. Con tres ayudas el texto se desarma:

1. **Las letras más frecuentes**: en español, E, A, O, S, R, N, I, D, L, C, T, U.
2. **Las palabras cortas**: una palabra de una letra es casi siempre «Y» o «A»; las de dos letras, «DE», «LA», «EL», «EN», «QUE» entre las de tres.
3. **Los patrones**: dos letras iguales seguidas casi siempre son «LL», «RR», «CC» o «EE»; las terminaciones «-CION», «-ADO», «-MENTE» dejan huellas largas.

Cada acierto fija letras que desbloquean palabras, y las palabras fijan más letras. Una sustitución con 617 letras no resistía una tarde de trabajo a mano, y hoy un programa la rompe en menos de un segundo.

> **Laboratorio interactivo: Rompe un mensaje cifrado con sustitución: el histograma de frecuencias se ajusta mientras cambias letras**
>
> Pulsa «Sugerir por frecuencias»: el laboratorio asigna la letra cifrada más frecuente a la E, la siguiente a la A, y así. Mira cuántas letras acierta (casi siempre E y A, y pocas más). Luego corrige a mano en las 26 casillas, mirando las palabras de una y dos letras del texto. Las barras verdes de abajo se acercan a las rayas rojas del español a medida que aciertas. Usa «Una pista» si te atascas y «Borrar todo» para empezar de nuevo.
>
> El texto cifrado es una carta de Alicia a Beto de 617 letras, cifrada con una sustitución monoalfabética de clave fija (no es la clave de César). Las frecuencias del español son aproximadas (de un corpus general, sin Ñ ni tildes): las de una carta corta se desvían, por eso el análisis es una guía y no una prueba, y por eso hace falta mirar también palabras de una y dos letras.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-lab-1

El mismo ataque funciona contra cualquier cifrado que **conserve** estadísticas del texto claro. La pregunta correcta sobre un cifrado ya no es «¿cuántas claves tiene?», sino **«¿qué estructura del texto claro deja pasar?»**. Más adelante la teoría pondrá número a esa pregunta (la entropía del idioma, que se estudia en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html)).

### Práctica (en la terminal): Resuelve los retos 3 y 5 del conjunto 1 de Cryptopals con un puntaje por frecuencias

Cryptopals (`https://cryptopals.com/sets/1`) es una serie pública y gratuita de retos de programación sobre criptografía, que no pide cuenta. Vas a escribir un programa corto en Python que rompe el reto 3 (*Single-byte XOR cipher*): un mensaje cifrado con **XOR** (*exclusive or*, o exclusivo) contra un solo byte, que es un César sobre bytes. Necesitas Python 3. Usa PowerShell en Windows; en macOS y Linux, si `python` no existe, escribe `python3` en su lugar. Crea la carpeta de práctica del curso (`cripto`, en tu carpeta personal; si ya existe, no pasa nada) y entra en ella.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\cripto | Out-Null
Set-Location $HOME\cripto

# macOS y Linux
mkdir -p ~/cripto
cd ~/cripto
```

Guarda este programa como `xor1.py` en esa carpeta (con cualquier editor de texto):

```
import sys

# frecuencia aproximada (en %) de las letras más comunes del inglés, y del espacio
FREC = {' ': 13.0, 'e': 12.7, 't': 9.1, 'a': 8.2, 'o': 7.5, 'i': 7.0, 'n': 6.7,
        's': 6.3, 'h': 6.1, 'r': 6.0, 'd': 4.3, 'l': 4.0, 'u': 2.8}

def puntaje(texto):
    malos = sum(1 for c in texto if c < 32 or c > 126)
    return sum(FREC.get(chr(c).lower(), 0) for c in texto) - 20 * malos

def xor_una_letra(datos, k):
    return bytes(c ^ k for c in datos)

def xor_repetido(datos, clave):
    return bytes(c ^ clave[i % len(clave)] for i, c in enumerate(datos))

cifrado = bytes.fromhex(sys.argv[1])
k = max(range(256), key=lambda k: puntaje(xor_una_letra(cifrado, k)))
print("clave:", k, repr(chr(k)))
print("texto:", xor_una_letra(cifrado, k).decode())

estrofa = b"Burning 'em, if you ain't quick and nimble\nI go crazy when I hear a cymbal"
print("reto 5:", xor_repetido(estrofa, b"ICE").hex())
```

Copia del enunciado del reto 3 la cadena hexadecimal (la que empieza por `1b37`) y pásala como argumento:

```
python xor1.py 1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736
```

1. Cambia `FREC` quitando el espacio y mira si el programa sigue acertando. Después deja solo la E y la T.
2. Compara la última línea con la salida esperada del reto 5 (*Implement repeating-key XOR*, clave `ICE`), que aparece en su enunciado. Ahí la clave tiene tres bytes y se repite: es el cifrado de Vigenère sobre bytes, y es la siguiente sección.
3. Prueba el programa con otro texto que cifres tú, con una sola letra de clave: encuentra la clave aunque no la conozcas.

**Qué observar:** que bastó puntuar cada candidata por la frecuencia de sus letras para romper el reto sin conocer la clave, probando solo 256 posibilidades; y que el espacio, la letra más frecuente del texto inglés, es una de las pistas más fuertes. El reto 6 (*Break repeating-key XOR*) generaliza esto a claves largas, y es el ataque de la sección siguiente.

## Vigenère y el método de Kasiski

El remedio para las frecuencias fue usar **varios alfabetos**. El **cifrado de Vigenère** (*Vigenère cipher*; lo describió Giovan Battista Bellaso en 1553 y se le atribuye a Blaise de Vigenère, que publicó una variante en 1586) usa una **clave** que es una palabra, y cada letra de la clave elige un César distinto. Con la clave del curso, `BETO`, la B vale 1, la E vale 4, la T vale 19 y la O vale 14, así que las letras del mensaje se cifran con desplazamientos 1, 4, 19, 14, 1, 4, 19, 14, … en ese orden:

$$
c_i = (m_i + k_{\,i \bmod L}) \bmod 26 , \qquad L = \text{longitud de la clave}.
$$

Se quitan los espacios del mensaje (los cifradores los quitaban) y el resultado es:

```
ELENCUENTROESELMARTESALASNUEVEENMIRADOR
FPXBDYXBUVHSTIEABVMSTEEOTRNSWIXBNMKOESK
```

> **Imagínalo así.** Cuatro cerraduras que se turnan. La primera letra se cierra con una llave, la segunda con otra, la tercera con otra y la cuarta con otra, y vuelve a empezar. Quien mira solo una cerradura ve un César sencillo, pero no sabe a cuál de las cuatro le toca cada letra. Si no sabe que son cuatro, tampoco sabe qué letras agrupar.

*Diagrama: **Vigenère con la clave BETO y el índice de coincidencia.** Arriba, las primeras 30 letras del mensaje, la clave repetida y el cifrado, con cuatro colores: cada cuarta letra usa el mismo César. Abajo, el índice de coincidencia medio de las columnas de un texto cifrado de 817 letras, para cada longitud supuesta de la clave. Con $L = 4$ (y con 8 y 12, sus múltiplos) vale cerca de 0,077, el del español; con el resto, entre 0,045 y 0,055.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-4))

Durante siglos se lo llamó *le chiffre indéchiffrable*, el cifrado indescifrable: una misma letra del claro puede salir como cuatro letras distintas, y las frecuencias se aplanan. Pero la clave es corta y **se repite**, y eso es su perdición. Charles Babbage lo rompió hacia 1854 sin publicarlo, y el oficial prusiano Friedrich Kasiski lo publicó en 1863 en *Die Geheimschriften und die Dechiffrir-Kunst*, así que el método lleva su nombre.

**Paso 1: averiguar la longitud $L$ de la clave.** Hay dos caminos.

- **Kasiski** (*Kasiski examination*): si una misma palabra o grupo de letras del claro (por ejemplo «QUE», «LOS» o «ASOCIACION») cae dos veces **en la misma posición respecto de la clave**, produce el mismo trozo de cifrado. La distancia entre las dos apariciones es entonces un **múltiplo de $L$**. En el texto del laboratorio, la tripleta `PWX` se repite en las posiciones 624, 684, 720 y 768: las distancias 60, 36 y 48 tienen máximo común divisor 12, y la clave mide 4, que divide a 12. Cada repetición real aporta una pista; las coincidencias casuales (como una distancia de 199) se pierden entre las demás.
- **Índice de coincidencia** (*index of coincidence*, IC), de William Friedman (1922): la probabilidad de que dos letras tomadas al azar de un texto sean la misma. Para un texto de $N$ letras donde la letra $i$ aparece $n_i$ veces,

$$
\mathrm{IC} = \frac{\sum_{i} n_i(n_i - 1)}{N(N-1)} .
$$

Un español normal da entre 0,075 y 0,078; letras al azar dan $1/26 \approx 0{,}0385$. Si se parte el texto cifrado en $L$ columnas (las letras 1, $L{+}1$, $2L{+}1$, … juntas) con la $L$ **correcta**, cada columna es un César y su IC vuelve al del idioma. Con una $L$ equivocada, cada columna mezcla Césares distintos y su IC cae hacia el azar.

**Paso 2: romper cada columna.** Con $L$ conocida, quedan $L$ Césares independientes, y cada uno se rompe con las frecuencias de la sección anterior: para cada columna se prueban los 26 desplazamientos y se elige el que más se parece al español. La clave aparece letra por letra.

> **Laboratorio interactivo: Vigenère: mueve la longitud supuesta de la clave y mira cómo el índice de coincidencia delata la correcta**
>
> Arrastra el deslizador de L = 1 a 12. Las barras verdes del primer gráfico marcan las longitudes con IC cerca del español: 4, 8 y 12. En el segundo gráfico, Kasiski cuenta las distancias entre trígrafos repetidos que son múltiplos de cada número: 4, 8 y 12 resaltan, y el 2 y el 6 suben porque son divisores de los anteriores. Debajo, el laboratorio recupera la clave con L = 4 y con L = 8 (BETOBETO, que es la misma clave repetida), y con una L equivocada sale un texto sin sentido.
>
> El texto cifrado son 817 letras de una segunda carta de Alicia, cifradas con Vigenère. El índice de coincidencia (IC) de un texto es la probabilidad de que dos letras tomadas al azar sean la misma: entre 0,075 y 0,078 para el español, según el corpus y 1/26 ≈ 0,0385 para letras al azar. Para cada longitud L, el laboratorio parte el texto en L columnas (las letras 1, L+1, 2L+1, … van juntas), promedia su IC y, para cada columna, prueba los 26 desplazamientos y se queda con el que más se parece a las frecuencias del español (mínimo de ji cuadrado). Es el mismo procedimiento de Friedman y de Kasiski, en un instante.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-lab-2

La lección es doble. Primero, **mezclar varios alfabetos tapa una estadística y deja otra**: las frecuencias de cada letra se aplanan, pero las repeticiones de la clave filtran su longitud. Segundo, la **longitud de la clave** es lo único que importa para el ataque: con una clave tan larga como el mensaje y que nunca se repite, nada de esto funcionaría. Esa idea tiene nombre, la **libreta de un solo uso** (*one-time pad*), y es el comienzo del [capítulo siguiente](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html).

## Enigma y Bletchley Park: cuando el error estaba en el uso

En 1918 Arthur Scherbius patentó una máquina que cifraba con rotores y que el ejército alemán adoptó en los años veinte y treinta: la **Enigma**. Era un Vigenère mecánico de longitud gigantesca. Al pulsar una tecla, la corriente entra por el **clavijero** (*plugboard*), que intercambia pares de letras; atraviesa tres **rotores** (*rotors*), discos cuyo cableado interior es una permutación fija del alfabeto; rebota en el **reflector** (*reflector*), que devuelve la señal por otro camino; vuelve por los tres rotores y por el clavijero, y enciende la lámpara de la letra cifrada. Antes de cada letra, el rotor derecho avanza un paso, y cada tantas vueltas arrastra al siguiente, como el odómetro de un auto. La sustitución cambia **con cada letra**, y se repite solo después de miles.

> **Imagínalo así.** Es el odómetro de un auto: el último dígito gira en cada pulsación; cuando da la vuelta completa, empuja al de al lado. En lugar de dígitos, cada rueda es una permutación del alfabeto, y la combinación de las ruedas en cada instante es el alfabeto que se usa para esa letra.

*Diagrama: **El camino de una letra por la Enigma.** De izquierda a derecha, en azul, la señal va del teclado y el clavijero por los rotores derecho, medio e izquierdo hasta el reflector; en verde, vuelve por los tres rotores y por el clavijero hasta encender una lámpara. El reflector hace que la máquina sea simétrica (la misma configuración cifra y descifra), y a la vez impide que una letra se cifre como ella misma. Debajo, el tamaño del espacio de claves, esa debilidad de diseño y los errores de uso.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-5))

Sobre el papel, el espacio de claves era inmenso: con tres rotores elegidos entre cinco (60 órdenes posibles), $26^3 = 17.576$ posiciones iniciales y 10 cables en el clavijero (150.738.274.937.250 maneras), hay unas $1{,}6 \times 10^{20}$ configuraciones. Aun así, la Enigma cayó, y no por probar todas las claves.

1. **El diseño dejaba una grieta.** Por el reflector, **una letra nunca se cifra como ella misma**. Con un trozo de texto probable (en inglés un *crib*; los alemanes empezaban muchos partes con «WETTERBERICHT», informe del tiempo) se descartan de golpe las posiciones donde alguna letra coincidiría con la del texto cifrado.
2. **Las matemáticas la reconstruyeron.** A fines de 1932 el matemático Marian Rejewski, en la oficina polaca de cifras (*Biuro Szyfrów*), junto con Jerzy Różycki y Henryk Zygalski, dedujo el cableado de los rotores a partir de la estructura de las permutaciones y de unos documentos obtenidos por espionaje. En 1939 entregaron su trabajo a Francia y a Gran Bretaña.
3. **El uso fue el eslabón más débil.** Los operadores repetían el mensaje con la misma clave, elegían claves de mensaje previsibles (iniciales de la novia, tres teclas consecutivas), mandaban partes del tiempo con frases fijas y reutilizaban los mismos formatos. En **Bletchley Park**, la sede británica de descifrado, Alan Turing, Gordon Welchman y cientos de personas más construyeron las **bombas** (máquinas electromecánicas que probaban configuraciones a partir de un *crib*), y a partir de 1940 leyeron mucho tráfico alemán.

La lección no es «Enigma era mala»: era un diseño muy ingenioso para su época. La lección es que **la seguridad de un sistema es la de su eslabón más débil**, y que casi siempre ese eslabón no es la matemática sino el uso: claves mal elegidas, mensajes repetidos, formatos previsibles. Verás el mismo error con el *nonce* repetido de los modos de cifrado ([capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html)) y el de las firmas ECDSA ([capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)). Y una segunda lección, menos evidente: una propiedad que «nadie va a notar» (como no cifrar una letra como ella misma) es una grieta que el adversario sí nota.

## El principio de Kerckhoffs: el secreto está en la clave, no en el método

En 1883, el lingüista y criptógrafo holandés Auguste Kerckhoffs publicó en el *Journal des sciences militaires* un artículo en dos partes, «La cryptographie militaire», con seis condiciones que debe cumplir un sistema de cifrado militar. La segunda es la más citada: el sistema **no debe exigir el secreto** y debe poder, **sin inconveniente, caer en manos del enemigo** (en francés: *«Il faut qu'il n'exige pas le secret, et qu'il puisse sans inconvénient tomber entre les mains de l'ennemi»*).

Es decir: se **supone** que el atacante conoce el algoritmo, el diseño, el código, el formato de los mensajes y hasta muchos textos cifrados. Lo único que no conoce es la **clave**. Claude Shannon lo repitió en 1949 con otras palabras («el enemigo conoce el sistema») y desde entonces se lo llama el **principio de Kerckhoffs** (*Kerckhoffs's principle*).

> **Imagínalo así.** La cerradura de tu casa. El modelo de la cerradura, cómo funciona, cuántos pernos tiene, lo conoce cualquier cerrajero y cualquier ladrón; y no por eso es insegura. Lo que la hace segura es que la llave es tuya. Si tu seguridad dependiera de que nadie sepa cómo funciona la cerradura, bastaría con que un empleado de la fábrica hablara; en cambio, cambiar una llave que se perdió es barato.

Hay tres razones prácticas, que Enigma ilustró:

- **Un método secreto se filtra.** Lo conocen quienes lo construyen, lo operan y lo desmontan. Los alemanes sabían que perder una máquina era posible, y se capturaron varias, como la del submarino U-110 en 1941.
- **Un método público lo revisan miles de ojos.** Los cifrados que hoy se usan, como **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado), nacieron de concursos públicos (el **NIST**, *National Institute of Standards and Technology*, el instituto de normas de Estados Unidos, convocó el de AES en 1997, con cinco finalistas), donde los aspirantes se atacaron entre sí durante años. Un diseño secreto solo lo ha revisado su autor.
- **Cambiar una clave es barato; cambiar un sistema, no.** Si una clave se compromete, se genera otra. Si el secreto era el método, hay que reemplazarlo todo, en todos los dispositivos, a la vez.

*Diagrama: **Kerckhoffs, a la izquierda; confusión y difusión, a la derecha.** A la izquierda, lo que se supone que el enemigo conoce (el algoritmo, el formato, los textos cifrados) frente a lo único secreto, la clave, con tres razones para no apoyarse en un método secreto. A la derecha, una red de 16 bits con cajas de sustitución de 4 bits y una permutación: se cambia un bit de la entrada (en rojo), tras la primera sustitución cambian 2 bits de una sola caja, la permutación los reparte en cajas distintas, y tras la segunda ronda cambian 8 de los 16 bits.* ([ver el diagrama](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html#01-diagrama-6))

Hoy el principio es una regla de oficio. Quien te ofrezca un «algoritmo propietario» o un «cifrado militar secreto» te está pidiendo que confíes en algo que nadie ha podido atacar, y en criptografía lo que nadie ha atacado no es seguro: es solo **no examinado**.

> **En la práctica.** Los cifrados clásicos no desaparecieron: se reciclan mal. Ofuscar con un XOR de un byte las cadenas de un programa (el reto 3 de la práctica), guardar «cifradas» las contraseñas con ROT13 (un César de 13 letras) o con Base64 (que no es un cifrado, sino una codificación sin clave) o repetir una clave corta sobre un archivo son soluciones caseras que cualquier análisis de frecuencias deshace. La señal de alarma de una revisión de código es la frase «inventamos nuestro propio algoritmo».

## Lo que piden los cifrados modernos: confusión y difusión

Los ataques anteriores explotaron una misma cosa: el cifrado **dejaba huellas del texto claro** en el texto cifrado. César y la sustitución conservan cada frecuencia; Vigenère conserva la periodicidad de la clave. En 1949 Shannon, en «Communication Theory of Secrecy Systems» (*Bell System Technical Journal*), formuló las dos propiedades que debe tener un cifrado para borrar esas huellas, y que todavía guían el diseño de AES y de ChaCha20 (un cifrado de flujo moderno, [cap. 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html)):

- **confusión** (*confusion*): hacer **compleja la relación** entre la clave y el texto cifrado, para que el atacante no pueda deducir la clave aunque tenga muchos pares de texto claro y cifrado. Se logra con sustituciones no lineales, las **cajas de sustitución** (*S-boxes*).
- **difusión** (*diffusion*): que **cada bit del texto claro influya en muchos bits del cifrado**, para que las estadísticas del mensaje se diluyan en toda la salida. Se logra con permutaciones y mezclas.

> **Imagínalo así.** Amasar pan. Revolver bien (difusión) reparte cada ingrediente por toda la masa: un grano de sal acaba en todos lados. Pero si solo revuelves, el pan sigue siendo una mezcla de lo que pusiste. Amasar de verdad, retorcer y volver a doblar (confusión), hace que no se pueda deshacer el proceso mirando solo el resultado. Un buen cifrado hace las dos cosas muchas veces seguidas: son las **rondas**.

La figura de la sección anterior, a la derecha, muestra esa mezcla en pequeño. Una **red de sustitución y permutación** (*substitution-permutation network*, SPN) alterna cajas de sustitución sobre grupos de bits y una permutación que reparte los bits entre grupos. Cambiar **un solo bit** de la entrada altera, tras la primera sustitución, un par de bits dentro de una caja; la permutación los envía a cajas distintas; y la segunda sustitución los amplifica: en el ejemplo, 8 de 16 bits ya son distintos tras dos rondas. Esa propiedad se llama **efecto avalancha** (*avalanche effect*): idealmente, cambiar un bit de la entrada cambia **la mitad** de los bits de la salida, al azar.

Con estos criterios se puede juzgar los cifrados clásicos de un vistazo: César, sustitución y Vigenère tienen **cero difusión** (cambiar una letra del claro cambia exactamente una del cifrado), y su confusión es débil (cada letra se transforma por separado). AES lo corrige con rondas repetidas sobre bloques de 128 bits ([capítulo 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html)). Pero la seguridad moderna pide más que mezclar bien: pide **definir con precisión** qué significa estar seguro y **demostrar** que el esquema lo cumple, y eso es el [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html).

## La idea clave

La seguridad de un cifrado **no puede depender de que el atacante no conozca el método**: se supone que lo conoce todo menos la clave (**principio de Kerckhoffs**, 1883). Los cifrados clásicos cayeron porque dejaban huellas del texto claro: la **sustitución** conserva las frecuencias (**Al-Kindi**, siglo IX), **Vigenère** conserva la longitud de su clave (**Kasiski**, 1863, y el **índice de coincidencia**, 1922), y **Enigma** cayó por una grieta de diseño y por el uso descuidado de sus operadores. Un cifrado moderno tiene que dar **confusión y difusión** (**Shannon**, 1949), y su seguridad se define con precisión y se demuestra, no se confía a que sea «difícil de ver».

## Pruébate

### Pruébate

- **Descifra con un César de desplazamiento 3 el texto `KROD`. ¿Cuántas claves tendría que probar Eva para romper un César sin saber el desplazamiento?**
  Respuesta: Se resta 3 a cada letra: K→H, R→O, O→L, D→A, y sale `HOLA`. Eva prueba como mucho **25** claves (el desplazamiento 0 no cifra), así que una búsqueda exhaustiva es instantánea.
- **Una sustitución monoalfabética tiene $26! \approx 4 \times 10^{26}$ claves. ¿Por qué eso no la hace segura?**
  Respuesta: Porque cada letra clara se cifra siempre igual: la **frecuencia** de cada letra sobrevive, y el atacante no necesita probar claves, solo ajustar las frecuencias y las palabras cortas del idioma. El tamaño del espacio de claves es una condición necesaria de la seguridad, no una suficiente.
- **Con Vigenère y una clave de 4 letras, ¿cuántas claves hay, y por qué el índice de coincidencia de las columnas delata la longitud?**
  Respuesta: Hay $26^4 = 456.976$ claves (unas $2^{19}$). Con la longitud correcta, cada columna usa un solo desplazamiento: es un César, y su IC vuelve al del idioma (cerca de 0,077). Con una longitud equivocada, cada columna mezcla desplazamientos distintos y su IC baja hacia el 0,0385 del azar.
- **En el método de Kasiski, ¿por qué las distancias entre repeticiones de un mismo trozo de cifrado son múltiplos de la longitud de la clave?**
  Respuesta: Porque un trozo de texto claro que se repite produce el mismo trozo de cifrado **solo si** las dos apariciones empiezan en la misma posición respecto de la clave, es decir, a una distancia múltiplo de $L$. Las repeticiones casuales (letras distintas que coinciden por azar) agregan ruido, pero son pocas.
- **La Enigma nunca cifraba una letra como ella misma. ¿Por qué eso ayuda al criptoanalista?**
  Respuesta: Porque un trozo de texto probable (un *crib*) se puede probar en cada posición, y toda posición donde alguna letra del *crib* coincida con la del cifrado queda **descartada** de inmediato: reduce enormemente las configuraciones por probar. Una propiedad que parece inofensiva es información para el atacante.
- **Una empresa afirma que su cifrado es seguro porque su algoritmo es secreto y propietario. ¿Qué le responderías con el principio de Kerckhoffs?**
  Respuesta: Que la seguridad debe estar en la **clave**, no en el método: si el algoritmo se filtra (lo desmonta un empleado, lo extrae un analista del programa), todo cae a la vez, y un método sin revisión pública casi nunca resiste a quien por fin lo examina. Pediría un algoritmo público y revisado (AES) y claves bien generadas.
- **Cambiar una letra del texto claro en un César, ¿cuántas letras cambia en el texto cifrado? ¿Qué propiedad de Shannon falta?**
  Respuesta: Cambia **exactamente una**. Falta la **difusión**: un cifrado moderno hace que un solo bit cambiado en la entrada cambie la mitad de los bits de la salida (efecto avalancha).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo midió Claude Shannon la «entropía» del español o del inglés, y por qué da cerca de 1 a 1,5 bits por letra en lugar de los 4,7 de un alfabeto de 26 letras al azar?
   Pista: busca «Shannon Prediction and Entropy of Printed English».
2. ¿Qué es el estadístico ji cuadrado y por qué sirve para comparar las frecuencias de una columna con las del idioma?
   Pista: busca «chi-squared test goodness of fit» y «cryptanalysis chi-squared Caesar».
3. ¿Cómo usaba Marian Rejewski los ciclos de una permutación para deducir el cableado de los rotores de Enigma?
   Pista: busca «Rejewski cycle structure permutation Enigma».
4. ¿Cómo usaba una bomba de Turing un *crib* y un «menú» de conexiones para descartar configuraciones de la Enigma?
   Pista: busca «Turing bombe menu crib loops».
5. ¿Cuáles son las otras cinco condiciones de Kerckhoffs para un cifrado militar, y cuáles se cumplen hoy sin que nadie las nombre?
   Pista: busca «Kerckhoffs six desiderata La cryptographie militaire».
6. ¿Qué es el cifrado Playfair y por qué resiste el análisis de frecuencias de letras sueltas pero no el de pares?
   Pista: busca «Playfair cipher digraph frequency analysis».

## Para saber más

### Para saber más

- [Kerckhoffs: «La cryptographie militaire» (1883)](https://www.petitcolas.net/kerckhoffs/crypto_militaire_1.pdf) · el artículo original, primera parte, en francés
- [Shannon: «Communication Theory of Secrecy Systems» (1949)](https://archive.org/details/bstj28-4-656) · donde se definen la confusión, la difusión y el secreto perfecto, en inglés
- [Cryptopals: conjunto 1](https://cryptopals.com/sets/1) · los retos de XOR, de César y de Vigenère sobre bytes, en inglés
- [Crypto Museum: la Enigma](https://www.cryptomuseum.com/crypto/enigma/) · la máquina, sus variantes y simuladores, en inglés
- [Bletchley Park](https://bletchleypark.org.uk/) · el museo de la sede de los descifradores británicos, en inglés
- [Katz y Lindell: Introduction to Modern Cryptography](https://www.cs.umd.edu/~jkatz/imc.html) · el libro de texto que sigue este curso; el capítulo 1 trata los cifrados clásicos, en inglés
