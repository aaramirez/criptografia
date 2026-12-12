---
titulo: "Seguridad demostrable: secreto perfecto, juegos y reducciones"
curso: "Criptografía"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
