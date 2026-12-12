---
titulo: "Pruebas de conocimiento cero y cómputo entre varios"
curso: "Criptografía"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/criptografia/11-conocimiento-cero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
