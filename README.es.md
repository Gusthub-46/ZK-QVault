# Zk-QVault

Custodia verificable con STARK hash-based (sin Groth16, sin PLONK, sin BN254), ML-KEM + ML-DSA, para migración sin exponer pubkey.

> No vamos a ganar la carrera cuántica construyendo muros matemáticos más altos, sino haciendo que los datos sean efímeros (inútiles para el HNDL), que las identidades en Web3 sean invisibles y mutables (inmunes al Q-Day) y que la validación dependa de la física del hardware y el tiempo real (donde el cálculo cuántico no tiene ventaja).

## Autor del Concepto

**Gustavo Tous A.**
Aficionado y entusiasta del análisis de datos, blockchain, AI, IoT, Machine Learning, Robótica y criptografía post cuántica, asistido por AI.
Venezolano en Santiago, Chile.

## Estado

Especificación conceptual abierta. **No auditada. No lista para producción. No es un producto.**

No vendo custodia, asesoría ni licencias. Es un aporte abierto para revisión, mejora, uso o descarte.

## El Problema

1.  **HNDL - Harvest Now, Decrypt Later:** Hoy cosechan datos encriptados y esperan 10 años a tener computadora cuántica para abrirlos.
2.  **Q-Day:** El día que una cuántica rompa ECDSA y exponga todas las pubkeys viejas. Todos los fondos atados a una pubkey expuesta quedan vulnerables.
3.  **Riesgo BN254 / Groth16:** BN254, la curva que usa Groth16, debe tratarse ahora como insegura, incluso ante atacantes clásicos. La privacidad construida sobre ella está en riesgo.

No vamos a ganar construyendo muros más altos. Las curvas se rompen. Los algoritmos envejecen.

## La Idea en 1 Línea

Probar que un dato cumple una política, sin revelar el dato. Y custodiarlo de forma que nadie solo tenga la llave.

## Los 3 Principios

### 1. Datos Efímeros - Inútiles para el HNDL
Si el dato expira, se destruye después de usarlo y nunca queda guardado para siempre, no hay nada que cosechar. El HNDL se queda sin comida.

### 2. Identidades Invisibles y Mutables - Inmunes al Q-Day
Si tu identidad no expone tu pubkey, y podés rotarla sin perder tu historia, el Q-Day no te pega.

### 3. Validación desde la Física del Hardware y el Tiempo Real
La cuántica es buenísima para cálculo matemático. Es pésima para falsificar física.
Un HSM que dice "yo estoy acá, ahora, con este chip, en este segundo", con quorum 2-de-3 y timestamp, no se rompe con Shor. Porque no es un problema de matemáticas, es un problema de estar presente.

## Arquitectura

**C0 - Origen:** El dato se crea y se sella en origen. Nunca se expone en texto plano fuera del origen.

**C1 - Política + HSM 2-de-3:** Cumplimiento de política + Módulo de Seguridad de Hardware. Nadie puede abrir solo. Requiere quorum 2-de-3.

**C2 - Almacenamiento Ciego:** El almacenamiento es ciego. La capa de almacenamiento nunca ve el texto plano, solo compromisos y blobs encriptados.

**C3 - Verificador + Ledger:** Verificador STARK + ledger inmutable. Cualquiera puede verificar que la custodia fue correcta, sin ver el dato.

## Flujo Operativo

**Seal:** Encripta en origen + genera prueba ZK de cumplimiento.
**Unseal:** Requiere quorum 2-de-3 + nullifier fresco. Nadie solo tiene la llave.

## Decisiones Técnicas Clave

- **ZKP = STARK hash-based ÚNICAMENTE.** Excluye explícitamente Groth16, PLONK y BN254.
- **KEM = ML-KEM** (NIST PQC)
- **Firma = ML-DSA** (NIST PQC)
- **Sin exposición de pubkey** durante migración o custodia.
- **Migración voluntaria.** Sin congelar monedas no migradas. Sin cambio de protocolo requerido. Sin consenso necesario.
- **Sin trusted setup.**

## Por Qué No Groth16 / BN254

Ethereum Foundation ha señalado que BN254 debe tratarse ahora como insegura.
Zk-QVault fue diseñado desde el día 1 sin ella. No hay BN254 que romper, no hay trusted setup en que confiar.

## Licencia

**CC BY 4.0** - Podés usarlo, copiarlo y mejorarlo, citando al autor original.

Si lo implementás, lo corregís o lo auditás, por favor citame como autor del concepto inicial.

## Contacto / Revisión

Abrí un Issue o Pull Request en este repo.
Si tiene un error, prefiero saberlo ahora.