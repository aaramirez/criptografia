# Criptografía

> Las primitivas criptográficas, su matemática y sus protocolos: seguridad demostrable, AES y sus modos, funciones hash y MAC, Diffie-Hellman, RSA, curvas elípticas, firmas, TLS 1.3, pruebas de conocimiento cero y criptografía poscuántica.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/criptografia/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Qué significa estar seguro

Por qué los cifrados históricos cayeron y cómo la criptografía moderna define y demuestra la seguridad.

### 01. Cifrados clásicos y por qué fallan

De César a Enigma: cada cifrado histórico, el ataque que lo rompió y el principio que dejó.

- Alicia, Beto, Eva y Malorie: los personajes y lo que quiere cada uno
- Sustitución: César y el cifrado monoalfabético
- Análisis de frecuencias: Al-Kindi en el siglo IX
- Vigenère y el método de Kasiski
- Enigma y Bletchley Park: cuando el error estaba en el uso
- El principio de Kerckhoffs: el secreto está en la clave, no en el método
- Lo que piden los cifrados modernos: confusión y difusión

**Laboratorios**

- Rompe un mensaje cifrado con sustitución: el histograma de frecuencias se ajusta mientras cambias letras
- Vigenère: mueve la longitud supuesta de la clave y mira cómo el índice de coincidencia delata la correcta

**Prácticas**

- Resuelve los primeros retos del conjunto 1 de Cryptopals (XOR de una sola letra y XOR repetido) en el lenguaje que prefieras. Qué observar: que puntuar por frecuencias de letras basta para romperlos

**La idea clave:** La seguridad no puede depender de que el atacante no conozca el método.

### 02. Seguridad demostrable: secreto perfecto, juegos y reducciones

Cómo se define con precisión que un cifrado es seguro y cómo se demuestra.

- La libreta de un solo uso y el secreto perfecto de Shannon, con su demostración
- El precio del secreto perfecto: la clave tan larga como el mensaje (la entropía está en Teoría de la información)
- Seguridad computacional: adversarios eficientes y ventaja despreciable
- Generadores y funciones pseudoaleatorias
- Definiciones por juegos: indistinguibilidad ante texto elegido (IND-CPA y IND-CCA)
- Demostraciones por reducción: si rompes esto, resuelves aquello
- Supuestos de dureza y el vínculo con P frente a NP (la complejidad está en Teoría de la computación)

**Laboratorios**

- El juego IND-CPA: juega de adversario contra tres esquemas y mira tu ventaja después de cien rondas
- Reutiliza una libreta de un solo uso dos veces y mira cómo aparecen los dos mensajes al combinarlos

**La idea clave:** Seguridad es una definición precisa (un juego) más una demostración de que ganarlo es tan difícil como un problema conocido.

## Parte 2 · Criptografía simétrica

Cifrar y autenticar cuando las dos partes ya comparten una clave.

### 03. Cifrados de flujo y de bloque: ChaCha20 y AES por dentro

Cómo se construye una permutación que parece aleatoria, ronda por ronda.

- Cifrados de flujo: un generador pseudoaleatorio y un XOR
- ChaCha20: suma, rotación y XOR
- Redes de Feistel y DES: el estándar que cayó por su clave corta
- Redes de sustitución y permutación
- AES por dentro: `SubBytes`, `ShiftRows`, `MixColumns` y `AddRoundKey`
- El campo finito GF(2⁸) que sostiene a AES
- Criptoanálisis diferencial y lineal a grandes rasgos
- Ataques de canal lateral: tiempo, caché y consumo

**Laboratorios**

- AES ronda por ronda: cambia un bit del texto o de la clave y mira el efecto avalancha extenderse por el estado de 4×4
- Una red de Feistel de juguete: arma las rondas y comprueba que se descifra con las mismas piezas en orden inverso

**Prácticas**

- Cifra y descifra un archivo con `openssl enc -aes-256-ctr` y con `openssl enc -chacha20` en tu computador. Qué observar: que el texto cifrado mide lo mismo que el original y que un bit cambiado en el cifrado cambia un bit en el descifrado

**La idea clave:** Confusión y difusión en rondas repetidas: cada bit de salida depende de todos los de entrada y de la clave.

### 04. Modos de operación y cifrado autenticado

Cifrar mensajes largos con un cifrado de bloque sin filtrar patrones, y por qué cifrar no basta.

- ECB y el pingüino que se sigue viendo
- CBC, el vector de inicialización y el relleno
- El ataque de oráculo de relleno (Vaudenay, 2002)
- CTR: el cifrado de bloque convertido en cifrado de flujo
- Repetir el *nonce*: el error que lo rompe todo
- Cifrar no es autenticar: maleabilidad
- Cifrado autenticado (AEAD): AES-GCM y ChaCha20-Poly1305

**Laboratorios**

- El pingüino: cifra una imagen con ECB, CBC y CTR y compara lo que queda visible
- Oráculo de relleno: descifra un mensaje CBC byte a byte preguntando solo si el relleno es válido
- Maleabilidad en CTR: cambia «$100» por «$900» en un mensaje cifrado sin conocer la clave

**Prácticas**

- Resuelve el reto del oráculo de relleno de CBC del conjunto 3 de Cryptopals. Qué observar: cuántas consultas al oráculo necesita cada byte

**La idea clave:** Usar siempre cifrado autenticado, con un *nonce* que nunca se repite.

### 05. Funciones hash, MAC y derivación de claves

Huellas digitales de los datos, cómo se autentican mensajes con una clave compartida y cómo se estiran las contraseñas.

- Resistencia a preimagen, a segunda preimagen y a colisiones
- La paradoja del cumpleaños y el límite de 2ⁿ/²
- Merkle-Damgård, SHA-256 y el ataque de extensión de longitud
- La construcción de esponja: SHA-3
- Las colisiones de MD5 y SHA-1 en la práctica
- MAC y HMAC: integridad con clave
- Derivar claves con HKDF y estirar contraseñas con Argon2 (las contraseñas para todos están en Protección de datos)
- Árboles de Merkle: Git, certificados y cadenas de bloques

**Laboratorios**

- La paradoja del cumpleaños: recorta el hash a 8, 16 y 24 bits y busca colisiones; compara los intentos con √N
- Extensión de longitud: agrega datos a un mensaje autenticado con `SHA-256(clave‖mensaje)` sin conocer la clave, y mira por qué HMAC no cae

**Prácticas**

- Calcula el hash de un archivo con `sha256sum` (Linux), `shasum -a 256` (macOS) o `Get-FileHash` (Windows), cambia un carácter y vuelve a calcularlo. Qué observar: cuántos dígitos cambian

**La idea clave:** Para autenticar con una clave, HMAC; para contraseñas, una función lenta con sal; nunca un hash rápido a secas.

## Parte 3 · Criptografía de clave pública

Acordar secretos y firmar sin haberse visto nunca, gracias a problemas fáciles en un sentido y difíciles en el otro.

### 06. Intercambio de claves: Diffie-Hellman y el logaritmo discreto

Cómo dos personas acuerdan un secreto en público, y qué tan difícil es deshacerlo.

- El problema de distribuir claves y la idea de 1976
- Grupos, generadores y el grupo multiplicativo módulo p (las congruencias están en Matemáticas discretas)
- Exponenciación rápida y el logaritmo discreto
- El protocolo Diffie-Hellman y los supuestos CDH y DDH
- El ataque del intermediario y por qué hace falta autenticar
- Algoritmos para el logaritmo discreto: paso de bebé y paso de gigante, Pohlig-Hellman y criba
- Tamaños de grupo y grupos débiles: el ataque Logjam (2015)

**Laboratorios**

- Diffie-Hellman con mezclas de colores y después con números: mira qué ve Eva en cada paso
- Paso de bebé y paso de gigante: mueve el tamaño del grupo y mira crecer el tiempo para encontrar el logaritmo
- Malorie en el medio: intercepta el intercambio y lee los mensajes de los dos lados

**La idea clave:** Una función fácil de calcular y difícil de invertir permite acordar un secreto a la vista de todos.

### 07. RSA: cifrado y firma con la factorización

El primer sistema de clave pública práctico, su demostración y los ataques al RSA de libro de texto.

- El teorema de Euler y la función φ (repaso; la teoría de números está en Matemáticas discretas)
- Generar las claves: primos grandes con Miller-Rabin
- Cifrar y descifrar, y la demostración de que funciona
- Acelerar con el teorema chino del resto
- Por qué el RSA de libro de texto es inseguro: determinismo y maleabilidad
- Relleno OAEP y el ataque de Bleichenbacher (1998)
- Factorizar: de la división por tentativa a la criba de cuerpo de números
- Errores reales: primos compartidos, exponentes pequeños y aleatoriedad pobre

**Laboratorios**

- RSA con números que se ven: elige p y q, mira n, φ(n), e y d, y cifra un mensaje paso a paso
- Miller-Rabin: prueba números candidatos y mira cuántos testigos hacen falta para descartar uno compuesto
- Primos compartidos: calcula el máximo común divisor entre miles de módulos públicos de juguete y mira cuáles caen

**Prácticas**

- Genera un par de claves RSA con `openssl genpkey -algorithm RSA` e inspecciónalo con `openssl pkey -text`. Qué observar: dónde están n, e, d, p y q, y para qué guarda la clave los valores del teorema chino del resto

**La idea clave:** Nunca RSA a secas: siempre con un relleno demostrado (OAEP para cifrar, PSS para firmar).

### 08. Curvas elípticas

Un grupo hecho de puntos de una curva, con claves más cortas para la misma seguridad.

- La curva y = x³ + ax + b sobre los reales: la suma de puntos dibujada
- La misma curva sobre un campo finito
- Multiplicar un punto por un escalar: doblar y sumar
- El logaritmo discreto en la curva y por qué no hay criba
- ECDH y las curvas que se usan: P-256 y Curve25519
- Implementar sin filtrar: la escalera de Montgomery y el tiempo constante
- Curvas débiles y la desconfianza en las constantes elegidas

**Laboratorios**

- Suma de puntos en vivo: arrastra P y Q sobre la curva y mira la recta, el tercer punto y su reflejo
- La curva sobre un campo pequeño: mira los puntos dispersos y recorre el ciclo que genera un punto

**La idea clave:** Mismo protocolo, otro grupo: Diffie-Hellman sobre curvas elípticas da la misma seguridad con claves diez veces más cortas.

### 09. Firmas digitales, certificados y la infraestructura de clave pública

Probar quién escribió un mensaje y en quién confiar cuando la clave pública llega de un desconocido.

- Qué garantiza una firma: autenticidad, integridad y no repudio
- Firmas RSA-PSS
- Firmas de Schnorr y su demostración
- ECDSA y el desastre del *nonce* repetido
- EdDSA y Ed25519: firmas deterministas
- Certificados X.509 y cadenas de confianza
- Autoridades de certificación, revocación y transparencia de certificados

**Laboratorios**

- ECDSA con el *nonce* repetido: firma dos mensajes con el mismo k y recupera la clave privada con dos ecuaciones
- Valida una cadena de certificados: cambia una fecha, un nombre o una firma y mira dónde se rompe la confianza

**Prácticas**

- Crea una autoridad de certificación propia con `openssl req -x509`, firma un certificado para `localhost` y verifícalo con `openssl verify`. Qué observar: qué campos enlazan el certificado con su emisor

**La idea clave:** La firma prueba quién tiene la clave; el certificado dice de quién es la clave.

## Parte 4 · Protocolos y el futuro

Las primitivas combinadas en protocolos reales, y lo que viene cuando las computadoras cuánticas lleguen.

### 10. TLS 1.3 y la mensajería cifrada por dentro

El protocolo del candado reconstruido con todas las piezas del curso, y el doble trinquete de la mensajería.

- Lo que TLS promete: confidencialidad, integridad y autenticación del servidor
- El apretón de manos de TLS 1.3, mensaje por mensaje
- Secreto hacia adelante: claves efímeras
- El calendario de claves con HKDF
- Reanudación y 0-RTT, y el riesgo de repetición
- Lo que TLS 1.3 quitó y los ataques que lo motivaron: BEAST, POODLE, Heartbleed
- Mensajería de extremo a extremo: X3DH y el doble trinquete de Signal

**Laboratorios**

- El apretón de manos de TLS 1.3 animado: cada mensaje, cada clave derivada y lo que Eva ve en cada momento
- El doble trinquete: envía y recibe mensajes y mira cómo cambian las claves; roba una y comprueba qué mensajes quedan expuestos

**Prácticas**

- Levanta un servidor local con `openssl s_server` y el certificado del capítulo anterior, conéctate con `openssl s_client -connect localhost:4433 -tls1_3 -msg` y captura el tráfico con Wireshark. Qué observar: qué mensajes viajan en claro y desde cuál todo va cifrado

**La idea clave:** Un protocolo seguro combina primitivas seguras en un orden demostrado; cambiar una pieza exige volver a demostrar.

### 11. Pruebas de conocimiento cero y cómputo entre varios

Convencer de que sabes algo sin revelarlo, y repartir un secreto para que nadie lo tenga entero.

- La cueva de Alí Babá: completitud, solidez y conocimiento cero
- Compromisos: guardar un valor en un sobre cerrado
- El protocolo de identificación de Schnorr
- Fiat-Shamir: de interactiva a no interactiva
- Coloreo de grafos: todo problema en NP tiene una prueba de conocimiento cero
- SNARK y STARK a grandes rasgos, y dónde se usan
- Compartir secretos con el esquema de Shamir y el cómputo multipartito

**Laboratorios**

- La cueva: haz de verificador y mira cómo la probabilidad de que el probador mienta cae ronda tras ronda
- El esquema de Shamir: reparte un secreto en cinco partes con un polinomio y reconstrúyelo con tres; con dos, mira por qué cualquier secreto es posible

**La idea clave:** Se puede probar que se sabe algo sin revelar nada más que eso.

### 12. Criptografía poscuántica y distribución cuántica de claves

Qué rompe una computadora cuántica, los problemas de retículos que la resisten, cómo se migra y qué ofrece BB84.

- Qué rompe el algoritmo de Shor y qué solo debilita el de Grover (los algoritmos están en Computación cuántica)
- «Cosechar ahora, descifrar después»: por qué la urgencia es hoy
- Retículos y el problema de aprendizaje con errores (LWE)
- ML-KEM (Kyber) para acordar claves
- ML-DSA (Dilithium) y SLH-DSA (SPHINCS+) para firmar
- Los estándares del NIST (2024) y el tamaño de las claves
- Migrar: esquemas híbridos y agilidad criptográfica
- Distribución cuántica de claves: el protocolo BB84, por qué la física delata al espía y sus límites prácticos (no es poscuántica: necesita hardware cuántico)

**Laboratorios**

- Un retículo en dos dimensiones: mueve la base y mira por qué encontrar el vector más corto se vuelve difícil con una base mala
- LWE de juguete: cifra un bit, sube el ruido y mira cuándo el descifrado empieza a fallar
- BB84 con fotones simulados: Alicia y Beto eligen bases al azar; activa a Eva y mira cómo sube la tasa de error en la clave comparada

**Prácticas**

- Resuelve los primeros retos de retículos de CryptoHack. Qué observar: cómo la reducción de base (LLL) encuentra vectores cortos cuando los parámetros son pequeños

**La idea clave:** Agilidad criptográfica: diseñar para poder cambiar de algoritmo antes de que haga falta.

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

---

# Seguridad demostrable: secreto perfecto, juegos y reducciones

*En el capítulo 1 todos los cifrados cayeron, y cada uno cayó por una razón distinta. Antes de construir el siguiente hace falta una vara para medirlo: qué quiere decir, con precisión matemática, que un cifrado es seguro, y cómo se demuestra. Este capítulo le pone al mensaje de Alicia esa vara. Empieza por el único cifrado que ningún atacante puede romper (y por qué no sirve para casi nada), relaja la definición hasta lo alcanzable, la convierte en un juego que cualquier adversario puede intentar ganar y aprende a demostrar, por reducción, que ganarlo equivale a resolver un problema que se cree imposible.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html.

El material de Computación está en proceso de curado: puede tener errores.

## La libreta de un solo uso y el secreto perfecto de Shannon, con su demostración

Los cifrados del [capítulo 1](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html) se rompieron con ingenio: frecuencias de letras, la longitud de la clave de Vigenère, los hábitos de los operadores de Enigma. Cada rotura fue una sorpresa. La criptografía moderna quiere lo contrario: **saber de antemano**, con una demostración, qué puede y qué no puede hacer cualquier atacante, incluso uno que todavía no ha nacido. Para eso hay que decir qué significa «seguro». Eva escucha todo lo que viaja entre Alicia y Beto y Malorie puede alterarlo; la primera definición se ocupa solo de Eva y de una pregunta: ¿qué aprende ella de la cadena de bytes que ve pasar?

Un **cifrado** (*encryption scheme*) son tres algoritmos: $\mathsf{Gen}$ elige una clave $k$ de un espacio $\mathcal{K}$; $\mathsf{Enc}_k(m)$ transforma un mensaje $m \in \mathcal{M}$ en un cifrado $c \in \mathcal{C}$; y $\mathsf{Dec}_k(c)$ lo deshace. La **corrección** (*correctness*) exige $\mathsf{Dec}_k(\mathsf{Enc}_k(m)) = m$ para toda clave y todo mensaje.

> **Imagínalo así.** Piensa en una libreta de papel con una clave distinta escrita en cada hoja, y en que Alicia y Beto tienen copias idénticas. Para mandar un mensaje, Alicia usa la primera hoja y la **quema**; Beto hace lo mismo al recibirlo. Nadie reutiliza una hoja, y las hojas se escribieron lanzando una moneda para cada letra. De ahí viene el nombre inglés, *one-time pad*, «libreta de un solo uso».

Gilbert Vernam, de AT&T, ideó en 1917 un cifrado de teletipo que sumaba el mensaje con una cinta de clave (la patente es de 1919), y Joseph Mauborgne comprendió después que la cinta debía ser aleatoria y no repetirse. Con letras, la suma es módulo 26. Con bits, es el **XOR** (*exclusive or*, o exclusivo; $\oplus$, suma módulo 2: $0\oplus 0 = 1 \oplus 1 = 0$ y $0 \oplus 1 = 1$). La **libreta de un solo uso** (*one-time pad*, OTP) para mensajes de $n$ bits es:

- $\mathsf{Gen}$: elige $k$ al azar entre las $2^n$ cadenas de $n$ bits, todas con la misma probabilidad.
- $\mathsf{Enc}_k(m) = m \oplus k$ y $\mathsf{Dec}_k(c) = c \oplus k$.

Es correcto porque $(m \oplus k) \oplus k = m \oplus (k \oplus k) = m$. La figura lo muestra con letras y con los primeros diez caracteres del mensaje del curso.

*Diagrama: **La libreta de un solo uso, con letras.** Arriba, de arriba abajo: el mensaje de Alicia (ELENCUENTR, las diez primeras letras de «El encuentro es el martes…» sin espacios), la clave al azar BCCLFXZVJI y, sumando letra por letra módulo 26 (A = 0, …, Z = 25), el cifrado FNGYHRDICZ, lo único que ve Eva. Abajo, el argumento del secreto perfecto: si Eva probara la clave UNCLOAZCCV obtendría LAENTREGAE, otro mensaje de diez letras igual de plausible. Para cada mensaje existe exactamente una clave que explica el cifrado.* ([ver el diagrama](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-diagrama-1))

La misma idea con el mensaje completo (39 letras, sin espacios):

```
mensaje   ELENCUENTROESELMARTESALASNUEVEENMIRADOR
clave     BCCLFXZVJITGTBSVFNUMZXQLROQIBALOKMNQFRF
cifrado   FNGYHRDICZHKLFDHFENQRXBLJBKMWEPBWUEQIFW
otra clave UNCLOAZCCVPGAWJDKAVQGXJIBXLIJDLQLUJIQMW
otro mens. LAENTREGAESELJUEVESALASDIEZENBELLAVISTA
```

Eva tiene el cifrado y puede construir, para cada mensaje de 39 letras que se le ocurra, la clave que lo produce. Como todas las claves eran igual de probables, todos los mensajes siguen igual de probables. La definición de Claude Shannon, de su artículo «Communication Theory of Secrecy Systems» (1949), captura exactamente esto.

**Definición 2.1** (secreto perfecto). Un cifrado tiene **secreto perfecto** (*perfect secrecy*) si, para toda distribución de probabilidad sobre los mensajes, todo mensaje $m$ y todo cifrado $c$ con $\Pr[C = c] > 0$,

$$
\Pr[M = m \mid C = c] = \Pr[M = m].
$$

Ver el cifrado no cambia lo que Eva creía sobre el mensaje: su probabilidad *a posteriori* es igual a su probabilidad *a priori*.

**Teorema 2.2** (la libreta de un solo uso tiene secreto perfecto). Si la clave $k$ es uniforme sobre $\{0,1\}^n$, el cifrado $c = m \oplus k$ de un mensaje de $n$ bits tiene secreto perfecto.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#c2-otp).** Fija un mensaje $m$ y un cifrado $c$. Como $c = m \oplus k$ equivale a $k = m \oplus c$, hay **una sola** clave que lleva $m$ a $c$, y la clave es uniforme:

$$
\Pr[\mathsf{Enc}_K(m) = c] = \Pr[K = m \oplus c] = 2^{-n}.
$$

Esa probabilidad **no depende de $m$**. Sea ahora cualquier distribución sobre los mensajes. Por la ley de probabilidad total,

$$
\begin{aligned}\Pr[C = c] &= \sum_{m'} \Pr[C = c \mid M = m']\,\Pr[M = m']\\ &= 2^{-n}\sum_{m'} \Pr[M = m'] = 2^{-n}.\end{aligned}
$$

Por el teorema de Bayes,

$$
\begin{aligned}\Pr[M = m \mid C = c] &= \frac{\Pr[C = c \mid M = m]\,\Pr[M = m]}{\Pr[C = c]}\\ &= \frac{2^{-n}\,\Pr[M = m]}{2^{-n}} = \Pr[M = m].\end{aligned}
$$

∎

Observa qué no dice la demostración: no supone nada sobre lo que Eva puede calcular. Aunque tenga todas las computadoras del mundo y todo el tiempo, el cifrado no contiene la información. Es seguridad **incondicional** (*information-theoretic security*). Se pierde en cuanto falla alguna de estas tres condiciones, y las tres fallaron en la historia:

1. **La clave es uniformemente aleatoria**: lanzar una moneda justa por cada bit, no «una frase que recuerdo».
2. **Es tan larga como el mensaje**, con el argumento de la siguiente sección.
3. **Se usa una sola vez.** Con la misma clave para dos mensajes, $c_1 \oplus c_2 = m_1 \oplus m_2$: la clave desaparece de la cuenta y Eva tiene los dos mensajes mezclados.

Dos advertencias más. La libreta no oculta la **longitud** del mensaje, y no protege su **integridad**: si Malorie cambia un bit del cifrado, Beto descifra un mensaje con ese bit cambiado y no se entera. Esa maleabilidad es la semilla del [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html).

> **Laboratorio interactivo: Reutiliza una libreta de un solo uso dos veces y mira cómo aparecen los dos mensajes al combinarlos**
>
> Deja la misma libreta para los dos mensajes. En el recuadro de c₁ ⊕ c₂, las letras en rojo son una mayúscula contra un espacio. Prueba la pista « A LAS NUEVE » en el mensaje 1 (pulsa «Ir a la mejor posición»): una sola posición da texto legible. Mira qué dice el mensaje 2 ahí y fíjala. Luego acorta la pista a « A LAS » o a « EL »: varias posiciones dan texto legible y hay que decidir con el otro mensaje. Fija nuevas pistas y pulsa «Revelar los mensajes» para comprobar. Cambia a «una libreta distinta para cada mensaje» y mira que no queda nada que explotar.
>
> La clave la genera el laboratorio con una semilla fija y nunca se muestra. Los dos mensajes tienen 48 caracteres (espacios incluidos). Con la misma libreta, c₁ ⊕ c₂ = m₁ ⊕ m₂: la clave desaparece de la cuenta y quedan los dos mensajes mezclados. Una letra mayúscula contra un espacio da una minúscula (0x20 es el bit que las separa), y por eso los espacios delatan la estructura. Con libretas distintas, c₁ ⊕ c₂ = m₁ ⊕ m₂ ⊕ k₁ ⊕ k₂ es ruido sin estructura.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-lab-1

### Práctica (en la terminal): Rompe una libreta reutilizada en tu computador

Vas a repetir el laboratorio con código propio: cifras dos mensajes con la misma libreta y recuperas un trozo del segundo con una pista del primero. Solo necesitas Python 3 (la biblioteca estándar) y una carpeta de práctica. Es un juguete para entender: en producción se usa una biblioteca revisada (libsodium, la biblioteca `cryptography` de Python, la **API** —*application programming interface*, interfaz de programación de aplicaciones— de Web Crypto) y nunca se implementa criptografía a mano.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\cripto | Out-Null
Set-Location $HOME\cripto

# macOS y Linux
mkdir -p ~/cripto
cd ~/cripto
```

Guarda este programa como `libreta.py` dentro de esa carpeta (con cualquier editor de texto):

```
import secrets

m1 = b"EL ENCUENTRO ES EL MARTES A LAS NUEVE EN MIRADOR"
m2 = b"LA ENTREGA ES EL JUEVES A LAS DIEZ EN BELLAVISTA"

k = secrets.token_bytes(len(m1))          # la libreta: tan larga como el mensaje
c1 = bytes(a ^ b for a, b in zip(m1, k))
c2 = bytes(a ^ b for a, b in zip(m2, k))  # el error: la misma libreta otra vez
print("c1 =", c1.hex(" "))
print("c2 =", c2.hex(" "))

mezcla = bytes(a ^ b for a, b in zip(c1, c2))
print("c1 xor c2 == m1 xor m2:", mezcla == bytes(a ^ b for a, b in zip(m1, m2)))

pista = b" A LAS NUEVE "
for p in range(len(mezcla) - len(pista) + 1):
    f = bytes(a ^ b for a, b in zip(pista, mezcla[p:]))
    if all(65 <= x <= 90 or x == 32 for x in f):
        print("posicion", p, "-> el otro mensaje dice:", f.decode())
```

Ejecútalo:

```
# Windows
python libreta.py

# macOS y Linux
python3 libreta.py
```

1. Mira que la comprobación `c1 xor c2 == m1 xor m2` dice `True` aunque la clave cambia en cada ejecución.
2. Cambia `pista` por `b" A LAS "` y vuelve a ejecutar: salen dos posiciones, la 23 (`ES A LA`, un falso positivo) y la 25. Con `b" EL "` salen varias más.
3. Para corregir el error, genera una clave distinta para `m2` (una segunda línea `k2 = secrets.token_bytes(len(m2))` y úsala en `c2`) y vuelve a ejecutar.

**Qué observar:** que la clave nunca aparece en el cálculo del atacante y que la posición 25 devuelve ` LAS DIEZ EN `, un trozo del segundo mensaje, con trece caracteres de pista, y es la única que sale. Las pistas cortas dan falsos positivos (varias posiciones legibles); alargar la pista los elimina. Con una clave distinta para cada mensaje, las posiciones que salen son coincidencia y el texto es basura.

> **Un caso real.** En los años cuarenta, la inteligencia soviética cifraba sus mensajes diplomáticos y de espionaje con libretas de un solo uso. En medio de la guerra, algunas hojas de clave se imprimieron por duplicado y se usaron en distintas comunicaciones. A partir de 1943, un equipo del ejército de Estados Unidos aprovechó los pares repetidos para leer una parte de esos mensajes, en el programa que llamó **Venona**, que duró hasta 1980 y se hizo público en 1995. Un cifrado con secreto perfecto cayó por una sola condición incumplida: usarlo una vez.

## El precio del secreto perfecto: la clave tan larga como el mensaje (la entropía está en Teoría de la información)

Si la libreta es perfecta, ¿por qué no se usa en todas partes? Porque Shannon demostró también que **ningún** cifrado con secreto perfecto puede evitar su precio.

**Teorema 2.3** (Shannon: la clave no puede ser más corta que el mensaje). Si un cifrado tiene secreto perfecto, entonces $|\mathcal{K}| \geq |\mathcal{M}|$.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#c2-shannon-clave).** Supón que $|\mathcal{K}| < |\mathcal{M}|$ y toma los mensajes con distribución uniforme. Escoge un cifrado $c$ que ocurra con probabilidad positiva. Descifrar $c$ con cada clave posible da, a lo sumo, $|\mathcal{K}|$ mensajes distintos: el conjunto $S = \{\mathsf{Dec}_k(c) : k \in \mathcal{K}\}$ tiene $|S| \leq |\mathcal{K}| < |\mathcal{M}|$ elementos. Existe entonces un mensaje $m' \notin S$. Para $m'$, ninguna clave lleva $m'$ a $c$, así que

$$
\Pr[M = m' \mid C = c] = 0 \neq \frac{1}{|\mathcal{M}|} = \Pr[M = m'],
$$

lo que contradice el secreto perfecto.

∎

La figura es esta demostración con mensajes de 2 bits: con las cuatro claves posibles, los cuatro mensajes siguen alcanzables desde el cifrado $c = 10$; con solo dos claves, Eva tacha dos mensajes y aprende algo.

*Diagrama: **Por qué la clave tiene que ser tan larga como el mensaje.** Mensajes y claves de 2 bits, con $c = m \oplus k$ y el cifrado observado $c = 10$. A la izquierda, con las cuatro claves posibles, cada uno de los cuatro mensajes llega a $c$ por exactamente una clave (flechas azules): Eva no descarta ninguno. A la derecha, con solo dos claves posibles (00 y 01), solo dos mensajes llegan a $c$ y los otros dos, con borde punteado, quedan descartados: el cifrado filtra información. Es el argumento de conteo de la demostración.* ([ver el diagrama](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-diagrama-2))

En términos de la [teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html): la incertidumbre de la clave debe ser al menos la del mensaje, $H(K) \geq H(M)$. Para mandar un archivo de 1 GB hacen falta 1 GB de clave aleatoria, compartida **antes** y en secreto, usada una sola vez y destruida. Pero si Alicia y Beto tuvieran un canal seguro para pasar esa clave, podrían pasar el mensaje por él. La libreta no resuelve el problema de la clave: lo traslada. Por eso se usa donde ese costo es aceptable (comunicaciones diplomáticas de poco volumen, enlaces entre dos puntos fijos) y no en una página con candado.

Todo lo demás del curso paga ese precio con otra moneda: acepta una definición **más débil** que el secreto perfecto, que baste contra atacantes realistas y que permita claves de 128 o 256 bits para mensajes de cualquier tamaño.

## Seguridad computacional: adversarios eficientes y ventaja despreciable

La definición de Shannon es demasiado exigente en dos puntos, y las dos concesiones son los dos ingredientes de la seguridad moderna:

1. **El adversario** (*adversary*) **es eficiente.** No se pide que nadie pueda romper el cifrado, sino que nadie pueda romperlo **con una cantidad de trabajo realista**. Un adversario con tiempo infinito siempre puede probar todas las claves.
2. **Puede ganar con una probabilidad minúscula.** Eva siempre puede adivinar la clave de 128 bits; lo que se pide es que la probabilidad sea tan pequeña como para ignorarla.

Hay dos maneras de formalizarlo, y las dos aparecen en los textos.

**Seguridad concreta** (*concrete security*). Un cifrado es $(t, \varepsilon)$-seguro si todo adversario que corre en tiempo a lo sumo $t$ tiene una ventaja de a lo sumo $\varepsilon$. Es lo que se usa para elegir parámetros: contra la búsqueda exhaustiva de una clave de $n$ bits, un buen cifrado puede aspirar a $\varepsilon \approx t/2^n$. La figura pone esas cantidades en tiempo.

*Diagrama: **Cuánto cuesta recorrer $2^n$ claves.** Cuatro filas con la escala de tiempo (logarítmica) a $10^{18}$ intentos por segundo, una cota muy generosa para el atacante: $2^{40}$ cabe en 1,1 microsegundos; $2^{64}$, en 18 segundos; $2^{80}$, en 14 días, y $2^{128}$, en unos 10,8 billones de años (unas 780 veces la edad del universo). Cada bit agregado duplica el trabajo del atacante.* ([ver el diagrama](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-diagrama-3))

**Seguridad asintótica** (*asymptotic security*). Para poder demostrar, se introduce un **parámetro de seguridad** $n$ (la longitud de la clave) y se mide cómo crecen las cosas con él. «Eficiente» es **tiempo polinomial probabilístico** en $n$ (la complejidad está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html)) y «probabilidad minúscula» es una función **despreciable** (*negligible*).

**Definición 2.4** (función despreciable). Una función $\varepsilon(n)$ es **despreciable** si, para todo polinomio $p$, existe un $N$ tal que $\varepsilon(n) < 1/p(n)$ para todo $n > N$. Es decir, decrece más rápido que el inverso de cualquier polinomio.

Son despreciables $2^{-n}$ y $2^{-\sqrt{n}}$. No lo es $1/n^{10}$, por grande que parezca el exponente. Las despreciables se cierran bajo la suma y bajo el producto por un polinomio: repetir un intento un número polinomial de veces no vuelve apreciable una probabilidad despreciable.

Las dos visiones se complementan: la asintótica permite **demostrar** y la concreta permite **elegir** el tamaño de la clave. Y en ambas la seguridad es una afirmación **condicional**: no se demuestra que nadie pueda romper el cifrado, se demuestra que romperlo exigiría resolver un problema que se supone difícil. De ese «se supone» trata la última sección. Recuerda también el [principio de Kerckhoffs](https://aaramirez.github.io/criptografia/01-cifrados-clasicos.html): el adversario conoce el algoritmo completo, y solo la clave es secreta.

## Generadores y funciones pseudoaleatorias

La libreta es perfecta pero exige una clave enorme. La idea que desatora todo: **estirar** una clave corta, de 128 bits, a una cadena larga que *parezca* aleatoria para cualquier adversario eficiente, y usar esa cadena como libreta.

Un **generador pseudoaleatorio** (*pseudorandom generator*, PRG) es una función determinista y eficiente $G : \{0,1\}^n \to \{0,1\}^{\ell(n)}$, con $\ell(n) > n$, tal que ningún **distinguidor** (*distinguisher*) eficiente $D$ nota la diferencia entre la salida de $G$ sobre una semilla al azar y una cadena de $\ell(n)$ bits verdaderamente al azar:

$$
\bigl|\Pr[D(G(s)) = 1] - \Pr[D(r) = 1]\bigr| \;\leq\; \mathrm{negl}(n),
$$

con $s$ uniforme en $\{0,1\}^n$ y $r$ uniforme en $\{0,1\}^{\ell(n)}$. La salida de $G$ **no** puede ser perfectamente aleatoria: solo hay $2^n$ salidas posibles entre $2^{\ell(n)}$ cadenas, y un distinguidor sin límite de tiempo probaría las $2^n$ semillas. La seguridad es solo computacional, y esa es la concesión.

Con un PRG se estira la libreta: $\mathsf{Enc}_k(m) = G(k) \oplus m$. Es un **cifrado de flujo** (*stream cipher*) y, con un PRG bueno, no se distingue de la libreta ante un adversario eficiente (se demuestra abajo). El [capítulo 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html) construye uno real, ChaCha20.

### Práctica (en la terminal): Un generador pseudoaleatorio es determinista: la misma semilla da siempre la misma salida

Vas a ver con Python (no hace falta instalar nada) que un PRG repite su salida si repites la semilla, y que por eso la semilla de una clave debe venir del sistema operativo y no de una cifra que alguien pueda adivinar. En macOS y Linux escribe `python3` donde dice `python`.

```
# Windows, macOS y Linux
python -c "import random; random.seed(7); print(random.getrandbits(64))"
python -c "import random; random.seed(7); print(random.getrandbits(64))"
python -c "import secrets; print(secrets.token_hex(8))"
python -c "import secrets; print(secrets.token_hex(8))"
```

1. Ejecuta las dos primeras líneas: anota los números. Con Python 3.12 salen `17485029721327973432` las dos veces.
2. Ejecuta las dos últimas: son 16 dígitos hexadecimales (64 bits) y cambian cada vez.

**Qué observar:** que `random` es un PRG de propósito general (Mersenne Twister): con la misma semilla repite la secuencia, y a partir de unas 600 salidas se puede predecir la siguiente, así que **no sirve para claves**. `secrets` pide bytes al generador del sistema operativo, que es un PRG con semilla de entropía real. La seguridad de todo PRG está en la semilla: si Eva la adivina, la salida entera es suya.

¿Existen los PRG? No se sabe de forma incondicional, pero Johan Håstad, Russell Impagliazzo, Leonid Levin y Michael Luby demostraron (en un artículo de 1999 en *SIAM Journal on Computing*) que **existen si y solo si existen las funciones de un solo sentido** (*one-way functions*), funciones fáciles de calcular y difíciles de invertir. Es la base mínima de casi toda la criptografía simétrica.

Un PRG da una cadena. Los cifrados reales necesitan algo más: una cadena enorme a la que se pueda **acceder en cualquier posición** con una clave corta. Eso es una función pseudoaleatoria.

Una **función pseudoaleatoria** (*pseudorandom function*, PRF) es una familia $F_k : \{0,1\}^n \to \{0,1\}^n$ indexada por una clave $k$. El distinguidor recibe acceso a una **caja negra** (un **oráculo**, *oracle*) que, ante una entrada $x$, responde o bien $F_k(x)$, o bien $f(x)$ con $f$ una **función verdaderamente aleatoria**. $F$ es una PRF si ningún distinguidor eficiente nota cuál de las dos cajas tiene.

> **Imagínalo así.** Una función verdaderamente aleatoria es un libro gigantesco con una respuesta al azar para cada pregunta posible. Nadie puede guardarlo: para entradas de 128 bits tendría $2^{128}$ páginas. Una PRF es un libro **diminuto** (la clave de 128 bits) con una receta para calcular cualquier página al vuelo, de tal manera que, preguntándole cuanto quiera, nadie logra distinguirlo del libro gigante.

Para ver el tamaño del salto: las funciones de 8 bits a 8 bits son $256^{256} = 2^{2048}$, y una clave de 128 bits elige entre solo $2^{128}$ de ellas. En un laboratorio se simula una función aleatoria «perezosa»: un diccionario que inventa la respuesta la primera vez que le preguntan y la recuerda.

Tres hechos para el resto del curso:

- **PRG y PRF son equivalentes** en poder: de un PRG se construye una PRF (Goldreich, Goldwasser y Micali, 1986, con un árbol de duplicaciones del PRG, por eso se le llama la construcción GGM).
- Un **cifrado de bloque** (*block cipher*) como **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado) se modela como una **permutación pseudoaleatoria** (*pseudorandom permutation*, PRP). La diferencia con una PRF es pequeña: el **lema de cambio** (*PRP/PRF switching lemma*) dice que ninguna secuencia de $q$ consultas distingue una permutación aleatoria de una función aleatoria con ventaja mayor que $q^2/2^{n+1}$. Con bloques de $n = 128$ bits y $q = 2^{40}$ consultas (16 TB), esa cota es $2^{80}/2^{129} = 2^{-49}$.
- **Ningún PRG ni PRF concreto se ha demostrado seguro.** AES y ChaCha20 son *supuestos*: se confía en ellos porque años de ataques de gente muy motivada no los han roto ([capítulo 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html)).

## Definiciones por juegos: indistinguibilidad ante texto elegido (IND-CPA y IND-CCA)

Ya se puede decir con precisión qué es un cifrado seguro cuando se usa muchas veces con la misma clave. La intuición, de Shafi Goldwasser y Silvio Micali («Probabilistic Encryption», 1984), es la **seguridad semántica** (*semantic security*): lo que Eva puede calcular del mensaje sabiendo el cifrado, puede calcularlo igual sin saberlo. Se demuestra equivalente a algo más fácil de manejar: **indistinguibilidad**. Se formula como un **juego** entre un retador y un adversario (la figura).

*Diagrama: **El juego IND-CPA** (*indistinguishability under chosen-plaintext attack*, indistinguibilidad ante ataque de texto claro elegido), **mensaje por mensaje.** A la izquierda el retador, que cifra; a la derecha el adversario (Eva). ① y ②: el adversario pide cifrados de mensajes a su elección y recibe cada cifrado. ③: manda dos mensajes $m_0$ y $m_1$ de la misma longitud. ④: el retador, que eligió un bit $b$ al azar, devuelve el desafío $c^* = \mathsf{Enc}_k(m_b)$. ⑤: el adversario puede seguir preguntando (la flecha punteada agrega, en IND-CCA (*indistinguishability under chosen-ciphertext attack*, indistinguibilidad ante ataque de texto cifrado elegido), preguntas de descifrado, con cualquier cifrado menos $c^*$). ⑥: apuesta $b'$ y gana si $b' = b$. A la derecha, la ventaja y por qué un cifrado determinista pierde siempre.* ([ver el diagrama](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-diagrama-4))

El **juego IND-CPA** funciona así:

1. El retador elige una clave $k$ y un bit $b \in \{0,1\}$ al azar, y los guarda en secreto.
2. El adversario puede pedir el cifrado $\mathsf{Enc}_k(m)$ de los mensajes que quiera, las veces que quiera: el **oráculo de cifrado**.
3. Entrega dos mensajes $m_0, m_1$ **de la misma longitud**. El retador responde con el **desafío** $c^* = \mathsf{Enc}_k(m_b)$.
4. El adversario puede seguir consultando el oráculo y, por último, apuesta un bit $b'$.

El adversario **gana** si $b' = b$. Adivinando acierta la mitad de las veces; lo que importa es cuánto más. Su **ventaja** (*advantage*) es

$$
\mathrm{Adv}_{\mathcal{A}} = \bigl|\,2\Pr[b' = b] - 1\,\bigr|.
$$

Un cifrado es **IND-CPA seguro** si todo adversario eficiente tiene una ventaja despreciable.

Cuatro observaciones sobre la definición:

- **¿Por qué dos mensajes y un bit?** Porque «Eva no aprende nada» es difícil de decir, y «Eva no logra decidir cuál de estos dos mensajes, que yo le elijo, está dentro del sobre» es un juego con un resultado claro. Si Eva aprendiera cualquier cosa del mensaje, la usaría para elegir $m_0$ y $m_1$ que se distingan por eso.
- **Los mensajes son de la misma longitud** porque ningún cifrado práctico oculta la longitud. La definición reconoce esa fuga y no la castiga.
- **Un cifrado determinista nunca es IND-CPA seguro.** El adversario pide $\mathsf{Enc}(m_0)$ al oráculo y lo compara con el desafío: si son iguales, $b' = 0$; si no, $b' = 1$. Gana siempre (ventaja 1). Esta es la razón de fondo para que todo cifrado con una clave reutilizada sea aleatorizado o lleve un **nonce** (*number used once*, número usado una sola vez), y la razón por la que **ECB** (*electronic codebook*, libro de códigos electrónico), que cifra bloques iguales con cifrados iguales, falla en el [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html).
- **El oráculo es la realidad, no una concesión.** En **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), Eva puede lograr que Alicia cifre texto elegido por ella; el ataque **BEAST** (*Browser Exploit Against SSL/TLS*) de 2011 lo hizo.

La versión más fuerte, **IND-CCA**, le da al adversario además un **oráculo de descifrado**: puede pedir el descifrado de cualquier cifrado, con una sola excepción, el desafío $c^*$. Moni Naor y Moti Yung la propusieron en 1990 (la versión en que el oráculo desaparece al recibir el desafío) y Charles Rackoff y Daniel Simon, en 1991, la versión en que se queda (IND-CCA2, la que se llama «IND-CCA» sin más). Modela a Malorie, que puede inyectar cifrados falsos y mirar cómo reacciona Beto: un error de relleno, un mensaje rechazado. La libreta, con ser perfecta, **no** es IND-CCA seguro, porque es maleable: Malorie cambia un bit del desafío, pide el descifrado del cifrado modificado (que no es $c^*$, así que se lo dan) y lee el mensaje con ese bit cambiado.

La jerarquía queda así: IND-CCA implica IND-CPA, que implica la seguridad contra un adversario que mira un solo cifrado. Lo que se exige hoy de cualquier cifrado nuevo es IND-CCA, que se consigue con **cifrado autenticado** (*authenticated encryption*, [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html)).

> **Laboratorio interactivo: El juego IND-CPA: juega de adversario contra tres esquemas y mira tu ventaja después de cien rondas**
>
> Con el esquema A, pulsa «Nueva ronda», pide «Oráculo: cifra m₀» y compara con c*; luego mira por qué no ocurre lo mismo con B. Con C, cambia m₁ para que tenga la misma paridad que m₀ (por ejemplo «Paga 400») y mira cómo desaparece la ventaja. Cambia a IND-CCA, pulsa «Oráculo: descifra c* con un bit cambiado» y mira que el oráculo, que no descifra c*, descifra casi c*: ahí cae B. Corre las 100 rondas y compara la ventaja con la línea de ruido 1/√n.
>
> F es una función pseudoaleatoria de juguete (un mezclador de 32 bits con la clave k fija dentro del laboratorio), suficiente para ver los ataques y no para proteger nada. La ventaja es Adv = |2·Pr[b′ = b] − 1|. Con 100 rondas, un adversario que adivina al azar tiene una ventaja de unos 0,1 solo por suerte (la línea punteada es 1/√n): para decir que un esquema es inseguro hace falta una ventaja claramente por encima. La semilla es fija: los mismos pasos dan siempre lo mismo.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-lab-2

> **En la práctica.** En una biblioteca real, el juego IND-CCA se ve como una regla de uso: la función de cifrado recibe un *nonce* que **tú** garantizas único (o que ella elige al azar) y la de descifrado **devuelve un error, y ningún texto**, si el cifrado fue alterado. Una API que descifra datos modificados y los entrega es la que Malorie usa como oráculo.

## Demostraciones por reducción: si rompes esto, resuelves aquello

Una definición dice qué es seguro; una **demostración por reducción** (*security reduction*) dice por qué. El modelo, que se repite en todo el curso, es una demostración por contradicción en cuatro pasos:

1. Se **supone** que un problema $P$ es difícil (por ejemplo, que $G$ es un PRG).
2. Se supone, para llegar a una contradicción, que un adversario eficiente $\mathcal{A}$ rompe el cifrado $\Pi$ construido con $P$, con ventaja $\delta$.
3. Se construye un algoritmo eficiente $\mathcal{B}$ que **usa a $\mathcal{A}$ como subrutina**, le hace creer que juega contra $\Pi$ y, con la ayuda de $\mathcal{A}$, resuelve $P$ con una ventaja relacionada con $\delta$.
4. Como $P$ es difícil, $\delta$ debe ser despreciable.

No hay que confundirla con las reducciones de la [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html), que transforman una *instancia* de un problema en una de otro en el peor caso. Aquí el algoritmo $\mathcal{B}$ es probabilístico, **simula** para $\mathcal{A}$ un entorno en el que se comporte como en el juego real, y lo que se conserva es la **ventaja**, no la respuesta exacta. Comparten la idea («si resuelves este, resuelves aquel») y poco más.

**Teorema 2.5** (un PRG da un cifrado seguro ante un espía). Si $G$ es un PRG, el cifrado de flujo $\mathsf{Enc}_k(m) = G(k) \oplus m$ es seguro ante un adversario que ve un solo cifrado: ninguno eficiente gana el juego con ventaja no despreciable. Más exactamente, para todo adversario $\mathcal{A}$ existe un distinguidor $\mathcal{D}$ de casi el mismo costo con $\mathrm{Adv}_{\mathcal{A}} = 2\,\mathrm{Adv}^{\mathrm{PRG}}_{\mathcal{D}}$.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#c2-flujo).** Sea $\mathcal{A}$ un adversario que gana el juego con probabilidad $\tfrac12 + \delta$. Se arma $\mathcal{D}$ (la figura siguiente). Recibe una cadena $y$ de $|m|$ bits que, sin que $\mathcal{D}$ lo sepa, es $G(s)$ o es uniforme. $\mathcal{D}$ corre $\mathcal{A}$ hasta que este entrega $m_0, m_1$, elige $b$ al azar, entrega a $\mathcal{A}$ el desafío $c^* = y \oplus m_b$ y espera la apuesta $b'$. Responde «es $G$» si $b' = b$ y «es aleatoria» en caso contrario.

- Si $y = G(s)$, $\mathcal{A}$ ve exactamente el juego real, así que $\Pr[b' = b] = \tfrac12 + \delta$.
- Si $y$ es uniforme, $c^* = y \oplus m_b$ es una **libreta de un solo uso**, que por el teorema de la primera sección no contiene información sobre $b$: $\Pr[b' = b] = \tfrac12$.

La ventaja de $\mathcal{D}$ contra $G$ es $\bigl|(\tfrac12 + \delta) - \tfrac12\bigr| = \delta$. Como $G$ es un PRG, $\delta$ es despreciable.

∎

*Diagrama: **La reducción del teorema, pieza por pieza.** Tres columnas. A la izquierda, el retador del PRG, que entrega a $\mathcal{D}$ una cadena $y$ que vale $G(s)$ o es uniforme. En el centro, el distinguidor $\mathcal{D}$, que **nosotros** construimos: espera los mensajes de $\mathcal{A}$, arma el desafío $c^* = y \oplus m_b$, se lo pasa y traduce su apuesta en un veredicto. A la derecha, el adversario $\mathcal{A}$, que cree jugar contra el cifrado de flujo. Abajo, el análisis de los dos casos: con $y = G(s)$ gana con $\tfrac12 + \delta$ y con $y$ uniforme (una libreta de un solo uso) con exactamente $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#02-diagrama-5))

La misma técnica con el esquema B del laboratorio (el cifrado con *nonce* aleatorio) da el teorema que justifica el modo **CTR** (*counter*, contador) del capítulo 4:

**Teorema 2.6** (PRF con nonce aleatorio es IND-CPA). Si $F$ es una PRF sobre bloques de $n$ bits, el cifrado $\mathsf{Enc}_k(m) = (r,\; F_k(r) \oplus m)$, con $r$ uniforme en $\{0,1\}^n$, tiene, para todo adversario $\mathcal{A}$ que hace $q$ consultas al oráculo, $\mathrm{Adv}_{\mathcal{A}} \leq 2\,\varepsilon_F + 2q/2^n$, donde $\varepsilon_F$ es la ventaja de un distinguidor $\mathcal{D}$ de PRF de costo parecido al de $\mathcal{A}$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html#c2-nonce).** Se construye $\mathcal{D}$, con una caja negra $O$ que es $F_k$ o una función aleatoria $f$. $\mathcal{D}$ corre $\mathcal{A}$ y responde cada consulta $m$ con $(r, O(r) \oplus m)$ para un $r$ nuevo al azar. Para el desafío, elige $b$, un $r^*$ al azar, y entrega $(r^*, O(r^*) \oplus m_b)$. Responde 1 si $b' = b$.

Si $O = F_k$, $\mathcal{A}$ juega el juego real: $\Pr[\mathcal{D} = 1] = \tfrac12 + \delta$. Si $O = f$ y $r^*$ no apareció en ninguna consulta anterior, $f(r^*)$ es uniforme e independiente de lo anterior y el desafío es una libreta de un solo uso: $\mathcal{A}$ acierta con probabilidad exactamente $\tfrac12$. El *nonce* del desafío coincide con alguno de los $q$ anteriores con probabilidad a lo sumo $q/2^n$, así que $\Pr[\mathcal{D} = 1 \mid O = f] \leq \tfrac12 + q/2^n$. Restando, $\delta \leq \varepsilon_F + q/2^n$, y la ventaja del juego es $2\delta$.

∎

Fíjate en el término $q/2^n$: es el costo del *nonce* aleatorio. Con $n = 64$ y $q = 2^{32}$ consultas, vale $2^{-32}$; con $n = 128$ desaparece. La demostración enseña qué pasa si el *nonce* se repite: en el caso aleatorio, el desafío ya no es una libreta nueva y la cota se rompe. Es el error que el capítulo 4 mostrará sobre CTR.

Dos lecciones. **Se demuestra «si… entonces»**: la conclusión es tan sólida como el supuesto. Y **la cota importa**: una reducción que pierde un factor enorme (por ejemplo $q^2$) obliga a usar claves más largas para el mismo nivel de seguridad.

## Supuestos de dureza y el vínculo con P frente a NP (la complejidad está en Teoría de la computación)

Toda la seguridad demostrable es condicional a **supuestos de dureza** (*hardness assumptions*): problemas que se creen difíciles porque nadie ha logrado resolverlos con eficiencia. Los del curso:

| Supuesto | Dónde se usa |
|---|---|
| Existen funciones de un solo sentido | la base de todo (PRG, PRF, firmas) |
| AES es una permutación pseudoaleatoria; ChaCha20, una PRF | [capítulo 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html) y los modos del [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html) |
| SHA-256 resiste colisiones | [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html) |
| El logaritmo discreto y Diffie-Hellman son difíciles | [capítulos 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html) y [8](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html) |
| La factorización es difícil | [capítulo 7](https://aaramirez.github.io/criptografia/07-rsa.html) |
| El problema de aprendizaje con errores (**LWE**, *learning with errors*) es difícil | [capítulo 12](https://aaramirez.github.io/criptografia/12-poscuantica.html) |

Cada supuesto es una apuesta, y de dos tipos: unos tienen respaldo teórico y otros solo la prueba del tiempo. Los que se rompen dejan un rastro: el cifrado de mochila de Merkle y Hellman cayó en 1982 ante un ataque de Adi Shamir, y **SIDH** (*supersingular isogeny Diffie-Hellman*, Diffie-Hellman con isogenias supersingulares), un candidato poscuántico que había llegado a la cuarta ronda del concurso del **NIST** (*National Institute of Standards and Technology*, instituto de estándares de Estados Unidos), ante un ataque de Wouter Castryck y Thomas Decru en 2022. Por eso se confía más en lo que ha sido atacado por más tiempo y por más gente, y por eso el principio de Kerckhoffs se aplica también a los problemas: los buenos supuestos son públicos.

¿Qué tiene que ver esto con **P frente a NP**? Mucho, y hay que decirlo con cuidado. Si $\mathrm{P} = \mathrm{NP}$, no existen las funciones de un solo sentido: invertir $f$ es encontrar un $x$ con $f(x) = y$, un problema en NP, y se resolvería en tiempo polinomial. Sin ellas, ni PRG, ni PRF, ni firmas, ni ningún cifrado con clave más corta que el mensaje: solo quedaría la libreta. Es decir, la criptografía moderna **exige** $\mathrm{P} \neq \mathrm{NP}$.

La inversa no se sabe, y es el punto sutil. $\mathrm{P} \neq \mathrm{NP}$ dice que **algún** problema de NP es difícil en el **peor caso**: hay instancias muy malas. La criptografía necesita problemas difíciles en el **caso promedio**: que una instancia generada al azar y con una trampilla conocida solo por el defensor sea difícil. Los problemas NP-completos clásicos (coloreo de grafos, **SAT**: *Boolean satisfiability*, satisfacibilidad booleana) suelen ser fáciles en la mayoría de sus instancias, y los problemas con que se hace criptografía (factorizar, el logaritmo discreto) ni siquiera se sabe si son NP-completos; se cree que no. En 1995, Russell Impagliazzo describió cinco mundos posibles, de uno donde P = NP y la criptografía es imposible, a otro donde existe la criptografía de clave pública; no sabemos en cuál vivimos. Más en [P y NP](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html) y [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html).

El patrón de todo el curso: **se define la seguridad con un juego, se identifica el problema difícil que la sostiene y se demuestra con una reducción que, si se gana el juego, se resuelve el problema.**

## La idea clave

**Seguridad es una definición precisa más una demostración.** El **secreto perfecto** de Shannon dice que el cifrado no cambia lo que Eva sabe, se logra con la libreta de un solo uso (clave uniforme, tan larga como el mensaje y usada una vez) y no se puede mejorar: exige $|\mathcal{K}| \geq |\mathcal{M}|$. Para claves cortas se relaja a la **seguridad computacional**: adversarios eficientes y ventaja despreciable. Se construye con **PRG** y **PRF**, se define con un **juego** (**IND-CPA**, y **IND-CCA** si Malorie puede inyectar cifrados) y se demuestra con una **reducción** que convierte un adversario en un distinguidor, de modo que romper el cifrado sería tan difícil como el problema supuesto. Ningún supuesto se ha demostrado, y la criptografía exige $\mathrm{P} \neq \mathrm{NP}$ como mínimo. Y la libreta, la mejor del mundo, cae en cuanto se reutiliza.

## Pruébate

### Pruébate

- **Un cifrado de 3 bits usa una clave de 2 bits. ¿Puede tener secreto perfecto?**
  Respuesta: No. Hay $|\mathcal{K}| = 4$ claves y $|\mathcal{M}| = 8$ mensajes, y el teorema de Shannon exige $|\mathcal{K}| \geq |\mathcal{M}|$. Dado un cifrado $c$, solo 4 mensajes son alcanzables y Eva descarta los otros 4.
- **Alicia cifra $m_1$ y $m_2$ con la misma libreta y Eva ve $c_1$ y $c_2$. ¿Qué calcula Eva y qué le dice?**
  Respuesta: $c_1 \oplus c_2 = m_1 \oplus m_2$: la clave se cancela. Con una pista de lo que dice uno de los mensajes (« A LAS NUEVE ») lee el trozo correspondiente del otro. Los espacios y las palabras comunes dan las pistas.
- **¿Es despreciable la función $1/n^{100}$? ¿Y $2^{-(\log_2 n)^2}$?**
  Respuesta: $1/n^{100}$ no: con el polinomio $p(n) = n^{101}$ nunca es menor que $1/p(n)$. $2^{-(\log_2 n)^2} = n^{-\log_2 n}$ **sí**: para cualquier $c$ fijo, en cuanto $\log_2 n > c$ queda por debajo de $1/n^c$. Despreciable significa que le gana a *todo* inverso de polinomio para $n$ grande, no que sea pequeña para el $n$ de hoy.
- **¿Por qué ningún cifrado determinista es IND-CPA seguro?**
  Respuesta: Porque el adversario pide $\mathsf{Enc}(m_0)$ al oráculo y lo compara con el desafío $c^*$. Si son iguales, apuesta 0; si no, 1. Acierta siempre, con ventaja 1.
- **¿Qué diferencia hay entre IND-CPA e IND-CCA y qué esquema de este capítulo cae en la segunda?**
  Respuesta: En IND-CCA el adversario también pide descifrados (menos el del desafío). La libreta, y cualquier esquema maleable como el B del laboratorio, cae: cambia un bit de $c^*$, pide el descifrado y lo deshace. Por eso hace falta autenticar (capítulo 4).
- **En la demostración del teorema del PRG, ¿qué pasa si el distinguidor $\mathcal{D}$ recibe una cadena aleatoria $y$?**
  Respuesta: El desafío $y \oplus m_b$ es una libreta de un solo uso y $\mathcal{A}$ acierta con probabilidad exactamente $\tfrac12$. La ventaja de $\mathcal{D}$ sale entonces de lo que $\mathcal{A}$ gana de más cuando $y = G(s)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La seguridad semántica se definió con un predictor y la indistinguibilidad con un adversario que adivina un bit: ¿cómo se convierte uno en otro en la demostración de equivalencia?
   Pista: busca «semantic security equivalent indistinguishability proof».
2. ¿Qué son los «cinco mundos» de Impagliazzo (Algorithmica, Heuristica, Pessiland, Minicrypt y Cryptomania)?
   Pista: busca «Impagliazzo a personal view of average-case complexity».
3. ¿Qué dice el **modelo del oráculo aleatorio** y por qué algunas demostraciones lo usan y otras lo evitan?
   Pista: busca «random oracle model Bellare Rogaway 1993».
4. En la construcción GGM, ¿por qué la demostración usa un argumento **híbrido** y cuánta ventaja se pierde con cada nivel del árbol?
   Pista: busca «GGM construction hybrid argument security loss».
5. ¿Qué es el **bit duro de Goldreich y Levin** y cómo convierte una función de un solo sentido en un bit que ningún adversario predice?
   Pista: busca «Goldreich-Levin hard-core bit theorem».

## Para saber más

### Para saber más

- [Shannon: «Communication Theory of Secrecy Systems» (1949)](https://archive.org/details/bstj28-4-656) · el artículo donde se define el secreto perfecto, en inglés
- [Katz y Lindell: Introduction to Modern Cryptography](https://www.cs.umd.edu/~jkatz/imc.html) · el libro de texto de referencia del enfoque por definiciones y reducciones, en inglés
- [Boneh y Shoup: A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · gratuito en línea; los capítulos 2 a 5 cubren este tema, en inglés
- [Goldwasser y Micali: «Probabilistic Encryption» (1984)](https://doi.org/10.1016/0022-0000%2884%2990070-9) · el origen de la seguridad semántica y la indistinguibilidad, en inglés
- [Impagliazzo: «A Personal View of Average-Case Complexity»](https://cseweb.ucsd.edu/~russell/average.ps) · los cinco mundos, en inglés
- [Venona, en Wikipedia](https://en.wikipedia.org/wiki/Venona_project) · el caso de las libretas reutilizadas, en inglés
- [Boneh: curso «Cryptography I»](https://www.coursera.org/learn/crypto) · videos de las primeras semanas sobre libreta, PRG y seguridad semántica; el curso es gratuito pero pide cuenta, en inglés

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

---

# Modos de operación y cifrado autenticado

*El capítulo 3 dejó a Alicia con una pieza: una permutación de 16 bytes que, con una llave, parece aleatoria. Su mensaje «Paga $100 a Beto» mide exactamente 16 bytes, un bloque de AES. Los mensajes de verdad miden kilobytes, y la forma de repartirlos entre bloques decide si el cifrado filtra patrones, si se puede romper preguntando solo «¿el relleno es válido?» o si Malorie puede cambiar un 1 por un 9 sin conocer la llave. Este capítulo le da al mensaje confidencialidad de cualquier largo y descubre que cifrar no basta: hace falta autenticar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/04-modos-de-operacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## ECB y el pingüino que se sigue viendo

El [capítulo 3](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html) construyó **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado): una función que toma una llave $K$ y un bloque de 16 bytes y devuelve otro bloque de 16 bytes, invertible, que sin la llave parece al azar. Eso es un **cifrado de bloque** (*block cipher*), y solo sabe hacer una cosa: transformar bloques de exactamente 16 bytes. Para cifrar un correo, una foto o un archivo hay que decidir cómo se parte el mensaje y cómo se combinan los bloques. Esa decisión es un **modo de operación** (*mode of operation*). El NIST (*National Institute of Standards and Technology*, de EE. UU.) definió los primeros cinco en [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (*Special Publication*, publicación especial), de 2001: **ECB** (*Electronic Codebook*, libro de códigos electrónico), **CBC** (*Cipher Block Chaining*, encadenamiento de bloques cifrados), **CFB** (*Cipher Feedback*, realimentación del cifrado), **OFB** (*Output Feedback*, realimentación de la salida) y **CTR** (*Counter*, contador).

> **Imagínalo así.** Piensa en un libro de códigos de los antiguos: cada palabra se reemplaza siempre por el mismo código. Si en un telegrama aparece tres veces el código 4871, quien lo intercepta no sabe qué significa, pero sí sabe que las tres palabras son la misma. Y cuando por otra vía descubre que el 4871 es «ataque», lo ha descubierto en todos los telegramas de la historia.

El modo más simple es exactamente ese libro de códigos. **ECB** cifra cada bloque por separado con la misma llave: $C_i = E_K(P_i)$. Es determinista y paralelizable, y es un error en casi cualquier uso, porque **bloques de texto claro iguales dan bloques cifrados iguales**. Con el mensaje de Alicia no se nota, porque cabe en un bloque. Con el mismo bloque repetido dos veces, con AES-128 y la llave `000102…0f`, sale `cc5e5063f9e1b8f3b5d0c3077fff2970` las dos veces: Eva ve que los dos bloques coinciden sin saber nada de la llave.

*Diagrama: **ECB: cada bloque por su cuenta.** Tres bloques de ejemplo con AES-128 y la llave `000102…0f`: el primero y el tercero son el mismo texto, `Paga $100 a Beto`, y producen el mismo bloque cifrado (`cc5e5063…`); el segundo, `Paga $900 a Beto`, produce otro. Nada mezcla un bloque con otro, y esa es toda la falla.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-1))

La falla es mucho más visible en una imagen, donde las zonas lisas generan miles de bloques idénticos. En el laboratorio cifras la misma imagen con tres modos y comparas lo que Eva ve: con ECB sobrevive la silueta, con CBC y CTR queda ruido. Una imagen de 128 × 128 con un byte por píxel son 1.024 bloques de AES, y con ECB hay solo 136 distintos.

> **Laboratorio interactivo: El pingüino: cifra una imagen con ECB, CBC y CTR y compara lo que queda visible**
>
> Cambia entre ECB, CBC y CTR y mira la imagen cifrada y el número de bloques distintos (con ECB, 136 de 1.024; con CBC y CTR, 1.024 de 1.024). Cambia la llave o el **IV** (*initialization vector*, vector de inicialización; se explica en la sección siguiente) y comprueba que la silueta de ECB no desaparece: depende del modo, no de la llave. Luego invierte un solo píxel del original y mira cuántos bytes cambian en cada modo.
>
> Cada fila de la imagen mide 128 bytes, o sea 8 bloques de AES de 16 bytes. Con ECB, dos bloques iguales de la imagen (por ejemplo, 16 píxeles seguidos de fondo) dan dos bloques iguales de texto cifrado, y la silueta sobrevive. Con CBC cada bloque se mezcla con el cifrado del anterior y con CTR cada bloque se mezcla con un contador distinto: el resultado parece ruido. El AES del laboratorio está escrito aquí mismo y se comprueba contra el vector de prueba del FIPS 197. Esto es para entender: en un programa real se usa una biblioteca revisada.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-lab-1

Que ECB no oculte la igualdad es una falla de definición, no solo de dibujo. Un cifrado determinista no puede ser seguro frente al juego **IND-CPA** (*indistinguishability under chosen-plaintext attack*, indistinguibilidad ante texto claro elegido) del [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html): el adversario manda dos mensajes, uno con dos bloques iguales y otro con bloques distintos, y distingue cuál le cifraron con solo mirar si los bloques del cifrado coinciden. Ventaja casi total. Y hay ataques más activos: si Malorie puede pedir que se cifre un texto suyo seguido de un secreto, el reto 12 de Cryptopals («*Byte-at-a-time ECB decryption*») descifra el secreto byte a byte probando un carácter por vez. Por eso ECB no se usa para nada que no sea un solo bloque aleatorio, y las interfaces de alto nivel de las bibliotecas modernas ni siquiera lo ofrecen.

### Práctica (en la terminal): Compara ECB y CBC con la biblioteca `cryptography` de Python

Vas a cifrar dos bloques idénticos con AES y mirar si el resultado se repite. Trabaja en tu carpeta `cripto` con su entorno virtual (si ya lo creaste, solo actívalo y salta la instalación). Las llaves de estas prácticas (AES-128, `00` a `0f`) no son la del capítulo 3 (AES-256, `00` a `1f`): no mezcles sus archivos. En producción se usa una biblioteca revisada como esta, nunca un AES escrito a mano.

```
# Windows (PowerShell)
Set-Location $HOME\cripto
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install cryptography

# macOS y Linux
cd ~/cripto
python3 -m venv .venv
source .venv/bin/activate
pip install cryptography
```

Guarda este programa como `ecb.py` en esa carpeta:

```
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
import os

llave = bytes(range(16))            # 00 01 02 ... 0f, solo para el ejemplo
mensaje = b"Paga $100 a Beto" * 2   # dos bloques idénticos de 16 bytes

def bloques(c):
    return [c[i:i + 16].hex() for i in range(0, len(c), 16)]

e = Cipher(algorithms.AES(llave), modes.ECB()).encryptor()
print("ECB:", bloques(e.update(mensaje) + e.finalize()))

iv = os.urandom(16)
e = Cipher(algorithms.AES(llave), modes.CBC(iv)).encryptor()
print("CBC:", bloques(e.update(mensaje) + e.finalize()))
```

```
python ecb.py
```

**Qué observar:** con ECB los dos bloques de salida son idénticos (`cc5e5063f9e1b8f3b5d0c3077fff2970` repetido). Con CBC los dos bloques son distintos aunque el texto claro sea el mismo, y cambian en cada ejecución porque el IV es aleatorio. En Windows, si `python` no existe, usa `py`.

## CBC, el vector de inicialización y el relleno

Para que un bloque no pueda repetirse, hay que mezclarlo con algo que cambie. **CBC** mezcla cada bloque de texto claro con el bloque cifrado anterior, con un **XOR** (*exclusive or*, o exclusivo: suma cada par de bits sin acarreo), antes de pasarlo por AES:

$$
C_i = E_K(P_i \oplus C_{i-1}), \qquad C_0 = IV, \qquad P_i = D_K(C_i) \oplus C_{i-1}.
$$

El primer bloque no tiene anterior, y por eso lleva un **vector de inicialización**, el IV: un bloque que se elige al cifrar y viaja junto al mensaje. No es secreto, pero sí tiene que ser **impredecible**: aleatorio, distinto en cada mensaje. Si Eva puede adivinar el IV del próximo mensaje, puede armar un bloque que confirme una sospecha sobre un mensaje anterior; esa fue la idea del ataque BEAST (*Browser Exploit Against SSL/TLS*) contra **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) 1.0 en 2011, donde el «IV» del registro siguiente era el último bloque cifrado del anterior, que Eva ya había visto. TLS 1.1 lo corrigió con un IV explícito por registro.

*Diagrama: **CBC, cifrar y descifrar.** Arriba, cada bloque de texto claro se combina con XOR con el cifrado del bloque anterior (el primero, con el IV) y pasa por AES con la llave $K$. Abajo, el camino inverso: cada cifrado pasa por AES al revés y se combina con el cifrado anterior. Las flechas rojas son la cadena que hace que dos bloques iguales ya no den cifrados iguales.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-2))

CBC tiene dos propiedades que más tarde importan. Cifrar es secuencial (cada bloque necesita el cifrado del anterior), pero descifrar se puede hacer en paralelo, porque cada $P_i$ solo usa $C_i$ y $C_{i-1}$, ambos ya conocidos. Y la propagación de errores es muy específica: si cambia un bit de $C_i$, el bloque $P_i$ sale completamente revuelto (AES lo trata como entrada nueva) y el bloque siguiente $P_{i+1}$ sale idéntico salvo por **ese mismo bit** cambiado. Tener un bit de salida que Malorie controla con precisión, a costa de destrozar el bloque anterior, es lo que usan los ataques de las secciones 3 y 6.

El otro problema es el largo. CBC trabaja con bloques completos, así que el mensaje se completa con un **relleno** (*padding*). El estándar de facto es **PKCS#7** (*Public-Key Cryptography Standards*, estándares de criptografía de clave pública; [RFC 5652](https://www.rfc-editor.org/rfc/rfc5652), de la serie *Request for Comments* de Internet, §6.3): si faltan $n$ bytes para completar el bloque, se agregan $n$ bytes con el valor $n$ (`01`, `02 02`, `03 03 03`…). Se agrega siempre, incluso cuando el mensaje ya mide un múltiplo de 16: el último byte debe poder leerse sin ambigüedad. `Paga $100 a Beto` mide 16 bytes, así que lleva detrás un bloque completo de relleno, 16 bytes con el valor `10`, y el cifrado en CBC mide 32 bytes más el IV.

## El ataque de oráculo de relleno (Vaudenay, 2002)

Al descifrar, el receptor mira el último byte, comprueba que el relleno sea válido y lo quita. Hasta ahí, parece una tarea de limpieza. Serge Vaudenay publicó en 2002 ([«Security Flaws Induced by CBC Padding», Eurocrypt 2002](https://link.springer.com/chapter/10.1007/3-540-46035-7_35)) que, si un atacante puede saber si el relleno de un mensaje de su elección fue válido, puede descifrar cualquier bloque sin la llave.

> **Imagínalo así.** Un oficinista revisa los formularios que le llegan y rechaza unos con «firma ilegible» y otros con «datos incorrectos». No te dice qué dice el formulario de nadie. Pero si los dos mensajes de error suenan distinto, puedes ir fabricando formularios cada vez más parecidos a uno ajeno y preguntar, uno por uno, «¿ahora la firma sí se lee?». Cada respuesta te dice un poco; juntas te dicen todo el contenido. Ese oficinista es el **oráculo** (*oracle*): cualquier pieza de un sistema que responde, con un solo bit, una pregunta sobre un secreto.

El truco aprovecha la fórmula de descifrado: $P_i = I_i \oplus C_{i-1}$, donde $I_i = D_K(C_i)$ es el **estado intermedio** que solo se conoce con la llave. Malorie quiere descubrir $I$ para el bloque $C$ que interceptó; el texto claro entonces es $I$ combinado con el bloque anterior real. Para eso envía al servidor un par (bloque anterior falso $C'$, bloque real $C$) y mira si el relleno de $P' = I \oplus C'$ es válido:

1. Pone en $C'$ todo ceros y prueba los 256 valores $g$ del último byte. Para exactamente uno, $I_{15} \oplus g = \texttt{01}$, el relleno es válido y el servidor lo dice. Entonces $I_{15} = g \oplus \texttt{01}$, y el último byte del texto claro es $I_{15}$ combinado con el último byte del bloque anterior **real**.
2. Para el penúltimo byte, fija el último byte de $C'$ en $I_{15} \oplus \texttt{02}$ (así el final de $P'$ es `02`), prueba los 256 valores del byte 14 hasta que el relleno `02 02` sea válido, y deduce $I_{14}$.
3. Repite hasta el byte 0. Con un bloque de 16 bytes, son a lo sumo $16 \times 256 = 4.096$ consultas en vez de las $2^{128}$ de la fuerza bruta.

(Hay un detalle fino en el paso 1: si el penúltimo byte de $P'$ resulta ser `02`, el valor $g$ que da `02` en el último byte también produce un relleno válido. Se descarta cambiando el byte 14 de $C'$ y repitiendo la consulta.)

*Diagrama: **El oráculo de relleno, consulta a consulta.** Malorie manda al servidor de Beto un bloque anterior falso (ceros y un valor de prueba $g$ al final) y el bloque cifrado real. El servidor descifra y responde, directa o indirectamente, si el relleno era válido. De 256 valores, 255 dan «inválido» y uno «válido»; ese uno revela el último byte del estado intermedio, y con el bloque anterior real, el del texto claro. Se repite hacia la izquierda con `02 02`, `03 03 03`… hasta el byte 0.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-3))

Lo que importa es qué cuenta como «oráculo». Un mensaje de error distinto, un código **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) 500 en vez de 403, o simplemente una respuesta que tarda unos microsegundos más cuando el relleno es válido: todas son una diferencia observable. Duong y Rizzo mostraron en 2010 que el *framework* web ASP.NET tenía un oráculo así en sus cookies y parámetros cifrados, y llegaron a descargar el archivo de configuración de aplicaciones reales ([MS10-070](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-070), **CVE**-2010-3332, de *Common Vulnerabilities and Exposures*, el catálogo público de vulnerabilidades). En 2013, el ataque *Lucky Thirteen* (AlFardan y Paterson) recuperó texto de TLS a partir de diferencias de tiempo de unos pocos microsegundos al verificar el **MAC** (*Message Authentication Code*, código de autenticación de mensaje, la etiqueta del capítulo 5), y en 2014 **POODLE** (*Padding Oracle On Downgraded Legacy Encryption*) explotó que **SSL** 3.0 (*Secure Sockets Layer*, capa de conexión segura, el antecesor de TLS) no cubre el relleno con el MAC. TLS 1.3 eliminó todas las suites CBC.

> **Laboratorio interactivo: Oráculo de relleno: descifra un mensaje CBC byte a byte preguntando solo si el relleno es válido**
>
> Malorie ataca el bloque `Paga $100 a Beto` sin conocer la llave del servidor. Pulsa «Una consulta» para ver una consulta a la vez, «Terminar este byte» para completar una posición y «Descifrar el bloque» para ver el total (con estos datos son 3.054 consultas para el bloque 1 y 2.259 para el bloque de relleno). Mira cómo la tabla se llena de derecha a izquierda y cuántas consultas gasta cada posición. Después cambia el servidor al que verifica una etiqueta (MAC) antes de mirar el relleno: Malorie ya no aprende nada.
>
> El servidor de Beto descifra con la llave `clave-del-server` (que Malorie no conoce), mira solo si el relleno PKCS#7 del último bloque es válido y responde «sí» o «no». Con eso basta: Malorie arma bloques «anteriores» falsos y deduce el estado intermedio `I = D(C)` de AES byte por byte; el texto claro es `P = I ⊕ anterior`, con el bloque anterior verdadero. Aquí el IV es `b0b1…bf` y el mensaje es `Paga $100 a Beto`, de 16 bytes: PKCS#7 le agrega un bloque entero de relleno (`10` repetido 16 veces). La llamada al servidor es una simulación local: Malorie ataca solo el esquema de juguete de este laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-lab-2

Observa dos cosas en el laboratorio. La primera, que el costo es **lineal**, no exponencial: 16 bytes × hasta 256 valores. La segunda, que la defensa no está en esconder el mensaje de error, sino en **no descifrar** nada que no haya pasado una verificación de autenticidad. Si el servidor comprueba un MAC sobre el cifrado antes de tocar el relleno (cifrar y luego autenticar), todo bloque falsificado se rechaza igual, y no hay oráculo que consultar.

### Práctica (en la terminal): Resuelve el reto 17 de Cryptopals: el oráculo de relleno de CBC

El reto [«The CBC padding oracle»](https://cryptopals.com/sets/3/challenges/17), del conjunto 3, no pide cuenta ni registro. Tú escribes el servidor de juguete (cifrar y un oráculo que solo dice «relleno válido: sí o no») y el atacante que descifra con él. Guarda las diez cadenas en base64 que da la página, una por línea, en `textos17.txt`. Este esqueleto del lado del servidor, `oraculo.py`, usa la biblioteca `cryptography`; el ataque es lo que escribes tú, siguiendo los pasos de esta sección. Con el entorno virtual activo (el de la práctica anterior), guarda este archivo como `oraculo.py`:

```
import base64
import os
import random

from cryptography.hazmat.primitives import padding
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

LLAVE = os.urandom(16)
TEXTOS = [base64.b64decode(s) for s in open("textos17.txt").read().split()]

def cifrar():
    """Elige uno de los textos al azar y devuelve (iv, cifrado)."""
    texto = random.choice(TEXTOS)
    relleno = padding.PKCS7(128).padder()
    claro = relleno.update(texto) + relleno.finalize()
    iv = os.urandom(16)
    e = Cipher(algorithms.AES(LLAVE), modes.CBC(iv)).encryptor()
    return iv, e.update(claro) + e.finalize()

def oraculo(iv, cifrado):
    """True si el relleno PKCS#7 es válido al descifrar; es lo único que el atacante ve."""
    d = Cipher(algorithms.AES(LLAVE), modes.CBC(iv)).decryptor()
    claro = d.update(cifrado) + d.finalize()
    try:
        u = padding.PKCS7(128).unpadder()
        u.update(claro)
        u.finalize()
        return True
    except ValueError:
        return False
```

Escribe `atacar(iv, cifrado)`, que solo puede llamar a `oraculo`, y haz que cuente cuántas consultas gasta por byte y en total. Guárdalo en `ataque17.py`, junto a `oraculo.py`, con esta estructura:

```
from oraculo import cifrar, oraculo

def atacar(iv, cifrado):
    ...  # tu código: solo puede llamar a oraculo(iv_falso, bloque)

iv, c = cifrar()
print(atacar(iv, c))
```

Corre el ataque (en Windows, si `python` no existe, usa `py`):

```
python ataque17.py
```

Cuando descifres el primer bloque, comprueba que sale una de las diez frases (los renglones empiezan por `000000`…).

**Qué observar:** la cantidad de consultas por byte. Con valores probados de 0 a 255 deberías ver unas 128 de media (el máximo es 256, más una consulta de comprobación en el último byte), y un total de unos 2.000 por bloque: el mismo orden que mide el laboratorio. Si tu atacante se atasca justo en el último byte, es el falso positivo `02 02` del detalle de arriba.

## CTR: el cifrado de bloque convertido en cifrado de flujo

El oráculo, el relleno y la secuencialidad nacen de un mismo origen: en CBC el texto claro **entra** a AES. **CTR** da la vuelta a la idea: AES nunca ve el mensaje. Cifra un contador que crece y usa el resultado como una **clave de flujo** (*keystream*) que se combina con el texto claro con un XOR, igual que el cifrado de flujo del capítulo 3, solo que con AES de generador:

$$
C_i = P_i \oplus E_K(N \,\|\, i).
$$

> **Imagínalo así.** Imagina una imprenta que fabrica una página de ruido distinta por cada número de página que le das: la página 0, la 1, la 2. Para ocultar un mensaje le pones encima, letra por letra, la página de ruido correspondiente. Quien tenga la imprenta y el número de página, reimprime el ruido y lo quita. Quien no la tenga ve solo ruido.

$N$ es el *nonce* (*number used once*, número que se usa una sola vez): un valor, único por cada mensaje y cada llave, que se junta con un contador de bloques. El estándar actual de AES-GCM (modo autenticado de la sección siguiente) y de TLS usa 12 bytes de nonce y 4 de contador; algunas interfaces usan un bloque contador de 16 bytes que se incrementa entero. Como cada bloque de clave de flujo sale de un contador distinto, CTR no necesita relleno, no encadena nada, se calcula en paralelo y permite saltar a cualquier posición del mensaje (útil para cifrar discos y archivos grandes). Además, solo usa AES en su sentido de cifrar: el descifrado es literalmente la misma operación. Con AES como función pseudoaleatoria (capítulo 2) y un par (nonce, contador) que no se repite jamás, CTR es seguro frente a IND-CPA.

*Diagrama: **CTR, bloque a bloque.** El bloque contador (nonce más número de bloque: 0, 1, 2…) pasa por AES con la llave $K$ y produce la clave de flujo; esta se combina con XOR con el bloque de texto claro para dar el cifrado. Descifrar es idéntico. Los bloques no dependen unos de otros y no hay relleno.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-4))

Todo el modo descansa en esa frase condicional: «un par (nonce, contador) que no se repite jamás».

## Repetir el *nonce*: el error que lo rompe todo

Si Alicia cifra dos mensajes con la misma llave y el mismo nonce, la clave de flujo es idéntica. Combina los dos cifrados con XOR y la clave de flujo se cancela:

$$
C_1 \oplus C_2 = (P_1 \oplus KS) \oplus (P_2 \oplus KS) = P_1 \oplus P_2.
$$

Es exactamente la falla de la libreta de un solo uso usada dos veces del [capítulo 2](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html). Eva no recupera la clave, recupera algo casi tan bueno: el XOR de los dos mensajes. Si conoce uno (por ejemplo, porque sabe que todos los pagos empiezan con `Paga $`, o porque es un encabezado de archivo estándar), obtiene el otro al instante. Y si no conoce ninguno, el texto en español tiene tanta estructura (espacios, letras frecuentes) que probar palabras probables en cada posición (*crib dragging*) separa los dos mensajes.

*Diagrama: **Nonce repetido en CTR.** La clave de flujo $KS$ sale de la llave y del nonce, así que es la misma para los dos mensajes. Alicia cifra `Paga $100 a Beto` y `La clave es 4071`; Eva combina los dos cifrados, $KS$ desaparece y queda $M_1 \oplus M_2$. Si conoce $M_1$, calcula $M_2$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-6))

Esto no es un error de principiante. Las redes Wi-Fi con **WEP** (*Wired Equivalent Privacy*, privacidad equivalente a la cableada; usa el cifrado de flujo RC4 con un vector de 24 bits, que por la paradoja del cumpleaños se repite ya a los pocos miles de paquetes, unos 5.000) cayeron así y también por los sesgos de RC4. En 2017, el ataque **KRACK** (*Key Reinstallation Attack*, ataque de reinstalación de llave; Vanhoef y Piessens) engañó a un dispositivo **WPA2** (*Wi-Fi Protected Access 2*, acceso protegido a Wi-Fi 2) para que reinstalara una llave ya usada y reiniciara su contador de paquetes: mismo nonce, misma clave de flujo ([krackattacks.com](https://www.krackattacks.com/)). Y en 2016 investigadores encontraron servidores **HTTPS** (*HTTP Secure*, HTTP sobre TLS) que repetían el nonce de AES-GCM (*Galois/Counter Mode*, que se explica abajo), lo que permite falsificar mensajes ([«Nonce-Disrespecting Adversaries»](https://eprint.iacr.org/2016/475)). El segundo experimento del laboratorio de la sección siguiente reproduce el caso del mensaje conocido.

¿Cómo se elige un nonce que no se repita? Hay tres estrategias. Un **contador** por llave (cada mensaje, +1) no repite nunca, pero exige guardar el estado de forma fiable: un respaldo restaurado o dos servidores con la misma llave lo rompen. Un **nonce aleatorio** de 96 bits no necesita estado, pero por la paradoja del cumpleaños (capítulo 5), el NIST limita a $2^{32}$ cifrados por llave cuando el nonce es aleatorio. Y los **nonces largos**, como los 192 bits de XChaCha20-Poly1305, hacen aleatorio y seguro lo que con 96 bits es arriesgado. Para quien no pueda garantizar la unicidad existen los modos resistentes al mal uso del nonce, como AES-GCM-SIV (*synthetic initialization vector*, vector de inicialización sintético; [RFC 8452](https://www.rfc-editor.org/rfc/rfc8452)).

## Cifrar no es autenticar: maleabilidad

Aun con el nonce perfecto, CTR tiene un problema distinto. Cifrar protege el **secreto**, no la **integridad**: Eva no puede leer el mensaje, pero Malorie puede cambiarlo, y Beto no tiene forma de enterarse. La razón es la misma que hace tan cómodo a CTR: el cifrado es un XOR con una clave de flujo, y un XOR es lineal. Si Malorie sabe que el byte de índice 6 de `Paga $100 a Beto` es `1` (0x31) y quiere un `9` (0x39), combina el byte 6 del cifrado con $\Delta = \texttt{31} \oplus \texttt{39} = \texttt{08}$, y Beto, al descifrar, calcula $(C \oplus \Delta) \oplus KS = P \oplus \Delta$. Sin tocar ni conocer la llave, el pago pasó de 100 a 900. A esta propiedad, que lo cifrado se pueda modificar de forma predecible, se le llama **maleabilidad** (*malleability*).

*Diagrama: **Maleabilidad de CTR, byte a byte.** El texto claro, su cifrado, el XOR de Malorie en el índice 6 (de `05` a `0d`) y lo que descifra Beto: `Paga $900 a Beto`. Todos los demás bytes quedan idénticos. La relación es $P' = P \oplus \Delta$, y la conoce cualquiera que sepa qué hay en esa posición.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-5))

No es un defecto solo de CTR. En CBC, como se vio, un bit cambiado en $C_{i-1}$ cambia el mismo bit en $P_i$ (a costa de $P_{i-1}$); y como el IV no está autenticado, tocar el IV cambia el primer bloque sin dañar ningún otro. El reto 16 de Cryptopals («*CBC bitflipping attacks*») usa esto para ponerse permisos de administrador en una cookie.

> **Laboratorio interactivo: Maleabilidad en CTR: cambia `$100` por `$900` en un mensaje cifrado sin conocer la clave**
>
> Alicia cifra `Paga $100 a Beto` con AES-CTR y Malorie modifica un byte del cifrado: elige la posición (por defecto, 6) y el carácter que quiere (por defecto, `9`) y el laboratorio calcula el XOR, lo aplica y muestra lo que lee Beto. Prueba los cuatro modos: CTR, CBC (donde se toca el IV), CTR más **HMAC** (*hash-based message authentication code*, código de autenticación con hash; [capítulo 5](https://aaramirez.github.io/criptografia/05-hash-y-mac.html)) y AES-GCM. En el segundo experimento, Alicia repite el nonce en dos mensajes: mira cómo Eva obtiene el segundo con solo conocer el formato del primero.
>
> Llave AES-128 `000102030405060708090a0b0c0d0e0f`, nonce de 12 bytes `00112233445566778899aabb` y contador de 4 bytes que parte de cero. Malorie no conoce la llave: solo sabe que el mensaje tiene el formato `Paga $100 a Beto` y qué carácter quiere cambiar. En el modo con HMAC la etiqueta cubre el nonce y el texto cifrado (cifrar y luego autenticar); en GCM la etiqueta la calcula el propio modo con la Web Crypto API del navegador. Todo el cifrado corre aquí, en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-lab-3

La defensa es agregar a cada mensaje una **etiqueta de autenticación** (*authentication tag*) que dependa de la llave y de todo el cifrado, y verificarla antes de descifrar. Hay tres maneras de combinar cifrar y autenticar, y no son equivalentes. Cifrar y luego autenticar (*encrypt-then-MAC*: se cifra y se calcula el MAC del cifrado) es la que da seguridad en general; Bellare y Namprempre lo demostraron en 2000 ([eprint 2000/025](https://eprint.iacr.org/2000/025)) y Krawczyk lo analizó para SSL y **SSH** (*Secure Shell*, acceso remoto seguro) en 2001 ([eprint 2001/045](https://eprint.iacr.org/2001/045)). Autenticar y luego cifrar (*MAC-then-encrypt*, el diseño de SSL y TLS antiguos) obliga a descifrar antes de verificar, que es la puerta del oráculo de relleno; Moxie Marlinspike lo resumió en 2011 como «el principio de la perdición criptográfica»: si hay que hacer algo con un mensaje antes de comprobar su autenticidad, tarde o temprano habrá un ataque. Cifrar y autenticar en paralelo (*encrypt-and-MAC*, el de SSH original) filtra información del texto claro en el MAC. Para no tener que acertar el orden cada vez, existe una pieza que lo hace por ti.

### Práctica (en la terminal): Modifica un cifrado en CTR y en GCM con la biblioteca `cryptography`

Vas a repetir el ataque del laboratorio contra un mensaje real: cifrado en AES-CTR, cambias el byte 6 y miras lo que lee Beto; luego el mismo intento contra AES-GCM. Usa la carpeta `cripto` y el entorno virtual de la práctica anterior. Guarda este programa como `maleable.py`:

```
import os
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

llave = bytes(range(16))
nonce = os.urandom(12)
mensaje = b"Paga $100 a Beto"

# AES-CTR: el bloque contador son 16 bytes (el nonce de 12 y un contador de 4 en cero)
e = Cipher(algorithms.AES(llave), modes.CTR(nonce + bytes(4))).encryptor()
c = bytearray(e.update(mensaje) + e.finalize())
c[6] ^= 0x08                        # Malorie: '1' (0x31) XOR 0x08 = '9' (0x39)
d = Cipher(algorithms.AES(llave), modes.CTR(nonce + bytes(4))).decryptor()
print("CTR:", (d.update(bytes(c)) + d.finalize()).decode())

# AES-GCM: el mismo ataque, pero ahora el mensaje lleva etiqueta
aead = AESGCM(llave)
g = bytearray(aead.encrypt(nonce, mensaje, b"alicia a beto"))
g[6] ^= 0x08
try:
    print("GCM:", aead.decrypt(nonce, bytes(g), b"alicia a beto").decode())
except InvalidTag:
    print("GCM: InvalidTag, Beto descarta el mensaje")
```

```
python maleable.py
```

**Qué observar:** con CTR sale `Paga $900 a Beto` y no hay ningún error: la modificación pasa. Con GCM Python lanza `InvalidTag` y no entrega nada, porque el byte cambiado ya no coincide con la etiqueta. Cambia el índice 6 por otro, o el `0x08` por otro valor, y comprueba que con CTR cada byte modificado aparece en el mismo lugar del texto descifrado, y que con GCM cualquier cambio, incluso en la etiqueta o en los datos `b"alicia a beto"`, se detecta.

## Cifrado autenticado (AEAD): AES-GCM y ChaCha20-Poly1305

Un **cifrado autenticado con datos asociados** (**AEAD**, *Authenticated Encryption with Associated Data*) es la pieza que empaqueta cifrado y autenticación en una sola operación con una interfaz que no deja equivocarse en el orden. Recibe una llave $K$, un nonce $N$, un texto claro $P$ y unos **datos asociados** (*associated data*, $AD$: texto que viaja en claro, como una cabecera con el emisor y el destino, pero que también queda autenticado), y devuelve el texto cifrado $C$ y una etiqueta $T$. Al descifrar se verifica $T$ **primero**: si no coincide, no hay texto claro, solo un rechazo. Eso da confidencialidad y, además, hace imposible fabricar un cifrado válido sin la llave: cumple el juego más fuerte del capítulo 2, **IND-CCA** (*indistinguishability under chosen-ciphertext attack*, indistinguibilidad ante texto cifrado elegido). Es lo que hoy se pide como mínimo, y lo único que admite TLS 1.3.

*Diagrama: **AEAD.** Arriba, Alicia entrega a la función la llave, un nonce único, los datos asociados y el texto claro, y obtiene el texto cifrado y la etiqueta; a Beto viajan el nonce, los datos asociados, el cifrado y la etiqueta. Abajo, Beto comprueba la etiqueta antes de descifrar y rechaza todo si no coincide. En la tabla, los dos AEAD de uso general.* ([ver el diagrama](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html#04-diagrama-7))

Los dos AEAD de uso general siguen la misma idea con piezas distintas. **AES-GCM** (modo de contador de Galois; McGrew y Viega, 2004; [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), 2007) cifra con CTR y calcula la etiqueta con **GHASH**, un polinomio evaluado en el campo $GF(2^{128})$ con una llave $H = E_K(0^{128})$: $X_i = (X_{i-1} \oplus A_i) \cdot H$ sobre cada bloque de datos asociados y de cifrado, más un bloque con las longitudes, y la etiqueta es ese resultado combinado con un XOR con $E_K(N \,\|\, 1)$. Es muy rápido en procesadores con las instrucciones **AES-NI** (*AES New Instructions*, instrucciones de AES del procesador) y PCLMULQDQ (multiplicación sin acarreo). **ChaCha20-Poly1305** ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) cifra con ChaCha20 y calcula la etiqueta con **Poly1305**, un polinomio módulo $2^{130} - 5$ con una llave de un solo uso que sale del primer bloque de ChaCha20; no necesita hardware especial y es la alternativa en teléfonos y chips sin AES acelerado. Ambos usan nonce de 96 bits y etiqueta de 128 bits.

En los dos, repetir el nonce con la misma llave es catastrófico y peor que en CTR a secas. En GCM, dos cifrados con el mismo nonce además delatan la llave de GHASH ($H$), con lo que Eva puede falsificar etiquetas de mensajes nuevos: es el «ataque prohibido» de Joux (2006). Y la etiqueta no se debe truncar a la ligera.

| Modo | Confidencialidad | Integridad | Qué exige |
|---|---|---|---|
| ECB | mala: filtra bloques iguales | no | nada; no usarlo |
| CBC | sí, con IV aleatorio | no | relleno y MAC aparte, bien ordenados |
| CTR | sí | no | un nonce que no se repita |
| GCM, ChaCha20-Poly1305 | sí | sí (etiqueta) | un nonce que no se repita |

> **En la práctica.** Cuando un equipo de desarrollo necesita cifrar un campo o un archivo, la regla se reduce a tres decisiones. Una: no elegir el modo, elegir una interfaz de alto nivel que ya sea AEAD (la clase `AESGCM` o `ChaCha20Poly1305` de la biblioteca `cryptography`, `crypto_secretbox` de libsodium, `AES-GCM` de la **API** —*application programming interface*, interfaz de programación de aplicaciones— de Web Crypto) y no tocar los modos de bloque a mano. Dos: decidir cómo se generan los nonces (un contador por llave, o aleatorio de 96 bits con rotación de llaves antes de $2^{32}$ mensajes) y escribirlo como parte del diseño. Tres: pasar como datos asociados todo lo que acompaña al mensaje y debe quedar atado a él (el identificador del usuario, la versión del formato), para que nadie pueda tomar un cifrado válido y pegarlo en otro contexto.

## La idea clave

Cifrar un mensaje largo exige un modo de operación, y cada modo falla de una forma propia: ECB deja ver los bloques repetidos, CBC con su relleno abre un oráculo, y CTR se rompe con un nonce repetido. Y todos tienen un fallo común más profundo: son maleables, porque cifrar da secreto pero no integridad. **Usa siempre cifrado autenticado (AES-GCM o ChaCha20-Poly1305), con un nonce que nunca se repite con la misma llave.** El capítulo 5 construye la pieza que falta por debajo de la etiqueta: las funciones hash y los MAC.

## Pruébate

### Pruébate

- **¿Por qué ECB no cumple IND-CPA aunque AES sea una buena permutación pseudoaleatoria?**
  Respuesta: Porque es determinista: dos bloques de texto claro iguales siempre dan dos bloques cifrados iguales, y el adversario del juego distingue entre un mensaje con bloques repetidos y otro sin ellos mirando si los cifrados coinciden. La seguridad de AES se aplica a un bloque; el modo es el que debe evitar filtrar la igualdad.
- **En CBC, ¿qué le pasa al texto claro cuando cambia un bit del bloque cifrado $C_i$?**
  Respuesta: El bloque $P_i$ sale completamente revuelto y el bloque $P_{i+1}$ sale igual salvo por el mismo bit que se cambió. Por eso Malorie puede controlar un bit del bloque siguiente a cambio de destruir el actual.
- **¿Qué es lo único que necesita ver Malorie para descifrar un bloque con el ataque de oráculo de relleno, y cuántas consultas cuesta como máximo por bloque de 16 bytes?**
  Respuesta: Una respuesta de un bit («relleno válido» o «inválido», por mensaje, código o tiempo de respuesta). Como máximo 256 consultas por byte, unas 4.096 por bloque, en vez de $2^{128}$ pruebas de fuerza bruta.
- **Alicia cifra dos mensajes con AES-CTR, la misma llave y el mismo nonce. ¿Qué obtiene Eva sin conocer la llave?**
  Respuesta: El XOR de los dos textos claros ($C_1 \oplus C_2 = P_1 \oplus P_2$), porque la clave de flujo se cancela. Si conoce uno de los dos o puede adivinar palabras probables, recupera el otro.
- **Malorie sabe que el byte 6 de un mensaje cifrado con CTR es `1` y quiere un `9`. ¿Qué hace y por qué funciona?**
  Respuesta: Combina el byte 6 del cifrado con XOR con $\texttt{31} \oplus \texttt{39} = \texttt{08}$. Funciona porque descifrar es $C \oplus KS$ y el XOR es lineal: $(C \oplus \Delta) \oplus KS = P \oplus \Delta$.
- **¿Por qué se verifica la etiqueta de un AEAD antes de descifrar, y qué falla si se hace al revés?**
  Respuesta: Para que nada de lo que Malorie manipule llegue a procesarse: sin descifrar no hay relleno que consultar ni texto que se pueda modificar con efecto. Hacerlo al revés (MAC-then-encrypt) obliga a descifrar datos no autenticados, que es la puerta del oráculo de relleno.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los modos CFB y OFB, que el NIST definió junto a ECB, CBC y CTR, y por qué casi no se usan hoy?
   Pista: busca «SP 800-38A CFB OFB modos de realimentación».
2. ¿Cómo se cifra un disco o una partición con el modo XTS (*XEX-based tweaked-codebook mode with ciphertext stealing*), y por qué no usa AES-GCM para eso?
   Pista: busca «XTS-AES IEEE 1619 cifrado de disco».
3. ¿Qué es AES-GCM-SIV y qué pierde y qué conserva cuando el nonce se repite?
   Pista: busca «[RFC 8452](https://www.rfc-editor.org/rfc/rfc8452) nonce misuse resistance».
4. Con PCLMULQDQ el producto de dos bloques sale de 255 bits: ¿cómo se reduce módulo el polinomio de $GF(2^{128})$ para volver a 128 bits?
   Pista: busca «GHASH reduction carry-less multiplication Gueron».
5. ¿Por qué la longitud del relleno cambia cuántos bloques procesa el HMAC en TLS 1.2 con CBC (la raíz de Lucky Thirteen) y cómo lo corrigen las bibliotecas?
   Pista: busca «Lucky Thirteen AlFardan Paterson constant-time countermeasure».

## Para saber más

### Para saber más

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation (2001)](https://csrc.nist.gov/pubs/sp/800/38/a/final) · la definición de ECB, CBC, CFB, OFB y CTR, en inglés
- [NIST SP 800-38D: Galois/Counter Mode and GMAC (2007)](https://csrc.nist.gov/pubs/sp/800/38/d/final) · la especificación de AES-GCM, con los límites de uso de los nonces, en inglés
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) · el AEAD de ChaCha20-Poly1305, con vectores de prueba, en inglés
- [Vaudenay: Security Flaws Induced by CBC Padding (Eurocrypt 2002)](https://link.springer.com/chapter/10.1007/3-540-46035-7_35) · el artículo original del oráculo de relleno, en inglés
- [Boneh y Shoup: A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · los modos de operación y el cifrado autenticado con sus demostraciones, libro en línea y gratuito, en inglés
- [Cryptopals, conjunto 3](https://cryptopals.com/sets/3) · el reto 17 (oráculo de relleno) y el 18 (implementar CTR), en inglés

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

---

# Firmas digitales, certificados y la infraestructura de clave pública

*Con RSA y las curvas, Alicia ya puede cifrar para Beto. Falta la otra mitad: que Beto pueda comprobar que el mensaje de Alicia lo escribió ella y que nadie lo tocó en el camino, y que lo pueda probar ante un tercero. Eso es una firma digital. Pero una firma solo prueba que quien firmó tiene una clave privada; para saber de quién es esa clave hace falta un certificado, y para saber en quién confiar, toda una infraestructura. En este capítulo construyes tres esquemas de firma (RSA-PSS, Schnorr y ECDSA, con su desastre típico), ves por qué Ed25519 lo evita y validas una cadena de certificados a mano y con OpenSSL.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/09-firmas-digitales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué garantiza una firma: autenticidad, integridad y no repudio

En el capítulo 5, el HMAC le dio a Beto una forma de saber que el mensaje venía de alguien que conoce la clave compartida. Ese esquema tiene dos límites: Beto no puede **probarle a un tercero** que Alicia escribió el mensaje (él también conoce la clave, así que pudo fabricarlo), y para usarlo hay que haber compartido la clave antes. Una **firma digital** (*digital signature*) resuelve las dos cosas con un par de claves, como en los capítulos 7 y 8: Alicia firma con su **clave privada** y cualquiera verifica con su **clave pública**.

> **Imagínalo así.** Una firma manuscrita se produce con algo que solo tú puedes hacer (tu trazo) y se comprueba comparándola con una muestra pública (la de tu documento de identidad). La firma digital hace lo mismo con matemática: el «trazo» solo se puede producir con la clave privada, la «muestra» es la clave pública, y además la firma **depende del contenido**: si cambias una coma del documento, la firma ya no corresponde. Una firma manuscrita se recorta de un contrato y se pega en otro; una digital, no.

Un **esquema de firma** (*signature scheme*) son tres algoritmos: `Gen` produce el par de claves $(sk, pk)$; `Firmar`$(sk, m)$ produce una firma $\sigma$; `Verificar`$(pk, m, \sigma)$ responde sí o no. Es **correcto** si toda firma legítima verifica. Garantiza tres propiedades:

- **Integridad** (*integrity*): el mensaje no cambió desde que se firmó.
- **Autenticidad** (*authenticity*): lo firmó quien tiene la clave privada.
- **No repudio** (*non-repudiation*): quien firmó no puede negarlo después, porque cualquiera con la clave pública puede comprobar la firma. Es la propiedad que el HMAC no da. Es técnica, no jurídica: Alicia aún puede alegar que le robaron la clave, y por eso los marcos legales de firma electrónica añaden condiciones sobre cómo se custodia la clave.

La seguridad se define con un juego, como en el capítulo 2. La noción estándar es la **infalsificabilidad existencial ante mensajes elegidos** (*existential unforgeability under chosen-message attack*, EUF-CMA, de Goldwasser, Micali y Rivest, 1988): el adversario recibe $pk$, puede pedir la firma de **cualquier** mensaje que elija, y gana si produce una firma válida de un mensaje **nuevo**, aunque sea un mensaje sin sentido. Un esquema es seguro si ningún adversario eficiente gana con probabilidad no despreciable.

El **RSA de libro de texto** no pasa ese juego. Si firmar es $\sigma = m^d \bmod n$ (la «operación inversa» del cifrado), Malorie falsifica sin conocer $d$: elige un $\sigma$ cualquiera y declara que firma $m = \sigma^e \bmod n$ (falsificación existencial); o toma las firmas de dos mensajes y obtiene la de su producto, porque $m_1^d m_2^d = (m_1 m_2)^d$. Por eso, en la práctica, **nunca se firma el mensaje, sino su hash**: «firmar y resumir» (*hash-and-sign*). Alicia calcula $h = \text{SHA-256}(\texttt{Paga  0 100 a Beto}) = \texttt{da37c234 62336902 …}$ y firma $h$ con un relleno apropiado. Eso resuelve dos cosas: el mensaje puede ser de cualquier tamaño, y la estructura del hash rompe la multiplicatividad.

*Diagrama: **Firmar y verificar.** Alicia calcula el hash del mensaje y lo firma con su clave privada (1); envía el mensaje y la firma $\sigma$ (2). Malorie cambia el mensaje por `Paga $900 a Beto` (3), cuyo hash empieza por `78a20854…`: la firma original ya no corresponde y Beto la rechaza. Sin el mensaje intacto, la verificación da inválido.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-1))

Un error muy repetido: «firmar es cifrar con la clave privada». Es una forma de recordar la fórmula de RSA, no una descripción del esquema: firmar y cifrar tienen rellenos distintos, claves que no se deben mezclar, y en otros sistemas (**ECDSA**, *Elliptic Curve Digital Signature Algorithm*, y Schnorr) no hay nada que se parezca a cifrar. Una firma de RSA bien hecha usa un relleno propio, el de la sección siguiente.

## Firmas RSA-PSS

El esquema clásico de firma con RSA es **RSASSA-PKCS1-v1_5**, el relleno más antiguo: el bloque a elevar a $d$ es `00 01 ‖ FF…FF ‖ 00 ‖ DigestInfo(hash)`, determinista y sin demostración de seguridad. Funciona, pero tiene antecedentes malos: en 2006, Bleichenbacher mostró que varias bibliotecas comprobaban mal el relleno (aceptaban basura después del hash) y que con $e = 3$ se podían falsificar firmas sin la clave privada. La corrección no es mejor código de verificación: es un esquema con demostración.

**RSA-PSS** (*Probabilistic Signature Scheme*, Bellare y Rogaway, 1996; PKCS #1 v2.1 y [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)) agrega una **sal** (*salt*) aleatoria y un hash enmascarado, parecido al **OAEP** (*Optimal Asymmetric Encryption Padding*, relleno de cifrado asimétrico óptimo) del capítulo 7: el bloque es $EM = \text{maskedDB} \,\|\, H \,\|\, \texttt{BC}$, con $H = \text{Hash}(0^8 \,\|\, \text{mHash} \,\|\, \text{sal})$, y la firma es $\sigma = EM^d \bmod n$. Verificar es calcular $EM = \sigma^e \bmod n$, desenmascarar la sal y recalcular $H$. Como la sal es aleatoria, **firmar dos veces el mismo mensaje da firmas distintas**, y como el hash se compone con la sal y se enmascara con una función de máscara, hay una demostración de seguridad (EUF-CMA) bajo el supuesto de RSA y el modelo del oráculo aleatorio.

*Diagrama: **RSA-PSS.** El mensaje se resume en $mHash$. Se genera una sal al azar y se calcula $H = \text{Hash}(0^8 \,\|\, mHash \,\|\, \text{sal})$. El bloque $DB$ (relleno, un byte `01` y la sal) se enmascara con $MGF(H)$, y $EM = \text{maskedDB} \,\|\, H \,\|\, \texttt{BC}$ se eleva a $d$. La sal aleatoria hace que cada firma sea distinta.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-2))

La regla práctica de **TLS** (*Transport Layer Security*) 1.3 es consecuente: para firmar el apretón de manos con RSA, **solo se permite PSS** (`rsa_pss_rsae_sha256` y sus hermanas); el relleno v1.5 sigue permitido solo para verificar las firmas de los certificados, por compatibilidad. La práctica de esta sección y la siguiente compara los esquemas con tu propia clave RSA del capítulo 7.

## Firmas de Schnorr y su demostración

Claus **Schnorr** publicó en 1989 y 1991 un esquema más simple y más elegante que RSA y con una demostración mucho más corta. Una patente lo mantuvo fuera de los estándares hasta que venció en 2008 (por eso los estándares de los años noventa usaron **DSA** (*Digital Signature Algorithm*, algoritmo de firma digital) y ECDSA (su versión con curvas elípticas), parecidos pero sin esa demostración limpia), y hoy está de vuelta: Bitcoin lo adoptó en 2021 (**BIP** 340, *Bitcoin Improvement Proposal*, propuesta de mejora de Bitcoin) y Ed25519 es una variante suya.

Trabaja en el grupo del curso: $p = 467$, $q = 233$ (con $p = 2q + 1$) y $g = 4$, que tiene orden $q$ módulo $p$. La clave privada de Alicia es $x = 57$ (un número módulo $q$) y la pública, $y = g^x \bmod p = 4^{57} \bmod 467 = 366$. Para firmar un mensaje $m$:

1. Alicia elige un **nonce** (*nonce*, aquí un número aleatorio de un solo uso) $k \in \{1, \dots, q-1\}$ y calcula $r = g^k \bmod p$.
2. Calcula el **desafío** $e = H(r \,\|\, m) \bmod q$, con $H$ una función hash.
3. Calcula la **respuesta** $s = k + x e \bmod q$.
4. La firma es $(r, s)$ (o $(e, s)$, equivalente).

Beto verifica calculando $e = H(r \,\|\, m) \bmod q$ y comprobando que $g^s \equiv r \cdot y^e \pmod p$.

Con los números: $k = 150$ da $r = 4^{150} \bmod 467 = 317$; para $m = \texttt{Paga  2 100 a Beto}$, y con $H$ igual a SHA-256 de la cadena `317|Paga $100 a Beto` tomado módulo 233, $e = 10$; luego $s = 150 + 57 \cdot 10 = 720 \equiv 21 \pmod{233}$. Beto comprueba: $g^s = 4^{21} \bmod 467 = 10$ y $r \cdot y^e = 317 \cdot 366^{10} \bmod 467 = 10$. Coinciden. Si Malorie cambia el mensaje a `Paga $900 a Beto`, el desafío pasa a $e' = 120$ y $r \cdot y^{e'} \bmod 467 = 1 \ne 10$: la firma no verifica.

*Diagrama: **La firma de Schnorr con los números del curso.** Alicia elige $k = 150$ y calcula $r = 4^{150} = 317$ (1), el desafío $e = H(317 \,\|\, m) = 10$ (2) y la respuesta $s = 21$ (3), y envía $(r, s)$ (4). Beto recalcula $e$ y comprueba que $g^s = 10$ es igual a $r \cdot y^e = 10$ (5).* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-3))

**Teorema 9.1** (Corrección de Schnorr). Si $(r, s)$ se produjo con el algoritmo de firma, la verificación acepta.

**Demostración · [Teorema 9.1](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#c9-schnorr).** Por definición, $r = g^k$, $y = g^x$ y $s = k + xe \bmod q$. Como $g$ tiene orden $q$, los exponentes de $g$ se pueden reducir módulo $q$, así que

$$
g^s = g^{k + xe} = g^k \cdot (g^x)^e = r \cdot y^e \pmod p. \qquad \blacksquare
$$

∎

¿Y la seguridad? El argumento es una **reducción** en el sentido del capítulo 2: si alguien falsifica firmas de Schnorr, resuelve el logaritmo discreto. El paso central es un lema que se demuestra completo.

**Teorema 9.2** (Extracción (reducción de ejemplo)). Si se conocen dos firmas válidas $(r, s)$ y $(r, s')$ con el **mismo** $r$ pero desafíos distintos $e \ne e'$ (módulo $q$), entonces la clave privada es $x = (s - s')(e - e')^{-1} \bmod q$.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#c9-extraccion).** Si las dos firmas son válidas, $g^s = r y^e$ y $g^{s'} = r y^{e'}$. Dividiendo, $g^{s - s'} = y^{e - e'}$. Como $y = g^x$, queda $g^{s - s'} = g^{x(e - e')}$, y como $g$ tiene orden $q$, $s - s' \equiv x(e - e') \pmod q$. Como $e - e'$ es distinto de 0 módulo $q$ y $q$ es primo, tiene inverso, y $x = (s - s')(e - e')^{-1} \bmod q$. $\blacksquare$

∎

La reducción completa funciona así. Un falsificador que domina la firma de Schnorr se ejecuta dos veces: la segunda vez, con el oráculo aleatorio $H$ **reiniciado** (*rewinding*) para que responda otro $e'$ a la misma pregunta $(r, m)$. Con probabilidad no despreciable entrega dos firmas con el mismo $r$ y desafíos distintos, y el lema entrega $x$: el logaritmo discreto de $y$. Es el **lema de bifurcación** (*forking lemma*) de Pointcheval y Stern (1996). Por eso se dice que Schnorr es seguro en el modelo del oráculo aleatorio si el logaritmo discreto es difícil. El mismo lema explica el **desastre del *nonce* repetido**: si Alicia firma dos mensajes distintos con el mismo $k$, tiene el mismo $r$ y dos desafíos distintos, y Eva calcula $x$ con la misma fórmula. Con $k = 101$ y los mensajes con $100 y $900 (que dan $e = 4$ y $e' = 45$, $s = 96$ y $s' = 103$), $x = (96 - 103)(4 - 45)^{-1} \bmod 233 = 57$. Es la clave privada completa. Lo mismo, con otra cara, pasa en ECDSA.

La construcción de Schnorr es además la base del siguiente capítulo: la «firma» es la versión no interactiva (por Fiat-Shamir) de un protocolo en que Alicia le prueba a Beto que conoce $x$ sin revelarlo, y eso es el [capítulo 11](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html).

## ECDSA y el desastre del *nonce* repetido

**DSA** (del **NIST**, *National Institute of Standards and Technology*, EE. UU.; 1991; FIPS 186, 1994) es una variante de Schnorr diseñada para esquivar la patente, y ECDSA la lleva a las curvas del capítulo 8. Es la firma de la mayoría de los certificados con curvas, de Bitcoin y de muchas llaves de acceso. Con la curva de juguete: $y^2 = x^3 + 2x + 2$ sobre $\mathbb{F}_{17}$, $G = (5, 1)$ de orden $n = 19$. La clave privada de Alicia es $d = 3$ y la pública $Q = 3G = (10, 6)$ (la misma del ECDH del capítulo 8). Para firmar un mensaje con hash $z$ (que aquí, de juguete, es un número módulo 19; en la práctica son los bits más a la izquierda de un SHA-256):

1. Elige un *nonce* $k \in \{1, \dots, n-1\}$ y calcula el punto $R = kG$.
2. $r = x(R) \bmod n$ (la coordenada $x$ de $R$); si $r = 0$, repite.
3. $s = k^{-1}(z + r d) \bmod n$; si $s = 0$, repite.
4. La firma es $(r, s)$.

Para verificar, Beto calcula $w = s^{-1} \bmod n$, $u_1 = z w$, $u_2 = r w$ y el punto $X = u_1 G + u_2 Q$, y acepta si $x(X) \bmod n = r$. Es correcto: $u_1 G + u_2 Q = (z + r d) w \, G = (z + rd) s^{-1} G = k G = R$.

Con $k = 10$: $R = 10G = (7, 11)$ y $r = 7$. Para $z_1 = 5$ (un hash de juguete): $s_1 = 10^{-1}(5 + 7 \cdot 3) = 2 \cdot 26 = 52 \equiv 14 \pmod{19}$, y la firma es $(7, 14)$. Beto verifica: $w = 14^{-1} = 15$, $u_1 = 75 \equiv 18$, $u_2 = 105 \equiv 10$, y $18G + 10Q = 18G + 30G = 48G = 10G = (7, 11)$, con $x = 7 = r$. Es válida.

Ahora el desastre. ECDSA exige un $k$ **distinto, secreto e impredecible** en cada firma. Si Alicia firma dos mensajes con el mismo $k$, los dos tienen el mismo $R$ y el mismo $r$, y Eva lo ve a simple vista. Con $z_2 = 11$ y $k = 10$ otra vez: $s_2 = 2 \cdot (11 + 21) = 64 \equiv 7$, y la segunda firma es $(7, 7)$. Eva tiene dos ecuaciones módulo 19:

$$
s_1 k = z_1 + r d, \qquad s_2 k = z_2 + r d.
$$

Restándolas desaparece $d$: $(s_1 - s_2) k = z_1 - z_2$, así que

$$
k = (z_1 - z_2)(s_1 - s_2)^{-1} \bmod n = (5 - 11)\cdot 7^{-1} = (-6) \cdot 11 \equiv 10 \pmod{19}
$$

(porque $7 \cdot 11 = 77 = 4 \cdot 19 + 1$). Con $k$ en la mano, $d = (s_1 k - z_1) r^{-1} \bmod n = (140 - 5) \cdot 7^{-1} = 135 \cdot 11 \equiv 3$. **La clave privada, con dos firmas y una división.**

*Diagrama: **ECDSA con el *nonce* repetido.** Alicia firma dos mensajes con $k = 10$: las firmas son $(7, 14)$ y $(7, 7)$, con el mismo $r$. Eva resta las dos ecuaciones, despeja $k = 10$ y luego $d = 3$. Abajo, la defensa: derivar $k$ de la clave y del mensaje en lugar de pedirlo al azar.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-4))

> **Laboratorio interactivo: ECDSA con el nonce repetido: firma dos mensajes con el mismo k y recupera la clave privada con dos ecuaciones**
>
> Cambia la clave privada $d$, los hashes $z_1$ y $z_2$ y los *nonces* $k_1$ y $k_2$. Con $k_2 = k_1$ (los valores del curso: $d = 3$, $k = 10$, $z_1 = 5$ y $z_2 = 11$), Eva ve el mismo $r$ en las dos firmas y recupera $k$ y $d$ en dos pasos de álgebra. Con $k_2 \ne k_1$ los $r$ difieren y no puede despejar nada (salvo en $k_2 = 19 - k_1$, donde $R$ y $-R$ comparten $r$ y la resta de Eva falla: prueba $k_2 = 9$). El laboratorio firma y verifica de verdad en la curva de juguete.
>
> Curva de juguete: con n = 19 hay solo 19 «hashes» posibles y cualquiera puede probar las 18 claves, así que la firma no es segura por tamaño. Lo que el laboratorio muestra es el **error de uso**, que rompe una curva de 256 bits igual que esta. Los valores por defecto son los del capítulo: d = 3, k = 10, z₁ = 5 y z₂ = 11 dan las firmas (7, 14) y (7, 7).
>
> Se usa en la página: https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-lab-1

No es una curiosidad. En 2010, el grupo **fail0verflow** mostró en el congreso 27C3 que la PlayStation 3 firmaba su software con ECDSA y un $k$ **constante**, y recuperó la clave privada con la que se firmaba todo. En 2013 el mismo error (por un generador aleatorio de Android mal inicializado) dejó vacías billeteras de Bitcoin. Y no hace falta repetir el *nonce* entero: si los $k$ tienen unos pocos bits predecibles o sesgados, con unas decenas o cientos de firmas un **ataque de retículos** (Howgrave-Graham y Smart, 2001; Nguyen y Shparlinski) recupera la clave. La defensa es **no pedirle a nadie un $k$ aleatorio**: el [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) (2013) define ECDSA **determinista**, con $k$ derivado de la clave privada y del hash del mensaje con HMAC (capítulo 5), y **EdDSA** (*Edwards-curve Digital Signature Algorithm*) hace lo mismo desde el diseño. Una nota menor: si $(r, s)$ es válida, $(r, -s)$ también, y algunos sistemas (Bitcoin) exigen una forma canónica para que las firmas no sean maleables.

## EdDSA y Ed25519: firmas deterministas

Daniel Bernstein, Niels Duif, Tanja Lange, Peter Schwabe y Bo-Yin Yang publicaron en 2011 **Ed25519** (en **CHES**, *Cryptographic Hardware and Embedded Systems*, el congreso de hardware criptográfico; versión ampliada en 2012), la firma que hoy es la elección por defecto en diseños nuevos y que estandariza el [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (2017). Es una firma de tipo Schnorr sobre la curva de Edwards `edwards25519` (la forma de Edwards de la Curve25519 del capítulo 8), con tres decisiones de diseño que cierran los problemas de arriba:

- **El *nonce* es determinista.** La clave privada de 32 bytes (*seed*) se expande con SHA-512 en dos mitades: un escalar secreto $a$ y un prefijo. El nonce es $r = \text{SHA-512}(\text{prefijo} \,\|\, M) \bmod \ell$: depende del mensaje y de la clave, no del azar. Si el generador aleatorio falla, no pasa nada; dos mensajes distintos tienen dos $r$ distintos, y el mismo mensaje da la misma firma.
- **Firma de 64 bytes** y clave pública de 32: $R = rB$ (con $B$ el punto base), $k = \text{SHA-512}(R \,\|\, A \,\|\, M) \bmod \ell$ y $S = r + k a \bmod \ell$; la firma es $(R, S)$. Se verifica $S B = R + k A$, con $A = aB$ la clave pública.
- **Fórmulas completas, tiempo constante y claves y firmas con un formato fijo**, difíciles de malinterpretar. Hay una trampa menor: distintas bibliotecas difieren en casos límite (si multiplican por el cofactor 8 al verificar), y por eso se recomienda usar una sola en una red de nodos que deban coincidir.

*Diagrama: **Ed25519.** La semilla de 32 bytes se expande con SHA-512 en el escalar secreto $a$ y un prefijo. El nonce $r = H(\text{prefijo} \,\|\, M)$ sale del mensaje y de la clave. $R = rB$, el desafío $k = H(R \,\|\, A \,\|\, M)$ y $S = r + ka$; la firma $(R, S)$ ocupa 64 bytes y se verifica con $SB = R + kA$.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-7))

Ed25519 está en OpenSSH (desde 2014), en TLS 1.3 (el esquema de firma `ed25519`), y en Signal; WebAuthn, la base de las llaves de acceso ([Protección de datos](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html)), usa sobre todo ECDSA con P-256 y admite también EdDSA. Con una biblioteca revisada, firmar con Ed25519 es una línea.

### Práctica (en la terminal): Firma el mensaje del curso con RSA, ECDSA y Ed25519 y compara el tamaño y si la firma se repite

Vas a firmar `mensaje.txt` con tres esquemas, dos veces cada uno, y comparar. Trabaja en la carpeta `cripto`, con la clave `alicia-rsa.key` del capítulo 7 y el `mensaje.txt` del capítulo 3 (en PowerShell: `Set-Content -NoNewline -Path mensaje.txt -Value 'Paga $100 a Beto'`; en macOS y Linux: `printf 'Paga $100 a Beto' > mensaje.txt`). Si ya tienes `alicia-rsa.key`, omite la primera línea del bloque siguiente.

```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out alicia-rsa.key
openssl pkey -in alicia-rsa.key -pubout -out alicia-rsa.pub
openssl dgst -sha256 -sign alicia-rsa.key -sigopt rsa_padding_mode:pss -sigopt rsa_pss_saltlen:32 -out pss1.sig mensaje.txt
openssl dgst -sha256 -sign alicia-rsa.key -sigopt rsa_padding_mode:pss -sigopt rsa_pss_saltlen:32 -out pss2.sig mensaje.txt
openssl dgst -sha256 -sign alicia-rsa.key -out v15-1.sig mensaje.txt
openssl dgst -sha256 -sign alicia-rsa.key -out v15-2.sig mensaje.txt
openssl dgst -sha256 -verify alicia-rsa.pub -sigopt rsa_padding_mode:pss -sigopt rsa_pss_saltlen:32 -signature pss1.sig mensaje.txt
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out alicia-p256.key
openssl dgst -sha256 -sign alicia-p256.key -out ec1.sig mensaje.txt
openssl dgst -sha256 -sign alicia-p256.key -out ec2.sig mensaje.txt
openssl genpkey -algorithm ED25519 -out alicia-ed.key
openssl pkey -in alicia-ed.key -pubout -out alicia-ed.pub
openssl pkeyutl -sign -inkey alicia-ed.key -rawin -in mensaje.txt -out ed1.sig
openssl pkeyutl -sign -inkey alicia-ed.key -rawin -in mensaje.txt -out ed2.sig
openssl dgst -sha256 pss1.sig pss2.sig v15-1.sig v15-2.sig ec1.sig ec2.sig ed1.sig ed2.sig
```

Después, compara los tamaños y prueba que la firma de Ed25519 no vale para otro mensaje:

```
# Windows (PowerShell)
Get-Item pss1.sig, v15-1.sig, ec1.sig, ed1.sig | Select-Object Name, Length
Set-Content -NoNewline -Path otro.txt -Value 'Paga $900 a Beto'

# macOS y Linux
wc -c pss1.sig v15-1.sig ec1.sig ed1.sig
printf 'Paga $900 a Beto' > otro.txt
```

```
openssl pkeyutl -verify -pubin -inkey alicia-ed.pub -rawin -in mensaje.txt -sigfile ed1.sig
openssl pkeyutl -verify -pubin -inkey alicia-ed.pub -rawin -in otro.txt -sigfile ed1.sig
```

**Qué observar:** en la lista de huellas, `pss1.sig` y `pss2.sig` **difieren** (la sal es aleatoria), `v15-1.sig` y `v15-2.sig` son **iguales** (PKCS #1 v1.5 es determinista), `ec1.sig` y `ec2.sig` **difieren** (cada ECDSA usa un $k$ nuevo: en un sistema donde ese $k$ fallara, esta diferencia sería la que delata la clave) y `ed1.sig` y `ed2.sig` son **iguales** (Ed25519 deriva el nonce del mensaje). Los tamaños salen de 256 bytes en RSA-2048, unos 70 en ECDSA P-256 (el formato **DER**, *Distinguished Encoding Rules*, varía unos bytes) y exactamente 64 en Ed25519. La primera verificación dice `Signature Verified Successfully`; la segunda, con `Paga $900 a Beto`, falla: un cambio de un solo carácter invalida la firma.

## Certificados X.509 y cadenas de confianza

Todo lo anterior supone que Beto conoce la clave pública de Alicia. Pero la clave llega por el mismo canal que la firma: si Malorie intercepta, cambia la clave y firma ella, Beto no lo nota (es el ataque del intermediario del capítulo 6, ahora sobre claves públicas). Falta **atar una clave pública a un nombre**: que alguien en quien Beto confía afirme «esta clave es de este servidor». Eso es un **certificado** (*certificate*): un documento firmado.

El formato universal es **X.509** (de la **UIT-T**, el sector de normalización de la Unión Internacional de Telecomunicaciones; su perfil para Internet está en el [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), [2008](https://www.rfc-editor.org/rfc/rfc2008)). Un certificado contiene, entre otros campos: la **versión**, un **número de serie** (*serial number*), el **algoritmo de firma**, el **emisor** (*issuer*) y el **sujeto** (*subject*) como nombres, el periodo de **validez** (*validity*: desde y hasta), la **clave pública del sujeto** y las **extensiones** (*extensions*). Y al final, la **firma del emisor** sobre todo lo anterior. Las extensiones que importan:

- **Nombre alternativo del sujeto** (*Subject Alternative Name*, SAN): la lista de nombres para los que vale el certificado (`DNS:localhost`, `DNS:www.ejemplo.com`). El navegador comprueba el nombre de la conexión **contra el SAN** (el campo **CN** (*common name*, nombre común), dejó de usarse para esto).
- **Restricciones básicas** (*basicConstraints*): `CA:TRUE` si el certificado puede firmar otros; `CA:FALSE` si es de una hoja.
- **Uso de la clave** (*keyUsage* y *extendedKeyUsage*): para qué se puede usar la clave (firmar certificados, autenticar un servidor web).
- **Identificadores de clave** (*Subject Key Identifier* y *Authority Key Identifier*): enlazan cada certificado con el de su emisor.

Un certificado de un servidor no lo firma, por lo general, una autoridad que esté en el navegador, sino una **intermedia**, que a su vez tiene un certificado firmado por una **raíz** (*root*). La **raíz** se firma a sí misma (es **autofirmada**: emisor igual a sujeto) y viene **ya instalada** en el almacén de confianza del sistema operativo o del navegador. La cadena es entonces *hoja → intermedia → raíz*, y verificar es subir:

*Diagrama: **La cadena de confianza.** La hoja (el servidor, `localhost`) está firmada por la intermedia; la intermedia, por la raíz; la raíz se firma a sí misma y está en el almacén de confianza del sistema. El navegador comprueba cada firma con la clave del certificado siguiente, las fechas, que el emisor de cada uno sea el sujeto del siguiente, que los que firman tengan `CA:TRUE`, y que el nombre de la conexión esté en el SAN de la hoja. Se detiene en el primer error.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-5))

La **validación de la cadena** (*path validation*, [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), §6) es mecánica, y es lo que hace `openssl verify` y cada navegador. En cada eslabón: (1) la firma verifica con la clave del emisor; (2) la fecha de hoy cae dentro de la validez; (3) el emisor nombrado es el sujeto del siguiente certificado; (4) si el certificado firma a otros, dice `CA:TRUE`; y al final, (5) la raíz está en el almacén de confianza y (6) el nombre buscado está en el SAN de la hoja. **La raíz no se verifica: se confía en ella**, porque llegó con el sistema. Quien instala una raíz en su equipo se la entrega a esa autoridad para que pueda emitir certificados válidos para cualquier sitio.

> **Laboratorio interactivo: Valida una cadena de certificados: cambia una fecha, un nombre o una firma y mira dónde se rompe la confianza**
>
> Tres certificados (hoja, intermedia y raíz) con firmas RSA de 64 bits calculadas de verdad. Cambia el sujeto de la hoja, una fecha, el nombre al que se conecta el navegador o quita la raíz del almacén de confianza; usa los botones para corromper la firma de la intermedia o hacer que otra autoridad firme la hoja. El validador sube eslabón por eslabón y se detiene en el primer error, igual que un navegador.
>
> Las firmas son RSA de 64 bits con SHA-256 truncado a 56 bits: de juguete, pero calculadas de verdad con `BigInt`. Cada firma cubre los campos del certificado y la clave pública del titular; si cambias un campo, la firma deja de coincidir, igual que en X.509 (donde el cliente comprueba lo mismo con RSA o Ed25519 de tamaño real). La firma de la raíz es una autofirma: nadie la certifica, la confianza viene de estar en el almacén.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-lab-2

### Práctica (en la terminal): Crea una autoridad de certificación propia, firma un certificado para localhost y verifícalo con openssl verify

Vas a construir una versión de dos niveles de la cadena de la figura (una raíz y una hoja) usando claves Ed25519 (son más cortas que las de RSA y P-256). Es una autoridad de juguete: solo vale en tu computador. Trabaja en la carpeta `cripto`; estos archivos (`ca.key`, `ca.crt`, `localhost.key`, `localhost.crt`) los usa el capítulo 10. En Git Bash de Windows, ejecuta antes `export MSYS_NO_PATHCONV=1` (evita que Git Bash convierta `/CN=…` en una ruta de Windows); en PowerShell no hace falta.

```
openssl genpkey -algorithm ED25519 -out ca.key
openssl req -x509 -new -key ca.key -days 3650 -subj "/CN=Autoridad del curso" -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" -out ca.crt
openssl genpkey -algorithm ED25519 -out localhost.key
openssl req -new -key localhost.key -subj "/CN=localhost" -out localhost.csr
```

Las extensiones de la hoja van en un archivo de una línea cada una:

```
# Windows (PowerShell)
Set-Content -Path localhost.ext -Value 'subjectAltName=DNS:localhost','basicConstraints=critical,CA:FALSE','extendedKeyUsage=serverAuth'

# macOS y Linux (y Git Bash)
printf 'subjectAltName=DNS:localhost\nbasicConstraints=critical,CA:FALSE\nextendedKeyUsage=serverAuth\n' > localhost.ext
```

```
openssl x509 -req -in localhost.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 90 -extfile localhost.ext -out localhost.crt
openssl verify -CAfile ca.crt localhost.crt
openssl x509 -in localhost.crt -noout -text
openssl verify -CAfile ca.crt -attime 1900000000 localhost.crt
openssl genpkey -algorithm ED25519 -out otra.key
openssl req -x509 -new -key otra.key -days 3650 -subj "/CN=Otra autoridad" -addext "basicConstraints=critical,CA:TRUE" -out otra.crt
openssl verify -CAfile otra.crt localhost.crt
```

**Qué observar:** `openssl verify -CAfile ca.crt localhost.crt` responde `localhost.crt: OK`. En el texto del certificado, `Issuer: CN=Autoridad del curso` y `Subject: CN=localhost` enlazan la hoja con su emisor, y el `Authority Key Identifier` de la hoja es igual al `Subject Key Identifier` de `ca.crt` (míralo con `openssl x509 -in ca.crt -noout -text`); además se ve `DNS:localhost` en el SAN y `CA:FALSE`. La verificación con `-attime 1900000000` (una fecha de 2030) falla con `error 10 … certificate has expired`: la hoja dura 90 días y la raíz, diez años, así que solo la hoja caduca. La verificación con `otra.crt` falla con `error 20 … unable to get local issuer certificate`: esa raíz no firmó la hoja, y nada en la cadena lleva hasta ella. Los dos errores del laboratorio de esta sección, vistos en una terminal.

## Autoridades de certificación, revocación y transparencia de certificados

Una **autoridad de certificación** (*certificate authority*, CA) es una organización que verifica que quien pide un certificado controla el nombre y firma el certificado. Las que cuentan para la web son las que tienen su raíz en los almacenes de confianza de los sistemas y los navegadores (Mozilla, Apple, Microsoft, Google), a cambio de cumplir las normas del **CA/Browser Forum** (los «requisitos base») y de auditarse. Hay certificados de **validación de dominio** (**DV**, *Domain Validation*: solo se prueba que controlas el dominio), de validación de organización (**OV**, *Organization Validation*) y de validación extendida (**EV**, *Extended Validation*). Hasta 2015, un certificado costaba dinero y papeleo; el protocolo **ACME** (*Automatic Certificate Management Environment*, entorno de gestión automática de certificados; [RFC 8555](https://www.rfc-editor.org/rfc/rfc8555), [2019](https://www.rfc-editor.org/rfc/rfc2019)), con el que **Let's Encrypt** (beta pública desde diciembre de 2015 y disponibilidad general en abril de 2016) automatiza la prueba de control y la emisión, volvió gratuito y automático el DV y hoy emite la mayoría de los certificados de la web.

La confianza tiene un punto débil evidente: **cualquier CA de la lista puede emitir un certificado para cualquier sitio**. En 2011, la CA holandesa **DigiNotar** fue comprometida y se emitieron certificados falsos, entre ellos uno para `*.google.com`, usados para espiar a usuarios en Irán; los navegadores retiraron su raíz y la empresa quebró. En 2017 y 2018, Google y Mozilla dejaron de confiar en los certificados de Symantec (y sus marcas) por emitir certificados sin las validaciones debidas. Es el ataque del intermediario del capítulo 6, resuelto por la infraestructura de **clave pública** (*public key infrastructure*, PKI)... salvo cuando falla la propia infraestructura. Tres mecanismos se crearon para acotar el daño.

**Revocación.** Si la clave privada de un servidor se filtra (Heartbleed, 2014, obligó a revocar y reemitir una enorme cantidad de certificados), hay que invalidar el certificado antes de que venza. Hay dos mecanismos en el [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) y el [RFC 6960](https://www.rfc-editor.org/rfc/rfc6960): la **lista de revocación de certificados** (*certificate revocation list*, CRL), una lista firmada de números de serie revocados que el cliente descarga, y el **protocolo de estado en línea** (*Online Certificate Status Protocol*, OCSP), en que el cliente pregunta a la CA por un certificado. Ambas tienen problemas de privacidad (la CA ve qué sitios visitas) y de disponibilidad: si el servidor de revocación no responde, ¿se rechaza o se acepta el certificado? Los navegadores terminaron por aceptar, y entonces la revocación no protege. Las salidas actuales son el **grapado de OCSP** (*OCSP stapling*: el servidor adjunta la respuesta fresca y firmada), las listas empaquetadas y comprimidas en el navegador (CRLSets en Chrome, CRLite en Firefox), y sobre todo **certificados de vida corta**: el CA/Browser Forum acordó (la votación o *ballot* SC-081, de 2025) bajar el máximo de 398 días a 200 desde marzo de 2026, a 100 desde marzo de 2027 y a 47 desde marzo de 2029. Un certificado que vence pronto no necesita revocarse. Let's Encrypt anunció en 2024 que dejaba de ofrecer OCSP para quedarse con las CRL.

**Transparencia de certificados** (*certificate transparency*, CT, [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) en 2013 y [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162) en 2021). Idea: no impedir que una CA emita un certificado falso, sino **hacerlo imposible de mantener en secreto**. Cada CA registra cada certificado en uno o varios **registros** públicos (*logs*), que son árboles de Merkle (capítulo 5) donde solo se agrega y que dan una **prueba de inclusión**. El registro devuelve una promesa firmada, el **SCT** (*Signed Certificate Timestamp*), que va dentro del certificado; el navegador exige SCT válidos (Chrome desde abril de 2018). Los dueños de dominios y los **monitores** leen los registros y detectan un certificado inesperado para su dominio, con lo que un certificado como el de DigiNotar se descubre en horas. El buscador público de los registros más usado es `crt.sh`.

*Diagrama: **Emisión, registros públicos y revocación.** El titular pide un certificado a la CA con una prueba de control del dominio (1); la CA registra un precertificado en los registros de transparencia (2) y recibe un SCT (3); emite el certificado con los SCT adentro (4); el servidor lo entrega con la cadena (5), y los monitores vigilan los registros (6). Abajo, qué aporta cada mecanismo y por qué la revocación sola no basta.* ([ver el diagrama](https://aaramirez.github.io/criptografia/09-firmas-digitales.html#09-diagrama-6))

### Práctica (en el navegador): Busca en los registros públicos los certificados de un dominio y mira quién los emitió y por cuánto tiempo

Vas a consultar la transparencia de certificados con una herramienta pública, gratuita y sin registro. Abre `https://crt.sh/?q=example.com` (puede tardar unos segundos o dar un tiempo de espera: reintenta) y mira la tabla de resultados. Después abre uno de los certificados (el enlace de su identificador) y compara con lo que viste en tu propia terminal.

1. Anota la columna «Issuer Name» (el emisor) de varios resultados y las columnas «Not Before» y «Not After».
2. Abre un certificado y busca el SAN, `CA:FALSE`, y las líneas `Signed Certificate Timestamp` (los SCT).

**Qué observar:** el mismo dominio tiene muchos certificados a lo largo del tiempo, de emisores distintos, y la diferencia entre «Not Before» y «Not After» es de meses y no de años (la tendencia de la votación SC-081). Cada certificado aparece porque su CA lo registró: quien controle un dominio puede revisar esta lista y detectar un certificado que no pidió. Dentro del certificado se ven los SCT, la promesa firmada de que ya estaba en un registro, y el SAN y `CA:FALSE` de la hoja, igual que en tu `localhost.crt`.

> **Un caso real.** En 2011, usuarios en Irán que visitaban sitios de Google vieron certificados válidos para `*.google.com` que Google no había emitido: la CA holandesa DigiNotar había sido vulnerada y alguien los obtuvo a su nombre. Todos los navegadores los aceptaban porque la raíz de DigiNotar estaba en su almacén de confianza; se descubrió porque Chrome fijaba los certificados de Google y alertó. La respuesta fue retirar la raíz de los navegadores. Dos años después se propuso la transparencia de certificados ([RFC 6962](https://www.rfc-editor.org/rfc/rfc6962)) justo para que algo así no pueda pasar inadvertido.

> **En la práctica.** Una página web solo exhibe la cadena de la hoja y la intermedia; la raíz ya está en el cliente. En una organización: automatiza la emisión y la renovación (ACME), usa certificados de vida corta, vigila los registros de transparencia para tus dominios y guarda las claves privadas en módulos de hardware o gestores de secretos, nunca en el repositorio. Las firmas de software (paquetes, contenedores, cadenas de suministro) usan la misma idea con otra infraestructura, como Sigstore, que se explica en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html); y las firmas de DNSSEC, en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html).

## La idea clave

Una firma prueba que el mensaje lo produjo alguien que tiene la clave privada y que no cambió; un certificado dice de quién es esa clave, y una cadena de certificados sube hasta una raíz en la que el cliente ya confiaba. **La firma prueba quién tiene la clave; el certificado dice de quién es la clave.** Las firmas se rompen casi siempre por un *nonce* mal elegido (ECDSA, Schnorr), y por eso se prefieren las deterministas (Ed25519, ECDSA determinista); y la infraestructura se rompe cuando una CA falla, y por eso se agregaron la revocación, la vida corta y la transparencia.

## Pruébate

### Pruébate

- **¿Por qué el HMAC no da no repudio y una firma sí?**
  Respuesta: Con HMAC, Alicia y Beto comparten la clave y cualquiera de los dos pudo fabricar la etiqueta, así que Beto no puede probar a un tercero que fue Alicia. Con una firma, solo Alicia tiene la clave privada y cualquiera verifica con la pública.
- **¿Por qué no se firma el mensaje directamente con $m^d$?**
  Respuesta: Porque el RSA de libro de texto es multiplicativo y permite falsificar: la firma de $m_1 m_2$ es el producto de las firmas, y se puede elegir $\sigma$ y declarar $m = \sigma^e$. Se firma el hash con un relleno demostrado (PSS).
- **¿Qué tienen en común dos firmas ECDSA hechas con el mismo $k$ y cómo se recupera la clave?**
  Respuesta: Tienen el mismo $r$ (la coordenada $x$ de $kG$). Restando $s_1 k = z_1 + rd$ y $s_2 k = z_2 + rd$ se obtiene $k = (z_1 - z_2)(s_1 - s_2)^{-1}$ y luego $d = (s_1 k - z_1) r^{-1}$.
- **¿Por qué Ed25519 no puede caer por un nonce repetido entre mensajes distintos?**
  Respuesta: Porque el nonce es $r = \text{SHA-512}(\text{prefijo} \,\|\, M)$: depende del mensaje, así que mensajes distintos tienen nonces distintos (salvo una colisión de SHA-512), y no se usa el generador aleatorio.
- **En el lema de extracción de Schnorr, ¿qué hace falta para recuperar $x$?**
  Respuesta: Dos firmas válidas con el mismo $r$ y desafíos distintos: de $g^{s - s'} = y^{e - e'}$ sale $x = (s - s')(e - e')^{-1} \bmod q$. El falsificador se ejecuta dos veces reiniciando el oráculo aleatorio para obtenerlas.
- **¿Para qué sirve la transparencia de certificados, si no impide emitir un certificado falso?**
  Respuesta: Para que un certificado falso no pueda mantenerse en secreto: cada certificado queda en un registro público, y los dueños de dominios lo detectan y piden revocarlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **ASN.1** (*Abstract Syntax Notation One*) y por qué los certificados se codifican con DER y se guardan como **PEM** (*Privacy-Enhanced Mail*, nombre histórico del formato en base64)?
   Pista: busca «ASN.1 DER PEM certificate encoding».
2. ¿Qué es la fijación de certificados (*certificate pinning*) y por qué se abandonó la fijación de claves en los navegadores (HPKP)?
   Pista: busca «HPKP deprecated pinning risks».
3. ¿Qué es una firma de anillo o una firma ciega y qué problema resuelve que una firma normal no?
   Pista: busca «blind signatures Chaum» y «ring signatures».
4. ¿Qué son las firmas de umbral (*threshold signatures*) y por qué importan en una billetera compartida?
   Pista: busca «FROST threshold Schnorr signatures».
5. ¿Qué pasa con la fecha de un certificado cuando el reloj del cliente está mal?
   Pista: busca «certificate validation clock skew NotBefore».
6. ¿Cómo hace OpenSSH con las firmas de certificados de usuario, y en qué se diferencian de X.509?
   Pista: busca «OpenSSH certificates ssh-keygen -s».

## Para saber más

### Para saber más

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) · el perfil de certificados y la validación de cadenas, en inglés
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) · Ed25519 y Ed448, con vectores de prueba, en inglés
- [RFC 6979: Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979) · cómo derivar k sin azar, en inglés
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) · el diseño original de los registros, en inglés
- [NIST FIPS 186-5: Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.186-5) · RSA, ECDSA y EdDSA aprobados, en inglés
- [crt.sh](https://crt.sh/) · buscador público de los registros de transparencia, en inglés
- [CryptoHack: curso «Digital Signatures»](https://cryptohack.org/courses/) · retos sobre firmas y ataques (gratuito, pide cuenta), en inglés

---

# TLS 1.3 y la mensajería cifrada por dentro

*Hasta aquí Alicia tiene todas las piezas sueltas: un cifrado autenticado para el mensaje, un hash y un HMAC para vigilarlo, Diffie-Hellman para acordar una clave con alguien que nunca vio, una firma y un certificado para saber con quién habla. Este capítulo las ensambla en el protocolo que protege casi todo lo que abres en Internet. Sigues un apretón de manos mensaje por mensaje, calculas con tus manos las claves que se derivan de él, ves por qué robar la clave del servidor hoy no abre las conversaciones de ayer y desmontas el doble trinquete de Signal, que lleva esa misma idea hasta la mensajería entre personas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/10-tls-13.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lo que TLS promete: confidencialidad, integridad y autenticación del servidor

Los capítulos anteriores dieron garantías de una en una. El [capítulo 4](https://aaramirez.github.io/criptografia/04-modos-de-operacion.html) hizo que el mensaje de Alicia, `Paga $100 a Beto`, viajara cifrado y con una etiqueta que delata cualquier cambio. El [capítulo 6](https://aaramirez.github.io/criptografia/06-diffie-hellman.html) y el [capítulo 8](https://aaramirez.github.io/criptografia/08-curvas-elipticas.html) le dieron una clave compartida con alguien a quien nunca vio, y el [capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html) le dio el modo de saber de quién es la clave pública que recibe. Este capítulo agrega la última garantía del hilo: que todo eso ocurra **solo, en un parpadeo y sin que Alicia tenga que saber nada de criptografía**. Eso es **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el protocolo que hay detrás del candado del navegador. La versión 1.3 es el [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) (agosto de 2018).

> **Imagínalo así.** Piensa en una llamada a tu banco. Primero se presentan: tú verificas que de verdad es el banco (el servidor se identifica) y los dos acuerdan en voz baja una palabra clave que solo vale para esta llamada (el apretón de manos). Después hablan con esa palabra clave, y cada frase lleva una marca que delataría cualquier alteración (el registro). Al colgar, la palabra clave se olvida: no queda nada que alguien pueda robar mañana.

TLS promete tres cosas, y conviene nombrarlas con cuidado porque no son más ni menos que esas:

- **Confidencialidad** (*confidentiality*): Eva, que ve todos los bytes del cable, no aprende el contenido. Sí ve lo que no se cifra: las direcciones IP, el tamaño y el momento de cada registro y, en una conexión común, el nombre del servidor que el navegador escribe en claro en el primer mensaje (**SNI**, *Server Name Indication*).
- **Integridad** (*integrity*): Malorie no puede cambiar, quitar, repetir ni reordenar un registro sin que el receptor lo note.
- **Autenticación del servidor** (*server authentication*): el navegador sabe que habla con quien posee la clave privada del certificado de ese nombre. La del cliente es opcional y rara en la web.

Por dentro son dos protocolos apilados. El **apretón de manos** (*handshake*) acuerda las claves y autentica al servidor; el **protocolo de registro** (*record protocol*) usa esas claves para proteger cada mensaje con un cifrado autenticado con datos asociados, un **AEAD** (*Authenticated Encryption with Associated Data*), que ya conoces del capítulo 4. TLS corre sobre un canal fiable de bytes, normalmente **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión); **QUIC** lleva TLS 1.3 adentro y reemplaza al registro por sus propios paquetes (está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html)).

*Diagrama: **Las piezas del curso dentro de TLS 1.3.** Abajo, TCP; encima, el apretón de manos hecho de cuatro piezas (Diffie-Hellman efímero, firma del servidor, certificado y **HKDF**, *HMAC-based Key Derivation Function*, la derivación de claves, con **HMAC**, *Hash-based Message Authentication Code*, el código de autenticación con hash); encima, el registro, que protege cada mensaje con un AEAD; arriba, la aplicación y el mensaje de Alicia. Cada caja dice qué capítulo la explica y qué garantía aporta: ninguna pieza nueva, solo el orden en que se combinan.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-1))

TLS 1.3 es el resultado de quitar. La versión 1.2, de 2008, aceptaba decenas de combinaciones de algoritmos y arrastraba opciones heredadas de los años noventa; casi todos los ataques de la década de 2010 se aprovecharon de una de ellas. La 1.3 dejó solo lo que resistió, cifró casi todo el apretón y lo redujo a **un viaje de ida y vuelta** (*round trip*, RTT). Antes de ver qué se quitó, mira el apretón entero.

## El apretón de manos de TLS 1.3, mensaje por mensaje

El navegador abre la conexión TCP y manda el primer mensaje. Todo lo que sigue es lo que muestra la figura.

*Diagrama: **Un viaje de ida y vuelta.** (1) `ClientHello`: versiones, cifrados que acepta, su mitad del intercambio de claves (`key_share`) y el nombre del servidor, todo en claro. (2) `ServerHello`: el cifrado elegido y la mitad del servidor, también en claro. Desde aquí los dos calculan el secreto compartido y todo lo siguiente viaja cifrado (banda azul): (3) `EncryptedExtensions`, (4) `Certificate`, (5) `CertificateVerify`, (6) `Finished` del servidor, (7) `Finished` del navegador. (8) Ya van datos de aplicación. La columna de la derecha dice qué ve Eva en cada mensaje.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-2))

Los mensajes, uno por uno:

1. **`ClientHello`**. El navegador manda 32 bytes aleatorios, la lista de **suites de cifrado** (*cipher suites*) que acepta, la lista de grupos para el intercambio de claves y, esta es la novedad, **ya adivina el grupo** y manda su mitad de Diffie-Hellman: un **`key_share`** con $A = g^a$ para X25519 (32 bytes). En TLS 1.2 había que esperar la respuesta para empezar el intercambio; adivinar ahorra un viaje. Si el servidor no acepta ese grupo, responde con un `HelloRetryRequest` y se paga un viaje más.
2. **`ServerHello`**. El servidor elige un cifrado y manda su mitad, $B = g^b$. Con $A$ y $B$ los dos calculan el mismo secreto $g^{ab}$ (capítulos 6 y 8) y, mezclándolo con el resumen de los dos mensajes vistos, derivan con HKDF las **claves del apretón** (siguiente sección). Desde este momento todo viaja cifrado.
3. **`EncryptedExtensions`**: el resto de las extensiones (por ejemplo, el protocolo de aplicación, `h2` o `http/1.1`).
4. **`Certificate`**: la cadena de certificados X.509 del servidor, que el navegador valida como en el capítulo 9: firmas, fechas, nombre (`subjectAltName`) y raíz de confianza.
5. **`CertificateVerify`**: la **firma** del servidor sobre el resumen de **toda la conversación hasta aquí**, con la clave privada del certificado. Prueba que quien habla tiene esa clave y que firmó *esta* conversación, no otra: la firma incluye una cadena fija de contexto (`TLS 1.3, server CertificateVerify`) para que no sirva en otro protocolo.
6. **`Finished`** del servidor: un HMAC (capítulo 5) del resumen de toda la conversación, calculado con una clave derivada. Confirma que el servidor vio exactamente los mismos mensajes que el navegador.
7. **`Finished`** del navegador: lo mismo en sentido contrario.
8. **Datos de aplicación**, cifrados con las claves de tráfico derivadas al final. El servidor puede mandar datos desde el mensaje 6; el navegador, justo después de su `Finished`.

Dos detalles que sorprenden al verlo en la red. Primero, **un `Finished` es lo que detecta a Malorie**: si en cualquier punto alguien cambió un byte de un mensaje (por ejemplo, quitó de la lista el cifrado más fuerte para forzar uno débil, un **ataque de degradación**, *downgrade attack*), los dos lados tendrán resúmenes distintos, claves distintas y el apretón fallará: el laboratorio de abajo lo hace. Segundo, el apretón mide poco. Con certificados de Ed25519 y X25519, el `ClientHello` mide 219 bytes y el `ServerHello`, 122; el certificado, unos 380; `CertificateVerify`, 72. Lo verás tú mismo en la práctica.

> **Laboratorio interactivo: El apretón de manos de TLS 1.3 animado: cada mensaje, cada clave derivada y lo que Eva ve en cada momento**
>
> Elige los números secretos del navegador (a) y del servidor (b) y avanza con «Paso». En cada mensaje verás qué viaja, qué ve Eva y, en la tabla, las claves que cada lado deriva de verdad con HKDF (los dos lados deben coincidir: el signo «=»). Con los valores por defecto el secreto compartido es 938, el del capítulo 6. Prueba dos cosas. Primero, activa a Malorie: si quita un cifrado de la lista del `ClientHello`, las claves difieren en cuanto se derivan y el navegador no puede abrir el primer registro; si cambia un bit del `Certificate` cifrado, la etiqueta no coincide. Segundo, termina el apretón con el acuerdo «con la clave fija del servidor» y pulsa «Años después»: Eva descifra el pago. Con el Diffie-Hellman efímero, el mismo robo no le sirve de nada; solo la fuerza bruta contra el grupo de juguete la rescata, y deja de ser posible con un grupo de tamaño real.
>
> Las derivaciones son las de verdad: SHA-256, HMAC y HKDF con las etiquetas de la RFC 8446 (comprobadas contra el vector de prueba de la RFC 8448). Lo que se simplifica: el grupo Diffie-Hellman es el de juguete del capítulo 6 (p = 2039, g = 7), los mensajes llevan texto en lugar de las estructuras binarias, la «firma» es un HMAC y el cifrado del registro es un flujo con etiqueta HMAC en lugar de AES-GCM. Con a = 1234 y b = 567 el secreto compartido es 938, el del capítulo 6.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/10-tls-13.html#10-lab-1

### Práctica (en la terminal): Levanta un servidor TLS 1.3 en tu computador, conéctate con `openssl s_client -msg` y lee los mensajes del apretón en el cable

Vas a usar los certificados del capítulo 9 (`ca.crt`, `localhost.key`, `localhost.crt`, de la carpeta `cripto`), sin tocar ningún servidor ajeno. Necesitas OpenSSL 3.x: en Windows viene con Git for Windows (usa Git Bash o su ruta completa, `& "C:\Program Files\Git\mingw64\bin\openssl.exe"`); en macOS, el del sistema es LibreSSL y le faltan opciones: `brew install openssl@3`. Abre **dos terminales** en la carpeta `cripto`. Si no tienes los certificados, créalos con los comandos del capítulo 9, que se repiten aquí (en Git Bash, antepón `MSYS_NO_PATHCONV=1` al `-subj`; en PowerShell van tal cual):

```
openssl genpkey -algorithm ED25519 -out ca.key
openssl req -x509 -new -key ca.key -days 3650 -subj "/CN=Autoridad del curso" -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" -out ca.crt
openssl genpkey -algorithm ED25519 -out localhost.key
openssl req -new -key localhost.key -subj "/CN=localhost" -out localhost.csr
```

El archivo de extensiones de la hoja (`localhost.ext`) y la firma del certificado:

```
# Windows (PowerShell)
Set-Content -Path localhost.ext -Value 'subjectAltName=DNS:localhost','basicConstraints=critical,CA:FALSE','extendedKeyUsage=serverAuth'

# macOS y Linux (y Git Bash)
printf 'subjectAltName=DNS:localhost\nbasicConstraints=critical,CA:FALSE\nextendedKeyUsage=serverAuth\n' > localhost.ext
```

```
openssl x509 -req -in localhost.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 90 -extfile localhost.ext -out localhost.crt
```

En la **terminal 1**, el servidor, que solo acepta TLS 1.3 y el grupo X25519 y que, con `-www`, devuelve una página de estado con lo negociado (se cierra con Ctrl+C):

```
openssl s_server -accept 4433 -cert localhost.crt -key localhost.key -tls1_3 -groups X25519 -www
```

En la **terminal 2**, el cliente, que muestra cada mensaje del apretón (`-msg`) y guarda los secretos de la sesión en un archivo (`-keylogfile`). Cuando termine el apretón, escribe `GET / HTTP/1.0`, dos veces Enter, y mira la página que devuelve el servidor; después `Q` y Enter para cerrar:

```
openssl s_client -connect localhost:4433 -tls1_3 -groups X25519 -CAfile ca.crt -msg -keylogfile claves.log
```

Después repite el cliente **sin** `-groups X25519` (y el servidor sin él): OpenSSL 3.5 trae por defecto un intercambio híbrido con un algoritmo poscuántico, que verás en el capítulo 12. Como paso opcional, instala [Wireshark](https://www.wireshark.org/) ([Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html) explica cómo medir la red), captura la interfaz de bucle local (en Windows, «Adapter for loopback traffic capture») con el filtro `tcp port 4433`, repite la conexión y, en *Edit > Preferences > Protocols > TLS*, apunta *(Pre)-Master-Secret log filename* a `claves.log`: sin él verás los registros opacos de Eva; con él, el apretón descifrado.

**Qué observar:** las líneas `>>>` son lo que manda el cliente y `<<<`, lo que recibe. El `ClientHello` y el `ServerHello` van en claro: en el primero busca `00 2b 00 03 02 03 04` (la extensión `supported_versions`, que dice «1.3») y `00 33 00 26 00 24 00 1d 00 20` seguido de 32 bytes (el `key_share` con $A$ de X25519, `00 1d`). Lo demás también sale **con su nombre** (`EncryptedExtensions`, `Certificate`, `CertificateVerify`, `Finished`) porque `s_client` conoce las claves de su propia sesión y descifra cada registro; mira los `RecordHeader` que lo acompañan: desde `ChangeCipherSpec` (un resto de compatibilidad que no hace nada) cada registro viaja con la cabecera `17 03 03`, la de «datos de aplicación», porque el tipo verdadero (`Handshake`) va **dentro** del cifrado. Eva ve solo esas cabeceras, sin nombres: un observador no distingue el `Certificate` de un dato cualquiera, y esa vista se comprueba con Wireshark en el paso opcional. Fíjate en los tamaños (`length`): con X25519, un `ClientHello` de 219 bytes, un `ServerHello` de 122, un `Certificate` de 384 (con las extensiones del capítulo 9), un `CertificateVerify` de 72 y un `Finished` de 52; con el grupo híbrido por defecto, 1453 y 1210 en los dos primeros. En `claves.log` aparecen los nombres del calendario de la sección siguiente (`CLIENT_HANDSHAKE_TRAFFIC_SECRET`, `SERVER_TRAFFIC_SECRET_0`, …): son justo los secretos que Wireshark necesita para descifrar.

## Secreto hacia adelante: claves efímeras

Hay una pregunta incómoda sobre cualquier protocolo cifrado: **¿qué pasa si alguien graba hoy el tráfico y años después consigue la clave del servidor?** Eva es paciente y el disco es barato. En el TLS de los años noventa y dos mil el navegador elegía una clave de sesión al azar, la cifraba con la clave pública RSA del servidor y la mandaba. Quien algún día obtuviera la clave privada del servidor (por una filtración, una orden judicial, un fallo de aleatoriedad como los del capítulo 7) podía abrir **todas** las grabaciones, de todas las conexiones, de todos los años.

El **secreto hacia adelante** (*forward secrecy*, también *perfect forward secrecy*, PFS) es la propiedad contraria: la compromisión de las claves de largo plazo no revela las sesiones pasadas. Se consigue con la idea del capítulo 6 usada de otra manera: en **cada** conexión, el navegador y el servidor eligen números $a$ y $b$ nuevos, intercambian $g^a$ y $g^b$ y calculan $g^{ab}$; al cerrar la conexión **borran** $a$ y $b$. La clave del servidor deja de proteger secretos y solo firma (el `CertificateVerify`, que prueba que habla con el dueño del certificado y que no hay un intermediario, como en el capítulo 6). Quien la robe después podrá hacerse pasar por el servidor de ahí en adelante, pero no tiene $a$ ni $b$ de ninguna sesión pasada y, para conseguirlos de $g^a$ y $g^b$ en un grupo de tamaño real, tendría que resolver un logaritmo discreto.

*Diagrama: **Qué pasa si años después roban la clave del servidor.** A la izquierda, sin secreto hacia adelante (clave de sesión cifrada con RSA): Eva graba, la clave privada se filtra y todo el pasado queda a la vista. A la derecha, con Diffie-Hellman efímero (el único camino de TLS 1.3): la clave privada solo firma, los números $a$ y $b$ de cada conexión se borraron y no hay nada del pasado que abrir.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-3))

TLS 1.3 hace efímero **todo** el acuerdo de claves: quitó el RSA como transporte de la clave de sesión y el Diffie-Hellman con claves fijas, y solo quedan los intercambios efímeros sobre grupos con nombre (`secp256r1`, `x25519`, y los de campo finito `ffdhe2048` y superiores). El secreto hacia adelante, que en TLS 1.2 era una opción que había que elegir bien, pasó a ser la única forma. El grupo de juguete del laboratorio es justamente lo que *no* debe ser: con $p = 2039$, la fuerza bruta de Eva resuelve el logaritmo discreto en cientos de intentos; con X25519 serían del orden de $2^{126}$ operaciones.

Hay un matiz honesto. El secreto hacia adelante protege las claves de **largo plazo**, no los secretos que el propio servidor guarda en memoria durante la sesión ni lo que se reanuda con claves que sí se conservan: las **llaves de tickets de sesión** (*session ticket keys*) con que el servidor cifra los tickets de reanudación, si no se rotan seguido, vuelven a abrir una puerta al pasado. La sección siguiente muestra un caso peor.

## El calendario de claves con HKDF

Cuando los dos lados tienen $g^{ab}$ todavía no tienen *claves*: tienen un secreto bruto que hay que convertir en varias claves independientes, cada una con su propósito (una para cifrar lo que manda el navegador, otra para lo que manda el servidor, otra para el apretón, otra para los datos). Ese es el trabajo de **HKDF** ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)), que ya viste en el capítulo 5. Tiene dos pasos: `Extract(sal, material)` concentra la entropía de un secreto en una clave uniforme, y `Expand(clave, etiqueta, largo)` saca de ella tantas claves independientes como haga falta, una por etiqueta. TLS 1.3 la usa con HMAC-SHA-256 o HMAC-SHA-384, según el cifrado elegido.

El **calendario de claves** (*key schedule*, sección 7.1 del RFC) es una escalera de tres `Extract`. Cada uno recibe un secreto nuevo y la **sal** del escalón anterior, y de cada escalón salen secretos de tráfico con la función `Derive-Secret(secreto, etiqueta, mensajes)`, que expande con una etiqueta y el **resumen de la conversación hasta ese punto** (`transcript hash`): por eso una conversación alterada da claves distintas.

*Diagrama: **El calendario de claves de TLS 1.3.** Primer escalón: `Extract` con la clave previamente compartida (*pre-shared key*, PSK) o 32 ceros, que da el *Early Secret* (del que salen las claves del 0-RTT). Segundo: la sal es una derivación del anterior y entra $g^{ab}$, que da el *Handshake Secret*, del que salen los secretos de tráfico del apretón de cada lado. Tercero: entran ceros, que da el *Master Secret*, del que salen los secretos de tráfico de aplicación, el secreto exportador y el de reanudación. Cada secreto de tráfico se expande en una clave AEAD y un IV.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-4))

En palabras: primero se obtiene el *Early Secret* a partir de la clave compartida de antemano (si no hay reanudación, 32 ceros). Una derivación (`Derive-Secret(…, «derived», «»)`) lo convierte en la sal del segundo escalón, donde entra $g^{ab}$ y sale el *Handshake Secret*. De él, con el resumen de `ClientHello` y `ServerHello`, salen el `client_handshake_traffic_secret` y el `server_handshake_traffic_secret`: son los que cifran los mensajes 3 a 7. Otra derivación alimenta el tercer escalón y da el *Master Secret*, del que salen, con el resumen hasta el `Finished` del servidor, los secretos de tráfico de la aplicación. De cada `traffic_secret` se obtienen una clave AEAD (`HKDF-Expand-Label(secreto, «key», «», 16 o 32)`) y un **IV** (*initialization vector*, vector de inicialización) de 12 bytes (`«iv»`), y el **nonce** de cada registro es el IV combinado con XOR con el número de secuencia del registro: así el nonce jamás se repite, que era la condición del capítulo 4. Los `Finished` usan una clave más, `finished_key`, derivada del secreto de tráfico del apretón.

Nada de esto es ocultismo: el [RFC 8448](https://www.rfc-editor.org/rfc/rfc8448) publica un apretón completo con **todos** sus valores intermedios, y el laboratorio y los números de abajo salen de ahí. Con el secreto de ejemplo del RFC (32 bytes que empiezan por `8bd4054f…`), el escalón del *Handshake Secret* da `1dc826e9…beac`; el `server_handshake_traffic_secret` es `b67b7d69…ad38`, y de él salen la clave `3fce5160 09c21727 d0f2e4e8 6ee403bc` y el IV `5d313eb2 671276ee 13000b30`. Cualquier implementación que no dé esos mismos bytes con esas mismas entradas está mal. Esa es la lectura de fondo del calendario: es una **función determinista de los mensajes y de los secretos**, sin nada oculto; si los dos lados ven lo mismo, tienen lo mismo.

## Reanudación y 0-RTT, y el riesgo de repetición

Un viaje de ida y vuelta es poco, pero todavía es un viaje. Para visitas repetidas, TLS 1.3 permite **reanudar** la sesión. Al final de un apretón completo, el servidor manda un `NewSessionTicket` (cifrado, dentro del registro): un ticket y una **clave previamente compartida** (PSK) derivada del secreto de reanudación. La próxima vez, el navegador presenta el ticket en el `ClientHello`, y los dos saltan la autenticación con certificados, porque ya se conocen: la PSK entra al primer escalón del calendario (el *Early Secret*) y todo lo demás se deriva igual. Mejor aún, con la PSK el navegador puede cifrar datos de aplicación **en el primer vuelo**, con una clave del *Early Secret*, sin esperar a nadie: eso es **0-RTT** (*zero round-trip time*, «cero viajes»), o **datos tempranos** (*early data*).

El costo del 0-RTT es de seguridad, y el RFC lo dice sin rodeos en su sección 8. Los datos del primer vuelo:

- **No tienen secreto hacia adelante**: están cifrados solo con la PSK, y quien la consiga después los abre.
- **No están protegidos contra la repetición** (*replay*): el servidor no ha aportado nada aleatorio todavía, así que **cualquiera** que copie ese primer vuelo puede mandárselo otra vez, y el servidor, si no tiene defensa, lo procesará de nuevo.

*Diagrama: **El ataque de repetición del 0-RTT.** El navegador manda, en el primer vuelo, un `POST /pagar` con `Paga $100 a Beto`. Malorie copia ese vuelo y, más tarde, lo manda al servidor idéntico. El apretón de Malorie fallará (no tiene la clave de la sesión), pero los datos tempranos ya se ejecutaron: segundo pago. Abajo, las defensas que describe el RFC.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-5))

Fíjate en que Malorie no necesita descifrar nada ni conocer ninguna clave: le basta copiar. Por eso el estándar manda tratar los datos tempranos como **repetibles**: solo debe enviarlos como 0-RTT una petición que se pueda repetir sin daño (un `GET`, no un pago), el servidor debe aceptar cada ticket una sola vez o dentro de una ventana corta (con un registro de tickets vistos, que en varios servidores a la vez es difícil de coordinar), y existe el código HTTP `425 Too Early` ([RFC 8470](https://www.rfc-editor.org/rfc/rfc8470)) para que un servidor diga «esto no lo ejecuto como dato temprano; repítelo después del apretón». El 0-RTT es el mejor ejemplo del capítulo de que **una optimización es una promesa de seguridad más débil**: es opcional, y por defecto muchas bibliotecas lo dejan apagado.

> **En la práctica.** Muchas redes de entrega de contenido (**CDN**, *content delivery network*) aceptan datos tempranos solo en peticiones de lectura y le avisan al servidor de origen con una cabecera (`Early-Data: 1`) para que él decida si las ejecuta. Un servicio de pagos, en cambio, no lo habilita: el 0-RTT se deja para lo que de todas formas se podría repetir.

## Lo que TLS 1.3 quitó y los ataques que lo motivaron

TLS 1.3 es una lista de cosas **que ya no existen**. Cada una tiene un ataque con nombre detrás:

| Quitó | Por qué | Ataque que lo motivó |
|---|---|---|
| RSA para transportar la clave de sesión y Diffie-Hellman con claves fijas | No daban secreto hacia adelante; el RSA permitía oráculos de relleno | Bleichenbacher (1998) y su reaparición, ROBOT (2017); capítulo 7 |
| Cifrados **CBC** (*Cipher Block Chaining*) con **MAC** (código de autenticación) aparte, y **RC4** (*Rivest Cipher 4*, un cifrado de flujo) | El orden «MAC y después cifrar» y el relleno abrían oráculos; RC4 tenía sesgos | BEAST (2011), Lucky 13 (2013), POODLE (2014); capítulo 4 |
| Compresión de datos | Filtraba el tamaño del contenido secreto | CRIME (2012) |
| Renegociación | Permitía mezclar datos de dos apretones | Ataque de renegociación (2009) |
| Grupos Diffie-Hellman propuestos por el servidor | Podían ser débiles o estar trucados | Logjam (2015); capítulo 6 |
| Suites y firmas con MD5 y SHA-1 | Colisiones | MD5 (2004), SHAttered (2017); capítulo 5 |
| El apretón en claro | Todo el certificado y las extensiones eran visibles | Vigilancia y degradación |

De las decenas de suites que ofrecía TLS 1.2 quedan **cinco**, todas AEAD (AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 y dos con **CCM**, *Counter with CBC-MAC*). Y hay una defensa nueva contra la degradación: si un servidor 1.3 negocia una versión anterior porque el cliente solo la ofrecía, escribe una secuencia fija al final de su `random` (`DOWNGRD`); un cliente 1.3 que la vea en una conexión que bajó de versión **aborta**. Así, el truco de POODLE (forzar a un cliente a bajar a **SSL** 3.0, *Secure Sockets Layer*, el nombre anterior de TLS, «porque falló la conexión») ya no funciona contra clientes modernos.

Tres de esos nombres merecen una línea cada uno.

- **BEAST** (*Browser Exploit Against SSL/TLS*, Duong y Rizzo, 2011) explotaba que en TLS 1.0 el vector de inicialización de cada registro CBC era el último bloque cifrado del anterior, **predecible** para quien lo ve. Es el error de IV del capítulo 4, en un protocolo real. Lo arreglaron TLS 1.1 y sus IV explícitos y, hasta que todos migraron, una defensa en el navegador.
- **POODLE** (*Padding Oracle On Downgraded Legacy Encryption*, Möller, Duong y Kotowicz, 2014) es el oráculo de relleno de Vaudenay del capítulo 4 aplicado a SSL 3.0, cuyo relleno ni siquiera quedaba cubierto por el MAC. Se combinaba con la degradación a SSL 3.0.
- **Heartbleed** (CVE-2014-0160, abril de 2014) es de otra especie y conviene separarlo. No fue un defecto del protocolo sino un **error de memoria en una implementación**: la extensión *Heartbeat* de OpenSSL 1.0.1 confiaba en la longitud que anunciaba el que la enviaba y devolvía hasta 64 KiB de memoria del proceso, con claves privadas, cookies y contraseñas, sin dejar rastro. Ningún rediseño del protocolo lo evita; lo evitan las pruebas, los lenguajes con memoria segura y la rapidez para parchar (el [capítulo 3 de Seguridad informática](https://aaramirez.github.io/seguridad-informatica/03-errores-de-memoria.html) explica esa familia de errores). Por eso el secreto hacia adelante no ayuda frente a Heartbleed: la memoria del servidor *contenía* la clave de la sesión en curso.

> **Un caso real.** En abril de 2014, Heartbleed obligó a miles de operadores de servidores web a reemitir sus certificados, cambiar sus claves privadas y pedirle a sus usuarios que cambiaran contraseñas, porque cualquiera que hubiera atendido tráfico con una versión afectada de OpenSSL podía haber perdido su clave privada sin dejar rastro. Mostró cuánto cuesta una clave de largo plazo comprometida y empujó a financiar proyectos de código abierto de uso masivo, como el propio OpenSSL; la revocación de certificados, que ya viste en el capítulo 9, resultó ser el eslabón flojo de la limpieza.

## Mensajería de extremo a extremo: X3DH y el doble trinquete de Signal

TLS protege **un canal** entre un navegador y un servidor. Pero en una app de mensajería, el servidor no debería leer los mensajes: Alicia quiere mandar un mensaje a Beto **de extremo a extremo** (*end-to-end*), cifrado de modo que ni el servidor que lo reenvía pueda abrirlo. Hay dos problemas nuevos. Primero, **Beto puede no estar conectado** cuando Alicia empieza: no hay apretón de manos de ida y vuelta. Segundo, una conversación dura meses y miles de mensajes: ¿qué pasa si en algún momento le roban el teléfono a Alicia? El **protocolo Signal** (Marlinspike y Perrin, 2016, y el que usan Signal, WhatsApp y otras apps) resuelve el primero con **X3DH** y el segundo con el **doble trinquete** (*double ratchet*).

**X3DH** (*Extended Triple Diffie-Hellman*) deja que Alicia acuerde una clave con Beto sin que Beto esté en línea. De antemano, Beto publica en el servidor un **paquete de llaves**: su llave de identidad $IK_B$ (larga duración), una **prellave firmada** $SPK_B$ (*signed prekey*, que cambia de vez en cuando y la firma $IK_B$) y varias **prellaves de un solo uso** $OPK_B$ (*one-time prekeys*). Alicia pide el paquete, comprueba la firma y hace **cuatro** acuerdos de Diffie-Hellman (**DH**, el del capítulo 6), con una llave efímera suya, $EK_A$, que crea en ese instante:

$$
DH_1 = DH(IK_A, SPK_B), \quad DH_2 = DH(EK_A, IK_B), \quad DH_3 = DH(EK_A, SPK_B), \quad DH_4 = DH(EK_A, OPK_B)
$$

y la clave inicial es $SK = KDF(DH_1 \parallel DH_2 \parallel DH_3 \parallel DH_4)$. Manda a Beto, por el servidor, $IK_A$, $EK_A$, cuál prellave usó y su primer mensaje cifrado con $SK$. Cuando Beto se conecta, repite los cuatro cálculos con sus privadas y obtiene la misma clave. Cada uno aporta algo: $DH_1$ y $DH_2$ **autentican** a Alicia y a Beto (solo ellos tienen las privadas de sus llaves de identidad); $DH_3$ y $DH_4$ dan el **secreto hacia adelante** (las efímeras y la prellave de un solo uso se borran). Sin $OPK_B$ el protocolo funciona igual, con un poco menos de protección frente a la repetición.

*Diagrama: **X3DH.** (1) Beto, de antemano, publica sus llaves en el servidor. (2) Alicia pide el paquete. (3) Alicia comprueba la firma de $SPK_B$ y calcula los cuatro Diffie-Hellman y la clave $SK$. (4) Alicia manda sus llaves públicas y el primer mensaje, que el servidor guarda hasta que Beto se conecte. (5) Beto repite los cálculos y obtiene la misma $SK$. El servidor solo distribuye llaves públicas: no puede leer nada.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-6))

Pero una sola clave $SK$ para meses de mensajes sería frágil: quien la robe lee todo, antes y después. El **doble trinquete** ([Perrin y Marlinspike, 2016](https://signal.org/docs/specifications/doubleratchet/)) la convierte en una **corriente de claves nuevas**, con dos engranajes que giran en un solo sentido, como un trinquete mecánico (que gira libre en un sentido y se traba en el otro):

- **Trinquete simétrico**: para cada mensaje, una función de derivación de claves (**KDF**, *Key Derivation Function*) transforma la **clave de cadena** $CK_i$ en la siguiente, $CK_{i+1}$, y en la clave de un solo uso de ese mensaje, $MK_i$. La clave anterior se **borra**. Como la KDF es una función de un solo sentido, quien robe $CK_{i+1}$ no puede reconstruir $CK_i$ ni $MK_i$: eso es **secreto hacia adelante**, mensaje a mensaje (el de TLS lo daba por conexión; este lo da por mensaje).
- **Trinquete de Diffie-Hellman**: cada vez que cambia el sentido de la conversación, el que responde **estrena un par de llaves de Diffie-Hellman** y manda la pública en la cabecera. Los dos calculan un Diffie-Hellman nuevo y lo mezclan con la **clave raíz** $RK$: $RK', CK = KDF(RK, DH(a, B))$. Cada paso inyecta **aleatoriedad fresca** de la que el atacante no sabe nada.

*Diagrama: **El doble trinquete.** Arriba, el trinquete simétrico: la cadena $CK_1 \to CK_2 \to \dots$ produce una clave de mensaje $MK_i$ por mensaje y cada clave de cadena se borra al usarse. En medio, el trinquete de Diffie-Hellman: cada cambio de sentido estrena llaves y renueva la raíz. Abajo, una conversación: Alicia manda $A_1$ y $A_2$ en la misma cadena, Beto responde con $B_1$ (paso de DH) y Alicia contesta con $A_3$ (otro paso). Se obtienen dos propiedades: secreto hacia adelante y seguridad posterior al compromiso.* ([ver el diagrama](https://aaramirez.github.io/criptografia/10-tls-13.html#10-diagrama-7))

La segunda propiedad es la que TLS no tiene y la que hace especial a Signal: la **seguridad posterior al compromiso** (*post-compromise security*, también *break-in recovery* o *self-healing*). Si Eva roba **todo el estado** de Alicia en un momento (las claves de cadena, las llaves privadas, la raíz), puede leer los mensajes siguientes **mientras no haya un paso de Diffie-Hellman completo**, porque calcula las cadenas con lo que robó. Pero en cuanto Alicia estrena un par de llaves nuevo, que Eva no conoce, y Beto responde con otro, la raíz se mezcla con un Diffie-Hellman que Eva no puede calcular y **pierde el hilo**: la conversación se cura sola, sin que nadie haga nada.

> **Laboratorio interactivo: El doble trinquete: envía y recibe mensajes y mira cómo cambian las claves; roba una y comprueba qué mensajes quedan expuestos**
>
> Envía mensajes de Alicia y de Beto y mira cómo, en cada mensaje, la cadena de envío cambia y la clave del mensaje es distinta; en cada cambio de sentido aparece un ◆ y se renueva la raíz. Después elige a quién le roba el estado completo Eva y pulsa «Robar el estado ahora» (o usa el ejemplo). Desde ese momento, el laboratorio simula a Eva con el estado robado, calcula de verdad las claves que logra derivar y descifra lo que puede: los mensajes en rojo son legibles, los verdes ya no. Fíjate en tres cosas: los mensajes anteriores al robo nunca se abren (sus claves se borraron); los que siguen en la misma cadena, sí; y la conversación se cura en cuanto entra una llave de ratchet que Eva no puede calcular.
>
> Cada mensaje usa una clave nueva derivada por HMAC-SHA-256 (trinquete simétrico), y cada cambio de sentido estrena llaves de Diffie-Hellman de juguete (p = 2039, g = 7) que renuevan la raíz (trinquete de DH). Eva es pasiva: ve los mensajes cifrados y sus cabeceras, y desde el robo sigue la conversación con el estado que se llevó. Lo que lee o no lo calcula el laboratorio, no está dicho de antemano.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/10-tls-13.html#10-lab-2

Dos advertencias para no sobreestimarlo. La **autenticación** de X3DH solo es tan buena como la verificación de las llaves de identidad: si Alicia nunca compara el **número de seguridad** (*safety number*) con el de Beto, un servidor malicioso puede darle llaves falsas y hacer de intermediario, el ataque del capítulo 6 (en TLS, esa confianza la dan los certificados; aquí la da la persona). Y el protocolo no protege contra un teléfono comprometido ni contra quien la propia Alicia deje entrar. En 2023 Signal agregó una capa **poscuántica** a X3DH (**PQXDH**, que suma un acuerdo de claves poscuántico al lado de los cuatro Diffie-Hellman; el [capítulo 12](https://aaramirez.github.io/criptografia/12-poscuantica.html) explica por qué). Para **grupos** grandes, el estándar es **MLS** (*Messaging Layer Security*, [RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), 2023), que generaliza estas ideas a árboles de llaves.

## La idea clave

Un protocolo seguro no es una primitiva nueva sino **primitivas seguras combinadas en un orden demostrado**: TLS 1.3 junta un Diffie-Hellman efímero, una firma, un certificado, un HKDF, un HMAC y un AEAD, y cada cambio de orden tiene su ataque. El secreto hacia adelante sale de borrar los números efímeros; la autenticación, de que la firma cubre toda la conversación; la integridad del apretón, de que el `Finished` la resume. Y **cambiar una pieza exige volver a demostrar**: se quitó RSA, CBC y la compresión, se cifró el certificado y se limitó el 0-RTT, y cada cambio salió de un ataque real. La mensajería lleva la misma idea al extremo: con dos trinquetes, las claves se renuevan en cada mensaje y la conversación se cura sola tras un robo.

## Pruébate

### Pruébate

- **¿Qué ve Eva en el apretón de TLS 1.3 y qué no?**
  Respuesta: Ve en claro el `ClientHello` y el `ServerHello` (versión, cifrados, las mitades de Diffie-Hellman, el nombre del servidor) y, de lo demás, solo bytes cifrados con su tamaño y su momento: no ve el certificado ni el contenido. Tampoco ve el tipo de cada registro: todos llegan como «datos de aplicación».
- **¿Por qué cambiar un solo byte del `ClientHello` hace fallar el apretón aunque Malorie no conozca ninguna clave?**
  Respuesta: Porque las claves se derivan con el resumen de la conversación: con un mensaje distinto, el navegador y el servidor derivan claves distintas y no pueden abrir el primer registro cifrado (y, si lo hicieran, el `Finished` de uno no coincidiría con el cálculo del otro).
- **¿En qué se diferencia que la clave del servidor «firme» en TLS 1.3 de que «cifre» en el RSA de TLS 1.2, y por qué eso da secreto hacia adelante?**
  Respuesta: Antes la clave del servidor cifraba la clave de sesión: quien la robara abría todas las grabaciones. Ahora solo firma el `CertificateVerify`; las claves de sesión salen de números $a$ y $b$ efímeros que se borran, así que robarla después no revela ninguna sesión pasada.
- **¿Por qué el 0-RTT no tiene protección contra la repetición y qué se hace?**
  Respuesta: Porque el primer vuelo solo depende de la PSK y de lo que manda el cliente: el servidor no ha aportado nada aleatorio, y un vuelo copiado es idéntico al original. Se manda solo lo que se puede repetir sin daño, se acepta cada ticket una vez o dentro de una ventana corta y el servidor puede responder `425 Too Early`.
- **Las cuatro llaves de X3DH, ¿qué dos propiedades dan y quién las aporta?**
  Respuesta: $DH_1$ y $DH_2$, las de identidad, autentican a los dos; $DH_3$ y $DH_4$, con la efímera y la prellave de un solo uso, dan el secreto hacia adelante, porque esas llaves se borran.
- **En el doble trinquete, ¿qué hace falta para que Eva, que robó el estado de Alicia, deje de leer?**
  Respuesta: Que haya un paso de Diffie-Hellman completo con llaves de ratchet nuevas que Eva no conoce: cuando Alicia estrena un par y Beto responde, la raíz se mezcla con un secreto que Eva no puede calcular y pierde el hilo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la extensión *Encrypted Client Hello* (ECH) y qué problema del nombre del servidor en claro resuelve?
   Pista: busca «Encrypted Client Hello» y «ECH RFC» y mira quién publica sus llaves y dónde.
2. ¿Qué cajas intermedias rompían las primeras pruebas de TLS 1.3 y qué es GREASE, la técnica que se inventó para que los protocolos no se «osifiquen» (*ossification*)?
   Pista: busca «TLS 1.3 middlebox compatibility mode», «protocol ossification» y «GREASE [RFC 8701](https://www.rfc-editor.org/rfc/rfc8701)».
3. ¿Cómo comparten y rotan las llaves de tickets las réplicas de un servicio detrás de un balanceador sin perder el secreto hacia adelante?
   Pista: busca «session ticket key rotation load balancer forward secrecy».
4. ¿Qué problema de la mensajería en grupo no resuelve el doble trinquete de dos personas y cómo lo aborda MLS con árboles de llaves?
   Pista: busca «Messaging Layer Security TreeKEM».
5. ¿Cómo logra la transparencia de claves (*key transparency*) que un servidor de mensajería no pueda dar llaves falsas sin que nadie lo note, y en qué se parece a la transparencia de certificados del capítulo 9?
   Pista: busca «key transparency auditable key directory».
6. ¿Qué hace `KeyUpdate` en TLS 1.3 y por qué hay un límite de registros por clave con AES-GCM?
   Pista: busca la sección 5.5 del [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), «limits on key usage».

## Para saber más

### Para saber más

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) · el estándar completo, en inglés; las secciones 2, 4 y 7.1 son este capítulo
- [RFC 8448: Example Handshake Traces for TLS 1.3](https://www.rfc-editor.org/rfc/rfc8448) · un apretón completo con todos los valores intermedios, ideal para comprobar tu cálculo
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) · cada byte de un apretón explicado, en inglés
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) · la función de derivación que usa el calendario
- [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/) · la especificación de Signal, en inglés
- [The Double Ratchet Algorithm](https://signal.org/docs/specifications/doubleratchet/) · la especificación del doble trinquete, en inglés
- [Quantum Resistance and the Signal Protocol](https://signal.org/blog/pqxdh/) · el anuncio de PQXDH, en inglés
- [RFC 9420: The Messaging Layer Security (MLS) Protocol](https://www.rfc-editor.org/rfc/rfc9420) · cifrado de extremo a extremo para grupos

---

# Pruebas de conocimiento cero y cómputo entre varios

*Hasta ahora, para convencer a alguien de que sabías un secreto había que enseñárselo o, como mucho, usarlo delante de él: la contraseña viaja, la clave firma. Este capítulo muestra algo que parece imposible: demostrar que sabes una clave, un coloreo o un cómputo sin que quien te escucha aprenda nada de ello salvo que es cierto. Verás primero la idea con una cueva, la reescribirás con aritmética modular en el protocolo de Schnorr (con la demostración completa), la volverás una firma con el truco de Fiat y Shamir, la extenderás a todo problema difícil con un coloreo de grafos y recorrerás qué hacen hoy los SNARK y los STARK. Cierra con el reparto de secretos de Shamir y el cómputo entre varios, donde nadie ve el dato de nadie y todos calculan el total.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/criptografia/11-conocimiento-cero.html.

El material de Computación está en proceso de curado: puede tener errores.

## La cueva de Alí Babá: completitud, solidez y conocimiento cero

Imagina que Alicia conoce la palabra que abre una puerta mágica y quiere convencer a Beto de que la sabe, **sin decírsela** y sin que él pueda repetirla después ante nadie. Si la dice, Beto ya la sabe. Si hace abrir la puerta delante de él, Beto la ve abrirse pero eso no prueba nada que no pudiera ser un truco. Quisquater y sus colegas ([«How to explain zero-knowledge protocols to your children»](https://link.springer.com/chapter/10.1007/0-387-34805-0_60), 1989) lo contaron con una cueva.

> **Imagínalo así.** La cueva tiene forma de anillo: una sola entrada, dos pasillos, A y B, que se juntan al fondo en una puerta cerrada con una palabra secreta. Alicia entra por uno de los dos **sin que Beto vea por cuál**. Beto, que espera en la entrada, grita al azar «¡sal por A!» o «¡sal por B!». Si Alicia sabe la palabra, siempre sale por donde él pide: si entró por el otro lado, abre la puerta y cruza. Si no la sabe, solo sale bien cuando entró por el lado que Beto pidió, lo que ocurre la mitad de las veces. Tras diez rondas una mentirosa tiene una probabilidad entre 1024 de no haber fallado nunca.

*Diagrama: **La cueva y las tres propiedades.** Alicia entra por A o por B sin que Beto la vea; Beto grita un lado al azar; Alicia sale por ese lado (siempre si sabe la palabra, la mitad de las veces si no). Se repite $k$ veces. Debajo, las tres propiedades que definen una prueba de conocimiento cero: completitud, solidez y conocimiento cero.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-1))

Las tres propiedades que se buscan, definidas para cualquier prueba interactiva entre una **probadora** (*prover*) y un **verificador** (*verifier*):

- **Completitud** (*completeness*): si el enunciado es cierto y las dos partes siguen el protocolo, el verificador acepta. En la cueva, si Alicia sabe la palabra, nunca falla.
- **Solidez** (*soundness*): si el enunciado es falso, ninguna probadora, por astuta que sea, convence al verificador salvo con probabilidad despreciable. En la cueva, $2^{-k}$.
- **Conocimiento cero** (*zero knowledge*): el verificador no aprende nada más que la verdad del enunciado. La definición es precisa y bella: existe un **simulador** (*simulator*), un algoritmo que **no conoce el secreto**, capaz de fabricar conversaciones que un observador no distingue de las reales. Si se pueden fabricar sin el secreto, las reales no pueden contenerlo.

Mira cómo se fabrica en la cueva. Un guionista que no sabe la palabra graba una «prueba»: entra por un lado al azar, **adivina** qué pedirá Beto y, si adivinó, graba; si no, **rebobina** y repite hasta acertar. Cada ronda de la grabación acaba con «Alicia sale por donde Beto pidió», idéntica a la real. En promedio necesita dos tomas por ronda. Esa grabación no vale nada como prueba para un tercero, porque él sabe que se puede hacer sin la palabra: de ahí que Beto, aunque grabe todo, no pueda usarla para presumir de que Alicia sabe. Esa técnica, el **rebobinado** (*rewinding*), es la herramienta de todas las demostraciones de conocimiento cero que verás. Las tres propiedades vienen de Goldwasser, Micali y Rackoff (1985).

> **Laboratorio interactivo: La cueva: haz de verificador y mira cómo cae la probabilidad de que Alicia mienta, ronda tras ronda**
>
> Elige si Alicia sabe la palabra o miente y pide por qué lado debe salir. Una mentirosa que entra al azar sale bien solo la mitad de las veces: la barra y el número muestran su probabilidad de seguir en pie, $2^{-n}$. Prueba tres cosas. Primero, pide siempre «A»: la mentirosa que **adivina tu costumbre** entra siempre por A y no la pillas nunca; la solidez exige que elijas al azar. Segundo, pulsa «Simular 1000 mentirosas»: tras $n$ rondas quedan cerca de $1000/2^n$. Tercero, mira los dos paneles de abajo: tu grabación y una fabricada sin el secreto son indistinguibles, que es el conocimiento cero.
>
> Elige si Alicia sabe o no la palabra y pide por qué lado debe salir. Una Alicia sin el secreto solo sale si entró por el lado que pediste. Prueba pedir siempre «A» contra la que «adivina tu costumbre»: si no eliges al azar, la solidez desaparece. La grabación fabricada se hace sin secreto: el guionista rebobina hasta que el pedido coincide con la entrada. Semilla fija: la misma secuencia en cada reinicio.
>
> Se usa en la página: https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-lab-1

Hay dos matices que conviene dejar claros desde ahora. Primero, la solidez de la cueva es **estadística**: una mentirosa con suerte pasa una ronda, pero la probabilidad de que pase $k$ seguidas baja exponencialmente. Segundo, no se debe confundir esto con las reducciones de la [teoría de la complejidad](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html): aquellas transforman un problema en otro; aquí, el conocimiento cero es una propiedad de un **protocolo**, y la seguridad depende de una suposición criptográfica (como que el logaritmo discreto es difícil) o de un compromiso, que es lo siguiente.

## Compromisos: guardar un valor en un sobre cerrado

Para llevar la cueva a las matemáticas falta una pieza: la probadora debe **comprometerse** con algo antes de saber qué le pedirá el verificador, como Alicia que entra por un pasillo. Un **compromiso** (*commitment*) es el equivalente digital de meter un valor en un sobre cerrado y entregarlo: el sobre esconde el valor hasta que se abra, y quien lo selló no puede cambiarlo después. Tiene dos fases, **comprometer** y **abrir**, y dos propiedades:

- **Ocultamiento** (*hiding*): el compromiso no revela nada del valor.
- **Ligadura** (*binding*): quien comprometió no puede abrirlo después como un valor distinto.

La construcción más simple usa un hash del capítulo 5. Para comprometer el mensaje $m$, Alicia elige un valor aleatorio $r$ y manda $C = H(r \parallel m)$. Para abrir, revela $r$ y $m$. La ligadura sale de la resistencia a colisiones; el ocultamiento, de que $r$ es aleatorio y largo (sin $r$, quien adivine $m$ en un espacio chico, como «sí» o «no», lo comprobaría probando). Hay un detalle: sin el aleatorio, comprometer un bit con el hash es inútil. Con $m = \text{«Sí»}$ y $r = \text{a3f9}$, $H(\text{Sí}\mid\text{a3f9})$ empieza por `ce5f841916553f29` (con **SHA-256**, *Secure Hash Algorithm* de 256 bits, sobre los bytes UTF-8 de `Sí|a3f9`; sin la tilde daría otro valor); sin el $r$, bastaría hashear «Sí» y «No» para ver cuál coincide.

Hay otra construcción, con aritmética modular, que se lleva bien con Schnorr: el **compromiso de Pedersen** (1991). En el grupo del curso ($p = 467$, $q = 233$, $g = 4$ de orden $q$), alguien elige un segundo generador $h$ **sin que nadie conozca $\log_g h$**. Para este ejemplo $h = g^{100} = 229$ (en la vida real nadie debe saber el 100). Para comprometer $m$ con el aleatorio $r$:

$$
C = g^m \cdot h^r \bmod p
$$

Con $m = 5$ y $r = 77$: $C = 4^5 \cdot 229^{77} \bmod 467 = 52$. Es **perfectamente ocultador**: para cualquier $m'$ existe un $r'$ con $g^{m'} h^{r'} = C$, así que ni con poder de cómputo infinito se sabe cuál es el $m$ real. Es **computacionalmente ligante**: abrir $C$ de dos maneras, $(m, r)$ y $(m', r')$, da $\log_g h = (m - m')/(r' - r)$, es decir, resuelve el logaritmo discreto. Con el 100 a mano se ve: $m' = 6$ se abre con $r' = 70$, porque $4^6 \cdot 229^{70} \bmod 467 = 52$. Quien no conozca el 100 no puede hacerlo. Hay una **dualidad**: el compromiso con hash es ligante y ocultador solo de forma computacional, mientras que Pedersen oculta de forma perfecta y liga de forma computacional. Ninguno puede ser perfecto en las dos cosas a la vez.

## El protocolo de identificación de Schnorr

Ahora la cueva en aritmética. Alicia tiene un secreto $x$ y publica $y = g^x \bmod p$. Quiere probar que **conoce el $x$** que corresponde a $y$, sin decirlo. Con el grupo del curso ($p = 467$, $q = 233$, $g = 4$) y $x = 57$: $y = 4^{57} \bmod 467 = 366$. El protocolo de **Schnorr** (1989) tiene tres mensajes:

1. **Compromiso.** Alicia elige $k$ al azar en $\{0, \dots, q-1\}$ y manda $t = g^k \bmod p$. Con $k = 100$: $t = 229$.
2. **Desafío.** Beto elige $c$ al azar en $\{0, \dots, q-1\}$ y lo manda. Con $c = 77$.
3. **Respuesta.** Alicia manda $s = k + c\,x \bmod q$. Con los números: $s = 100 + 77 \cdot 57 \bmod 233 = 62$.

Beto comprueba $g^s \overset{?}{=} t \cdot y^c \pmod p$. Aquí, $4^{62} = 250$ y $229 \cdot 366^{77} = 250$: acepta. La correspondencia con la cueva es directa: $t$ es el sobre en el que Alicia se comprometió (el pasillo), $c$ es el grito de Beto y $s$ es la salida.

*Diagrama: **Schnorr con los números del curso.** Alicia conoce $x = 57$ y publica $y = 366$. (1) $t = 4^{100} = 229$; (2) $c = 77$; (3) $s = 62$; (4) Beto comprueba $4^{62} = 250 = 229 \cdot 366^{77}$. Abajo, las tres propiedades hechas cuenta: el extractor que recupera $x$ de dos respuestas, el simulador que fabrica una conversación válida sin $x$, y lo que no viaja.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-2))

Las tres propiedades, **demostradas**:

**Completitud.** Si Alicia sigue el protocolo, $g^s = g^{k + c x} = g^k \cdot (g^x)^c = t \cdot y^c$. El exponente se reduce módulo $q$ porque $g$ tiene orden $q$.

**Solidez (extracción por dos conversaciones).** Supón que una probadora cualquiera convence a Beto con probabilidad no despreciable. Se la corre una vez, obtiene $(t, c, s)$; se **rebobina** hasta justo después de que mandó $t$ y se le pide otro desafío $c' \neq c$, obteniendo $(t, c', s')$ con el **mismo** $t$. Ambas aceptan, así que $g^s = t\,y^c$ y $g^{s'} = t\,y^{c'}$. Dividiéndolas, $g^{s - s'} = y^{c - c'}$, y como $c - c'$ es invertible módulo $q$ (es primo),

$$
x = (s - s')\,(c - c')^{-1} \bmod q.
$$

La probadora **conocía** $x$: lo acabamos de sacar de ella. Con números: con el mismo $k = 100$ y $c' = 200$, $s' = 100 + 200 \cdot 57 \bmod 233 = 83$ y $(62 - 83)(77 - 200)^{-1} \bmod 233 = 57$. Esta propiedad, que dos respuestas a un mismo compromiso delatan el secreto, se llama **solidez especial** (*special soundness*) y es la versión exacta de «si no sabe, la cueva la pilla».

**Conocimiento cero (frente a un verificador honesto).** El simulador no conoce $x$: elige $c$ y $s$ al azar y **fija** $t = g^s\,y^{-c} \bmod p$. Con $c = 150$ y $s = 90$ sale $t = 69$ y la comprobación pasa: $4^{90} = 364 = 69 \cdot 366^{150}$. La conversación $(69, 150, 90)$ es válida y la forma de fabricarla no usó $x$. Y su distribución es **la misma** que la real: en una conversación real, $c$ es uniforme, $s = k + c x$ es uniforme porque $k$ lo es (tapa a $x$ como una libreta de un solo uso) y $t$ queda determinado por los dos. En la simulada, $c$ y $s$ son uniformes y $t$ queda determinado igual. Es un conocimiento cero para verificador honesto (**HVZK**, *honest-verifier zero knowledge*); contra uno tramposo que elija $c$ según $t$ hay que enrollar más el protocolo, pero para lo que sigue basta con esto.

Ten presente un detalle que casi derribó firmas reales. **$k$ debe ser nuevo y aleatorio cada vez.** Si Alicia usa el mismo $k$ para dos desafíos, cualquiera que vea las dos respuestas aplica el extractor y sale $x$: es la misma ruptura que el *nonce* repetido de **ECDSA** (*Elliptic Curve Digital Signature Algorithm*) del [capítulo 9](https://aaramirez.github.io/criptografia/09-firmas-digitales.html), con la misma fórmula.

## Fiat-Shamir: de interactiva a no interactiva

Schnorr necesita a Beto en vivo y que su desafío sea realmente aleatorio. Fiat y Shamir (1986) encontraron un truco que lo evita: que el desafío no lo elija Beto sino **una función hash** aplicada a lo que Alicia acaba de mandar. Si el hash se comporta como un oráculo aleatorio, Alicia no puede elegir $t$ para que salga un $c$ cómodo: cualquier cambio de $t$ cambia $c$ a algo imprevisible.

$$
c = H(g, y, t, \text{mensaje}), \quad s = k + c\,x \bmod q
$$

Alicia manda el par $(t, s)$ y Beto recalcula $c$ con el mismo hash y comprueba $g^s = t\,y^c$. Con los números del curso y el mensaje `Paga $100 a Beto`, $c = 132$ (SHA-256 módulo $q$) y $s = 168$; la comprobación $4^{168} = 356 = 229 \cdot 366^{132}$ pasa. Lo que Alicia manda es una **firma de Schnorr**: una prueba de que conoce $x$ **atada a un mensaje** y que cualquiera puede verificar sin hablar con ella. Es la raíz de **EdDSA** (*Edwards-curve Digital Signature Algorithm*, capítulo 9) y de las firmas Schnorr que usa Bitcoin desde 2021.

Un detalle para quien compare con el capítulo 9: allí el mismo mensaje daba $e = 10$ y aquí $c = 132$. No es un error: las entradas del hash difieren (allí $H(r \,\|\, m)$ con $k = 150$ y $r = 317$; aquí $H(g, y, t, m)$ con $k = 100$ y $t = 229$), y otro hash o un compromiso distinto dan otro desafío. Lo que cuenta es que el mismo $c$ se recalcule al verificar.

*Diagrama: **Fiat-Shamir.** A la izquierda, Schnorr interactivo: tres mensajes y Beto debe estar presente. A la derecha, Alicia calcula ella misma el desafío como un hash de $g$, $y$, $t$ y el mensaje y manda solo $(t, s)$: nadie tiene que estar en línea y la prueba queda atada al mensaje.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-3))

El detalle fino es **qué meter en el hash**. Si Alicia deja fuera el mensaje, la prueba sirve para cualquier texto. Si deja fuera $y$ o $g$ (la «versión débil» de Fiat-Shamir), hay ataques reales: varias implementaciones de pruebas de conocimiento cero fueron rotas porque el hash no incluía todo lo que el verificador había visto. Toda Fiat-Shamir necesita además que el hash sea tratado como un oráculo aleatorio, una suposición del capítulo 5 que no se puede demostrar con una función concreta pero que ha sobrevivido décadas. Y la ganancia es enorme: la prueba **no interactiva** se puede publicar, guardar y verificar mil veces, que es lo que se necesita en una cadena de bloques.

## Coloreo de grafos: todo problema en NP tiene una prueba de conocimiento cero

Schnorr prueba un enunciado concreto sobre logaritmos. ¿Hay una prueba de conocimiento cero para **cualquier** enunciado difícil? Goldreich, Micali y Wigderson (1986, publicado en 1991) demostraron que sí: si existen compromisos, **todo problema de NP** (*Nondeterministic Polynomial time*, aquellos cuya solución se comprueba rápido) tiene una prueba de conocimiento cero. Para eso basta una prueba del **3-coloreo** de un grafo, porque el 3-coloreo es NP-completo (la [completitud NP](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) permite traducir cualquier otro problema a él).

Usa el mapa de Ciudad Ejemplo: ocho barrios (vértices) y catorce avenidas (aristas). Alicia dice que **sabe colorear los barrios con tres colores** de modo que dos barrios unidos por una avenida tengan colores distintos (un coloreo propio, para repartir tres tipos de antena sin que dos barrios vecinos usen la misma). No quiere mostrar el coloreo, que es el secreto. Una ronda:

1. Alicia **permuta los tres colores al azar** (por ejemplo, azul pasa a verde, verde a rojo y rojo a azul) y mete el color de cada barrio en un **sobre sellado** (un compromiso de cada color).
2. Beto elige **una avenida al azar** (dos barrios unidos).
3. Alicia **abre los dos sobres** de esa avenida y solo esos.
4. Beto comprueba que los dos colores son **distintos**.

*Diagrama: **Una ronda del coloreo de grafos.** El mapa de Ciudad Ejemplo con todos los barrios en sobres sellados salvo los dos de la avenida que Beto escogió (La Vega y San Rafael), que Alicia abrió: tienen colores distintos. A la derecha, los cuatro pasos y la probabilidad de engaño tras $k$ rondas.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-4))

Las tres propiedades salen igual que en la cueva. **Completitud**: con un coloreo propio, los dos colores de cualquier avenida son distintos, y la permutación los mantiene distintos. **Solidez**: si el coloreo no es propio, alguna avenida tiene dos barrios del mismo color y Beto la escoge con probabilidad al menos $1/14$; en cada ronda la probadora falla con esa probabilidad, y tras $k$ rondas sigue en pie con probabilidad a lo sumo $(13/14)^k$. Con $k = 749$, es menos de $2^{-80}$. **Conocimiento cero**: Beto ve solo dos colores distintos de entre tres, y como la permutación fue al azar, son una pareja cualquiera de colores distintos, igual de probables siempre. El simulador escoge él mismo la avenida, le pone dos colores distintos al azar y a los demás sobres, cualquier cosa (con ocultamiento perfecto, no se distinguen), y rebobina si Beto pide otra avenida. Fíjate en que cada ronda **permuta de nuevo**: si Alicia reutilizara los colores, Beto juntaría información de las rondas y reconstruiría el coloreo avenida por avenida.

La conclusión es teórica pero profunda. Un enunciado cualquiera de NP («existe una solución de este problema», «conozco una clave que abre este cifrado») se traduce a un 3-coloreo con una reducción y se prueba con este protocolo. Es una prueba de **factibilidad**, no de eficiencia: la traducción es enorme y las rondas son miles. Hace falta mucha ingeniería para que sea práctico, que es lo que sigue.

## SNARK y STARK a grandes rasgos, y dónde se usan

Una **prueba sucinta no interactiva de conocimiento** (**SNARK**, *Succinct Non-interactive ARgument of Knowledge*) es una prueba **corta** que se verifica **rápido**, sin importar cuán grande fue el cómputo que prueba. Alicia ejecuta un programa de un millón de pasos y le entrega a Beto una prueba de unos 128 bytes que él verifica en milisegundos sin rehacer ningún paso. Con **conocimiento cero** (el «zk» de los *zk-SNARK*), además esconde los datos de entrada.

La tubería, en cuatro pasos, es siempre la misma: el programa se escribe como un **circuito aritmético** (sumas y productos módulo un primo); el circuito se vuelve un **sistema de restricciones**; las restricciones se codifican como una igualdad entre **polinomios**; y la prueba muestra que esa igualdad se cumple evaluando los polinomios en un punto al azar (si dos polinomios distintos de grado bajo coinciden en un punto aleatorio, fue casualidad con probabilidad despreciable). El punto al azar sale de Fiat-Shamir.

*Diagrama: **SNARK y STARK.** Arriba, la tubería común: programa y dato secreto, circuito aritmético, polinomios, prueba corta. Abajo, la comparación entre el SNARK de tipo Groth16 y el STARK: tamaño, configuración confiable, qué los sostiene y qué pasa frente a lo cuántico.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-5))

Hay dos familias que conviene distinguir:

- **SNARK de tipo Groth16** (Jens Groth, 2016): la prueba mide unos 128 bytes (tres elementos de una curva elíptica) y se verifica en milisegundos. Necesita una **configuración confiable** (*trusted setup*): una ceremonia inicial que genera parámetros y deja un «residuo tóxico» que, si alguien lo conserva, le permite falsificar pruebas. Se apoya en **emparejamientos de curvas elípticas**, que un computador cuántico rompería (capítulo siguiente). Se usa en Zcash (el esquema Sapling, 2018) para transacciones privadas, y en muchas aplicaciones de cadenas de bloques.
- **STARK** (*Scalable Transparent ARgument of Knowledge*, Ben-Sasson y otros, 2018): la prueba es mucho más grande, de decenas a cientos de kilobytes, pero **no necesita configuración confiable** (es *transparente*: los parámetros salen de aleatoriedad pública) y solo usa **funciones hash**, por lo que se cree resistente a lo cuántico. Se usa en los «rollups» de cadenas de bloques, que prueban miles de transacciones con una prueba que verifica la cadena.

Fuera de las cadenas de bloques el uso es más modesto pero crece: probar que tienes más de 18 años sin mostrar la fecha de nacimiento, que un saldo supera un umbral sin mostrarlo, que un modelo se ejecutó correctamente sobre unos datos. Dos advertencias de oficio. Primero, **no uses uno sin una biblioteca revisada y un auditor**: los errores típicos no están en la criptografía sino en el circuito, que puede dejar sin restringir una variable y permitir probar algo falso. Segundo, los SNARK son una zona en rápido movimiento (Plonk, Halo2, Nova, STARK de segunda generación): las cifras de arriba son órdenes de magnitud de las dos familias clásicas.

## Compartir secretos con el esquema de Shamir y el cómputo multipartito

La otra mitad del capítulo cambia de problema: ya no es probar que sabes un secreto sino **repartir** un secreto entre varios para que ninguno lo tenga entero. Es lo que se necesita para una clave maestra de una empresa, que no debe vivir en un solo disco ni en una sola persona. Shamir (1979) lo resolvió con un hecho de la escuela: **por dos puntos pasa una recta; por tres, una parábola**. En general, por $t$ puntos pasa un único polinomio de grado $t - 1$.

**El esquema $(t, n)$.** Para repartir un secreto $s$ entre $n$ personas de modo que **cualesquiera $t$** lo recuperen y **menos de $t$ no sepan nada**:

1. Se elige un primo $p$ mayor que $s$ y que $n$, y un polinomio de grado $t - 1$ con **término independiente $s$** y los demás coeficientes al azar: $f(x) = s + a_1 x + \dots + a_{t-1} x^{t-1} \bmod p$.
2. La parte de la persona $i$ es el punto $(i, f(i))$.
3. Para recuperar, $t$ personas juntan sus puntos e **interpolan** con la fórmula de Lagrange, que da $f(0)$:

$$
f(0) = \sum_i y_i \prod_{j \neq i} \frac{-x_j}{x_i - x_j} \bmod p.
$$

Con los números del curso, $p = 1613$, secreto $1234$, umbral $t = 3$ y $f(x) = 1234 + 166x + 94x^2$, las cinco partes son $(1, 1494)$, $(2, 329)$, $(3, 965)$, $(4, 176)$ y $(5, 1188)$. Con las partes 1, 2 y 3, los coeficientes de Lagrange en 0 son $3$, $-3$ y $1$ (es decir, $3$, $1610$ y $1$ módulo 1613) y $3 \cdot 1494 - 3 \cdot 329 + 1 \cdot 965 = 4460 \equiv 1234 \pmod{1613}$. El secreto sale. Con las partes 2, 4 y 5 también sale. Cualquier tres, el mismo resultado.

**Por qué con dos no se sabe nada** (demostración). Con solo dos partes, $(x_1, y_1)$ y $(x_2, y_2)$, y **cualquier** candidato $s'$ para el secreto, existe **exactamente un** polinomio de grado 2 que pasa por $(0, s')$, $(x_1, y_1)$ y $(x_2, y_2)$ (tres puntos con $x$ distintas determinan una parábola). Esa parábola es igual de verosímil que la real, porque los coeficientes $a_1$ y $a_2$ eran uniformes. Así, para cada uno de los $p$ valores posibles del secreto hay exactamente **una** forma de completar las dos partes, y todas son igual de probables: las dos partes no dan información, ni siquiera con poder de cómputo infinito. Es **secreto perfecto**, el del capítulo 2, repartido.

*Diagrama: **Shamir con umbral 3 de 5.** Con tres partes pasa una sola parábola y su valor en $x = 0$ es el secreto. Con dos partes pasan infinitas parábolas, una por cada secreto candidato: las tres curvas punteadas son tres de las 1613 posibilidades (en el curso los cálculos son módulo un primo y los puntos no forman una curva suave, pero el argumento es idéntico).* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-6))

> **Laboratorio interactivo: El esquema de Shamir: reparte un secreto en cinco partes con un polinomio y reconstrúyelo con tres; con dos, mira por qué cualquier secreto es posible**
>
> Cambia el secreto y los coeficientes del polinomio y mira las cinco partes. Marca los botones de las partes que se juntan: con tres, la tabla hace la interpolación de Lagrange paso a paso y recupera el secreto (prueba con cualquier terna). Con dos, aparece un deslizador: elige un secreto candidato cualquiera y el laboratorio te muestra el polinomio que lo hace consistente con tus dos partes y los valores que predice para las partes que te faltan. Mueve el deslizador y comprueba que **siempre** existe uno: ninguno de los 1613 secretos queda descartado.
>
> El reparto usa el polinomio f(x) = secreto + a₁x + a₂x² en los enteros módulo 1613 (un primo). Con tres partes cualesquiera, la interpolación de Lagrange recupera f(0). Con dos, para **cada** secreto candidato existe un único polinomio de grado 2 que pasa por esas dos partes y por (0, candidato): todos los secretos son igual de posibles, y el candidato que mueves es solo uno de los 1613. Valores por defecto: secreto 1234, f(x) = 1234 + 166x + 94x², partes (1, 1494), (2, 329), (3, 965), (4, 176), (5, 1188).
>
> Se usa en la página: https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-lab-2

**Dos usos reales.** Primero, la **clave maestra** de una autoridad de certificación o de un servicio de custodia: se reparte en $n$ tarjetas y cualesquiera $t$ las juntan en una ceremonia, de modo que ni la pérdida de algunas ni la traición de unas pocas comprometen la clave. Segundo, el **respaldo de una clave de cartera**. Dos cuidados: el reparto es del secreto, pero al **reconstruir** alguien lo ve entero; y las partes no se pueden verificar sin más, un repartidor tramposo puede entregar partes que no encajan (para eso existen los esquemas verificables, de Feldman y de Pedersen, que usan compromisos como los de arriba).

**Cómputo multipartito.** La misma idea sirve para algo más ambicioso: que varios **calculen una función de sus datos sin enseñarse los datos**. Es el **cómputo multipartito seguro** (*secure multi-party computation*, MPC), que nace con el problema de los millonarios de Yao (1982): dos personas quieren saber quién es más rica sin revelar su riqueza. El ejemplo más simple es una suma. Tres áreas de la misma empresa, con ventas de 9, 5 y 8 millones, quieren saber el **total** sin que ninguna conozca las cifras de las otras:

1. Cada una **reparte su dato en tres partes aditivas**, que suman su valor módulo 1000 (por ejemplo, $9 \equiv 417 + 902 + 690$): dos partes al azar y la tercera, la que falta.
2. Cada una manda una parte a cada otra y se queda con la suya.
3. Cada una **suma las tres partes que recibió** (una de cada participante) y publica esa suma.
4. La suma de las tres sumas parciales es el total, 22. Nadie ha visto el dato de nadie: lo que cada una vio es un número uniforme.

*Diagrama: **La suma entre tres áreas con partes aditivas.** Tres áreas (A, B y C) con ventas de 9, 5 y 8 millones. (1) Cada una parte su dato en tres números que suman su valor módulo 1000: $9 = 417 + 902 + 690$, $5 = 123 + 456 + 426$ y $8 = 250 + 300 + 458$ (módulo 1000). (2) Cada una se queda con una parte y manda las otras dos: las flechas llevan el número que viaja (por ejemplo, A manda 902 a B). (3) Cada una suma las tres partes que tiene (790, 1658 ≡ 658 y 1574 ≡ 574). (4) Se publican esas tres sumas y su suma, 2022 ≡ 22 módulo 1000, es el total 9 + 5 + 8. A la derecha, las cuatro fases; lo que cada área ve de las otras son solo números al azar.* ([ver el diagrama](https://aaramirez.github.io/criptografia/11-conocimiento-cero.html#11-diagrama-7))

Para multiplicar hace falta más (las partes de Shamir se multiplican con un paso de reducción de grado) y hay familias muy distintas: los **circuitos cifrados** de Yao y el protocolo de Goldreich, Micali y Wigderson (1987) para dos o más partes. Se usan en subastas, en el análisis de datos de salud entre hospitales, en la detección de fraude entre bancos y en la distribución de claves en billeteras: el ejemplo más citado es una subasta de contratos de remolacha azucarera en Dinamarca (2008), que se resolvió sin que nadie revelara su oferta. La paradoja es la del capítulo: calcular sobre datos que nadie ve.

### Práctica (en la terminal): Ejecuta Schnorr, su extractor, su simulador y Fiat-Shamir con los números del capítulo, y reparte un secreto con Shamir

Solo hace falta Python 3 (3.8 o más), sin instalar nada. En la carpeta `cripto`, crea `schnorr.py` con este contenido y ejecútalo con `python schnorr.py` (en macOS y Linux, `python3`):

```
import hashlib

p, q, g = 467, 233, 4          # el grupo de Schnorr del curso
x = 57                         # el secreto de Alicia
y = pow(g, x, p)               # su clave pública: 366

def H(*partes):
    """El desafío de Fiat-Shamir: SHA-256 de g, y, t y el mensaje, módulo q."""
    texto = "|".join(str(t) for t in partes)
    return int.from_bytes(hashlib.sha256(texto.encode()).digest(), "big") % q

k, c = 100, 77                 # nonce de Alicia y desafío de Beto
t = pow(g, k, p)
s = (k + c * x) % q
print("interactivo:", t, c, s, pow(g, s, p) == t * pow(y, c, p) % p)

c2 = 200                       # extractor: mismo k, otro desafío
s2 = (k + c2 * x) % q
print("extractor: x =", (s - s2) * pow(c - c2, -1, q) % q)

cs, ss = 150, 90               # simulador: sin x
ts = pow(g, ss, p) * pow(y, -cs, p) % p
print("simulador:", ts, pow(g, ss, p) == ts * pow(y, cs, p) % p)

m = "Paga $100 a Beto"         # Fiat-Shamir
cf = H(g, y, t, m)
sf = (k + cf * x) % q
print("Fiat-Shamir:", cf, sf, pow(g, sf, p) == t * pow(y, cf, p) % p)

m2 = "Paga $900 a Beto"        # el error: la misma k para dos mensajes
c_b = H(g, y, t, m2)
s_b = (k + c_b * x) % q
print("misma k, dos mensajes: x =", (sf - s_b) * pow(cf - c_b, -1, q) % q)

P = 1613                       # Shamir: partes y reconstrucción
partes = [(i, (1234 + 166 * i + 94 * i * i) % P) for i in range(1, 6)]
print("partes:", partes)
def f0(pts):
    total = 0
    for i, (xi, yi) in enumerate(pts):
        num = den = 1
        for j, (xj, _) in enumerate(pts):
            if i != j:
                num = num * -xj % P
                den = den * (xi - xj) % P
        total += yi * num * pow(den, -1, P)
    return total % P
print("con 1, 2, 3:", f0(partes[:3]), " con 2, 4, 5:", f0([partes[1], partes[3], partes[4]]))
```

Qué observar: la primera línea imprime `229 77 62 True`, los números del capítulo; el extractor devuelve `57`, el simulador acepta sin conocer $x$ (`69 True`), Fiat-Shamir da `132 168 True` y reutilizar $k$ con otro mensaje devuelve `57` otra vez: es el error que rompió firmas reales. Las dos últimas líneas imprimen las cinco partes y `1234` con cualquier terna. Prueba `f0(partes[:2])` y comprueba que con dos partes **no** sale 1234; cambia el secreto o los coeficientes y regenera las partes. Si algo no salió: `pow(a, -1, m)` necesita Python 3.8 o más.

> **En la práctica.** En la mayoría de los sistemas reales **no se ven** las pruebas de conocimiento cero: están debajo. Las firmas de Schnorr y EdDSA son Fiat-Shamir. Varias monedas con transacciones privadas y varios servicios de identidad digital prueban atributos («mayor de edad», «residente») sin entregar el dato. Y las claves maestras de custodia casi siempre se reparten con Shamir o una variante. Lo que se aprende es el mismo patrón en tres escalas: se prueba algo sin dar lo que lo prueba, y se **reparte** lo que no debe vivir entero en un solo sitio.

## La idea clave

Se puede **probar que se sabe algo sin revelar nada más que eso**, y la prueba tiene tres partes verificables: completitud (si lo sabe, convence), solidez (si no, no convence: se **extrae** el secreto rebobinando) y conocimiento cero (existe un **simulador** que fabrica la conversación sin el secreto). La cueva, Schnorr y el coloreo son la misma forma; Fiat-Shamir cambia a Beto por un hash y la prueba interactiva se vuelve una firma; SNARK y STARK la hacen corta y rápida; y el esquema de Shamir y el cómputo multipartito reparten el secreto y el cálculo para que ninguno vea el dato entero.

## Pruébate

### Pruébate

- **En la cueva, ¿por qué Beto debe elegir el lado **al azar** y no puede, por ejemplo, alternar A, B, A, B?**
  Respuesta: Porque una mentirosa que adivine su costumbre entra siempre por el lado que sabe que él pedirá y no falla nunca: la solidez exige que el desafío sea impredecible, y por eso Fiat-Shamir lo saca de un hash que Alicia no puede manipular.
- **¿Qué es un simulador y por qué su existencia prueba el conocimiento cero?**
  Respuesta: Es un algoritmo que **no conoce el secreto** y fabrica conversaciones indistinguibles de las reales. Si se pueden fabricar sin el secreto, las reales no lo contienen: lo que ve el verificador lo habría podido generar él solo.
- **En Schnorr, dadas dos respuestas $s$ y $s'$ a desafíos $c \neq c'$ con el mismo compromiso $t$, ¿cómo se obtiene $x$? Haz la cuenta con $s = 62$, $s' = 83$, $c = 77$, $c' = 200$.**
  Respuesta: $x = (s - s')(c - c')^{-1} \bmod q$. Aquí $(62 - 83)(77 - 200)^{-1} = (-21)(-123)^{-1} \bmod 233$, que da $57$.
- **¿Por qué reutilizar $k$ en dos firmas de Schnorr o dos de ECDSA revela la clave privada?**
  Respuesta: Porque las dos respuestas comparten el compromiso, que es exactamente la situación del extractor: dos ecuaciones $s = k + c x$ y $s' = k + c' x$ con la misma incógnita $k$ y con $c$ y $c'$ conocidos se resuelven para $x$.
- **En Fiat-Shamir, ¿qué le pasa a la seguridad si el hash no incluye el mensaje o la clave pública?**
  Respuesta: Sin el mensaje, la prueba sirve para cualquier mensaje; sin la clave o el generador, el desafío no queda atado a lo que el verificador ve y hay ataques reales de falsificación. El hash debe recibir todo lo que la prueba afirma.
- **En el coloreo de grafos, ¿por qué hay que permutar los colores en cada ronda?**
  Respuesta: Porque si se reutilizaran, las avenidas que Beto va pidiendo ronda tras ronda le irían dando los colores de todos los barrios y reconstruiría el coloreo. Con una permutación nueva, cada ronda es una pareja de colores distintos cualquiera.
- **Con el esquema de Shamir $(3, 5)$, ¿por qué dos partes no dan ninguna información y tres sí lo dan todo?**
  Respuesta: Con dos partes, para cada secreto candidato existe exactamente una parábola que pasa por los tres puntos, y todas son igual de probables: las partes son compatibles con los 1613 secretos. Con tres, hay una única parábola y su valor en 0 es el secreto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una prueba de conocimiento (*proof of knowledge*) y una prueba de pertenencia a un lenguaje, y por qué Schnorr es de las primeras?
   Pista: busca «proof of knowledge vs proof of membership» y la definición con extractor.
2. ¿Cómo se construye, con el resultado de Canetti, Goldreich y Halevi (1998), un esquema seguro con un oráculo aleatorio pero inseguro con cualquier hash concreto, y qué ataques reales a Fiat-Shamir salieron de ahí?
   Pista: busca «Canetti Goldreich Halevi random oracle methodology» y «Fiat-Shamir attacks».
3. ¿Cómo funciona una ceremonia de configuración confiable, como la de Zcash, y qué garantiza que un solo participante honesto basta?
   Pista: busca «Zcash Powers of Tau ceremony» y «MPC trusted setup».
4. ¿Qué es una prueba de rango (*range proof*) y cómo prueba Bulletproofs que un valor comprometido está entre 0 y $2^{64}$?
   Pista: busca «Bulletproofs short proofs for confidential transactions».
5. ¿Qué hace la «identidad digital con pruebas de conocimiento cero» en las propuestas de credenciales verificables?
   Pista: busca «anonymous credentials BBS+ zero-knowledge».
6. ¿Cuál es la diferencia entre el cómputo multipartito y el cifrado homomórfico, y cuándo conviene cada uno?
   Pista: busca «MPC vs fully homomorphic encryption trade-offs».

## Para saber más

### Para saber más

- [How to Explain Zero-Knowledge Protocols to Your Children](https://link.springer.com/chapter/10.1007/0-387-34805-0_60) · Quisquater y otros, 1989; la cueva original, en inglés
- [The Knowledge Complexity of Interactive Proof Systems](https://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Proof%20Systems/The_Knowledge_Complexity_Of_Interactive_Proof_Systems.pdf) · Goldwasser, Micali y Rackoff, 1989 (1985 en congreso); la definición
- [How to Share a Secret](https://web.mit.edu/6.857/OldStuff/Fall03/ref/Shamir-HowToShareASecret.pdf) · Shamir, 1979; el artículo de dos páginas y media
- [A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) · Boneh y Shoup, en línea; los capítulos de pruebas de conocimiento cero y de Schnorr
- [Why and How zk-SNARK Works](https://arxiv.org/abs/1906.07221) · Maksym Petkus, una introducción matemática, en inglés
- [STARK 101](https://starkware.co/stark-101/) · un curso paso a paso para construir un STARK, en inglés
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) · una Fiat-Shamir en la práctica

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
