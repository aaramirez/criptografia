---
titulo: "Modos de operación y cifrado autenticado"
curso: "Criptografía"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/criptografia/04-modos-de-operacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
