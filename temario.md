---
titulo: "Tabla de contenido"
curso: "Criptografía"
url: https://aaramirez.github.io/criptografia/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
