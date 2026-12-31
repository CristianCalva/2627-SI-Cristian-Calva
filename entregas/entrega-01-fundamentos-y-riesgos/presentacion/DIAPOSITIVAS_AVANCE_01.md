---
marp: true
theme: default
paginate: true
size: 16:9
header: "Seguridad Informática (UEA-L-UFPTI-015) — Entrega 01 — UPA-CM"
footer: "Universidad Estatal Amazónica — Modelo académico anonimizado (solo documental)"
---

# Guía de Prácticas #01 — Entrega 01
## Fundamentos, estándares y gestión de riesgos

**Caso modelo:** Universidad Pública Amazónica (`UPA-CM`)  
**Equipo:** Integrantes identificados únicamente en el EVA.
**Fecha:** 18 de diciembre de 2026

> Entrega exclusivamente documental: sin escaneos, pruebas activas ni datos internos reales.

---

## 1. Contexto y procedencia de los datos

- Institución pública de educación superior en la Amazonía ecuatoriana, con matriz y dos sedes. 🟢
- Más de 6.500 estudiantes, docentes, personal administrativo y usuarios externos. 🟢
- Equipo TIC modelado: 10 especialistas en redes, sistemas, bases de datos, soporte y seguridad. 🟣
- Servicios: SGA/SIAD, EVA (Moodle), correo/M365, biblioteca virtual y portales web. 🟢🟣

**Convención:** 🟢 público verificado · 🟣 generado para el modelo · 🟢🟣 mixto · ⚪ juicio del analista.

> El nombre `UPA-CM`, la arquitectura interna y el equipo TIC son datos generados. El caso es académico y no representa una red real.

---

## 2. Hallazgos principales

| Indicador | Resultado | Lectura clave |
| --- | :---: | --- |
| Activos inventariados | **18** | Se cubren las 9 categorías solicitadas |
| Activos críticos | **9 (50%)** | Total CID entre 8 y 9 |
| Riesgos críticos | **4 (33%)** | `R-01` a `R-04`, atención inmediata |
| Riesgos altos o críticos | **9 (75%)** | Requieren intervención prioritaria |

---

## 3. Activos y clasificación CID

Escala de valoración: Confidencialidad, Integridad y Disponibilidad de **1 a 3**.  
`Total = C + I + D`; crítico: `8–9` · alto: `7` · moderado: `5–6` · bajo: `3–4`.

| ID | Activo | C | I | D | Total | Criticidad |
| :---: | --- | :-: | :-: | :-: | :-: | :---: |
| `ACT-05` | Base de datos académica | 3 | 3 | 3 | **9** | Crítico |
| `ACT-07` | SGA/SIAD y EVA | 3 | 3 | 3 | **9** | Crítico |
| `ACT-11` | Identidad / SSO / LDAP | 3 | 3 | 3 | **9** | Crítico |
| `ACT-03` | Servidores de aplicaciones | 3 | 3 | 3 | **9** | Crítico |
| `ACT-12/13` | Datos DBU, TH y finanzas | 3 | 3 | 2 | **8** | Crítico |

> El inventario completo (`ACT-01` a `ACT-18`) está en `evidencias/inventario-activos-cid.csv`.

---

## 4. Diagrama general y brechas iniciales

![bg right:58% fit](../evidencias/diagrama-entorno-upa-cm.svg)

**Estado inicial modelado:** firewall básico, HTTPS y SSO/LDAP.

**Brechas identificadas:** no existen WAF, IDS/IPS, MFA obligatorio, EDR, SIEM, respaldo 3-2-1 inmutable ni segmentación estricta por VLAN/ACL.

> El diagrama inicial detallado, con controles existentes y ausentes, está en `evidencias/03_diagrama_general_entorno_inicial.md` y su archivo editable `.drawio`.

---

## 5. Fundamentos, estándares y controles

- **8 conceptos aplicados:** confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad.
- **ISO/IEC 27001:2022:** SGSI, contexto, riesgos y mejora continua.
- **ISO/IEC 27002:2022:** controles organizacionales, físicos y tecnológicos.
- **NIST CSF 2.0:** Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar.
- **CIS Controls v8 IG1:** línea base proporcional para el equipo TIC.

**Medidas prioritarias:** MFA, mínimo privilegio, consultas preparadas, EDR, parches, respaldo 3-2-1, VLAN/ACL, logs centralizados, cifrado y control físico.

---

## 6. Matriz de riesgos 5 × 5

`Nivel = Probabilidad (1–5) × Impacto (1–5)`

| ID | Activo / amenaza | P × I | Nivel | Tratamiento |
| :---: | --- | :---: | :---: | --- |
| `R-01` | SSO / robo de credenciales y phishing | **5 × 5 = 25** | **Crítico** | MFA + SIEM |
| `R-02` | BD académica / ataques SQLi | **4 × 5 = 20** | **Crítico** | Consultas preparadas + mínimo privilegio |
| `R-03` | Estaciones / ransomware | **4 × 5 = 20** | **Crítico** | EDR + respaldo 3-2-1 |
| `R-04` | SGA/EVA / ataques web | **4 × 4 = 16** | **Crítico** | WAF + revisión OWASP |
| `R-07` | DBU y finanzas / acceso no autorizado | **3 × 5 = 15** | **Alto** | RBAC + logs |

> La matriz completa contiene 12 riesgos y está en `evidencias/matriz-riesgos-upa-cm.csv`.

---

## 7. Mapa de calor y priorización

| P \\ I | 1 | 2 | 3 | 4 | 5 |
| :---: | :-: | :-: | :---: | :---: | :---: |
| **5** | 5 | 10 | 15 | 20 | **25: R-01** |
| **4** | 4 | 8 | **12: R-05, R-08** | **16: R-04** | **20: R-02, R-03** |
| **3** | 3 | 6 | **9: R-11** | **12: R-06, R-09** | **15: R-07** |
| **2** | 2 | **4: R-12** | 6 | **8: R-10** | 10 |
| **1** | 1 | 2 | 3 | 4 | 5 |

**Criterio:** se priorizan nivel, impacto operativo, costo y esfuerzo de mitigación.

---

## 8. Plan de tratamiento

| Horizonte | Riesgos | Acción principal |
| :---: | :---: | --- |
| **0–30 días** | `R-01`–`R-04` | MFA, consultas preparadas, EDR, respaldo 3-2-1 y WAF |
| **1–3 meses** | `R-05`–`R-09` | RBAC, logs, Wi-Fi 802.1X, hardening, DMARC y VLAN/ACL |
| **3–6 meses** | `R-10`–`R-12` | Pruebas de restauración, BYOD/cifrado y revisión dual |

**Riesgo prioritario:** `R-01` se mitiga en 0–30 días con MFA obligatorio, bloqueo por intentos y alertas de inicio de sesión.

---

## 9. Conclusiones

1. `UPA-CM` permite analizar una institución universitaria sin exponer datos sensibles ni infraestructura real.
2. El inventario reúne **18 activos** en **9 categorías**; **9 activos (50%)** son críticos.
3. La matriz identifica **4 riesgos críticos** y **5 altos**; el principal es `R-01` con nivel **25**.
4. Las medidas propuestas son trazables a ISO/IEC 27001/27002, NIST CSF 2.0 y CIS Controls v8 IG1.

> Próximo paso: Entrega 02 — seguridad web, OWASP y laboratorio controlado.

**Gracias por su atención.**
