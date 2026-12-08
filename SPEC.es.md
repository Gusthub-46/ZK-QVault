# ZK-QVault — Especificación Criptográfica y Producto v1.2

**Especificación Técnica v1.2 | Diciembre 2026**
**Autor:** Gustavo — [@Gusthub-46](https://github.com/Gusthub-46)
**Repo:** github.com/Gusthub-46/ZK-QVault
**Licencia:** MIT

> «No confíes en nosotros. Verifica sin que veamos tu dato.»

**Síntesis Ejecutiva:** Custodia post-cuántica verificable sin exposición de contenido. Un compromiso de almacenamiento o interceptación hoy mantiene la confidencialidad computacional frente a adversarios con capacidades cuánticas futuras.

**Clasificación:** Sistema Nivel 3 (Aislamiento + ZKP + PQC) sobre base estandarizada Nivel 2, con abstención deliberada de primitivas experimentales (Nivel 1).

**Qué NO es:** ZK-QVault no es una wallet ni una blockchain. Es una capa de custodia verificable.

---

## 1. Resumen y Alcance

ZK-QVault formaliza una arquitectura de custodia, control de acceso y verificación basada en cuatro principios:

(i) aislamiento estricto por compartimentos de confianza,
(ii) pruebas de conocimiento cero (ZKP) basadas exclusivamente en funciones hash resistentes a colisiones,
(iii) encapsulación de claves y firmas digitales post-cuánticas estandarizadas,
(iv) cripto-agilidad modular.

Desacopla el dato en claro, los compromisos verificables, la custodia de claves y el almacenamiento de cargas cifradas. Objetivo principal: mitigar compromiso parcial de infraestructura y el modelo Harvest Now, Decrypt Later.

## 2. Arquitectura y Fronteras de Confianza

Cuatro compartimentos lógico-criptográficos (C0, C1, C2, C3), interconectados mediante canales autenticados mutuamente con intercambio de claves híbrido (X25519 + ML-KEM-768). Los identificadores de suite (KEM, AEAD, Sig, Com, ΠZK) operan como parámetros negociables.

### C0 — Origen y Enlace (Client Vault)
Único dominio donde el mensaje `m` existe en texto plano. Fragmenta en bloques `{si}`, genera DEK efímeras, computa compromisos `cm`, genera pruebas `π` y reconstruye `m` tras verificar integridad.

### C1 — Políticas y Autorización Umbral con HSM
Separa autorización umbral 2-de-3 del desencapsulado dentro de un HSM. La clave privada `dkC1` reside en alta disponibilidad (clúster activo/respaldo con rotación versionada) y nunca se exporta ni se reconstruye en memoria de aplicación.

Para autorizar una apertura, al menos 2 de 3 nodos verifican la prueba y la regla vigente y emiten firmas ML-DSA. Solo ante quórum válido el HSM ejecuta `KEM.Decaps` sobre `ctkem` hacia el canal cifrado con C0.

### C2 — Almacenamiento Ciego (Blind Storage Plane)
Persiste únicamente pares opacos `(h, c)`, donde `h = Hhandle(cm, salt)`. Carece de material de clave, reglas de autorización, identidades o metadatos semánticos.

### C3 — Verificación y Registro Ancla (ZK Verifier & Ledger)
Verifica pruebas `π` y firmas `σ`, ancla compromisos `cm` en registro apéndice-solo, mantiene conjunto atómico de anuladores `N` y consulta lista de revocación `RL` firmada por C1.

Por defecto, C3 es operado por el cliente en su propia nube — ZK-QVault provee software y testigo externo — y publica periódicamente una raíz de Merkle firmada con ML-DSA en un testigo independiente para evidencia verificable ante rollback o censura. Puede operar como servicio gestionado con Merkle público si el cliente lo requiere.

## 3. Modelo de Amenazas

**A - Harvest Now, Decrypt Later:** Adversario pasivo que captura tráfico o exfiltra C2 en 2026 y retiene hasta tener CRQC. Mitigación: ML-KEM-768, AES-256-GCM, rotación periódica.

**B - Compromiso de Compartimento Único:** Compromete C2, C3 o un único nodo de C1. Mitigación: Ningún compartimento reúne la tupla `(si, DEK, P)` ni el quórum requerido por el HSM.

**C - Ataque Activo Combinado y Repetición:** Compromete C2, obtiene 1 firma de C1 e intenta replay sobre C3. Mitigación: Quórum 2-de-3 con ML-DSA + `dk` en HSM, vinculación contextual en AAD y verificación atómica de anuladores frescos `nf ∉ N` en C3.

**D - Compromiso del Punto Final C0:** Se asume integridad de C0 durante ventanas locales de Seal/Unseal. Compromiso total del dispositivo en runtime queda fuera del alcance criptográfico, acotándose con aislamiento de memoria y borrado seguro de DEK y `r`.

## 4. Formalización Matemática

Sea `λ = 256` el parámetro de seguridad nominal. `M = {0,1}*` particionado en fragmentos `si ∈ M`, `Ksym = {0,1}^256`, `Com = {0,1}^256`, identificador de política `p = Hpol(P) ∈ {0,1}^256`.

### 4.1 Tupla de Primitivas

Instancia base `ΣQV = (KEM, AEAD, Sig, Com, ΠZK)`:
