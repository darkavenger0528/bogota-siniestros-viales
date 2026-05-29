# 🚦 Análisis de Siniestros Viales en Bogotá D.C.

Análisis exploratorio de patrones espacio-temporales de accidentes de tránsito en Bogotá, usando datos abiertos de la ciudad. Base para un futuro modelo de predicción de eventos que afectan la movilidad urbana.

> Universidad EAN — Curso DataXperience  
> Autores: Justin Thomas Moreno Solano   
> Entrega: Marzo 2026

---

## Objetivo

Identificar en qué horarios, días, localidades y corredores viales se concentran los siniestros de mayor gravedad en Bogotá, y explorar la relación entre clase de accidente, gravedad y localización como insumo para predecir eventos que bloqueen el tráfico.

### Preguntas de investigación

1. ¿En qué franjas horarias y días de la semana se concentran los siniestros más graves?
2. ¿Qué localidades y corredores viales presentan mayor frecuencia de accidentes?
3. ¿Cómo se relacionan gravedad, clase de accidente y localización con la afectación al tráfico?

---

## Dataset

**Histórico de Siniestros de Tránsito — Bogotá D.C.**  
Fuente: [Datos Abiertos Bogotá](https://datosabiertos.bogota.gov.co/dataset/historico-siniestros-bogota-d-c)

| Característica | Valor |
|---|---|
| Registros | 199.146 siniestros |
| Columnas | 16 variables |
| Cobertura temporal | 2017 – 2025 |
| Georreferenciación | Latitud, Longitud, Localidad, Dirección |

Variables clave: `FECHA_HORA_ACC`, `GRAVEDAD`, `CLASE_ACC`, `LOCALIDAD`, `LATITUD`, `LONGITUD`

---

## Metodología

```
Fase 1 → Definición del problema y preguntas de investigación
Fase 2 → Carga e inspección inicial del dataset
Fase 3 → Diagnóstico de calidad de datos (nulos, duplicados, tipos)
Fase 4 → Limpieza y transformación
Fase 5 → Análisis exploratorio (EDA)
```

### Decisiones de limpieza destacadas

- Conversión de `FECHA_OCURRENCIA_ACC` y `FECHA_HORA_ACC` a `datetime` para análisis temporal.
- Eliminación de 46 registros sin `LOCALIDAD` (0.02% del total) — variable clave para análisis espacial.
- Conservación de nulos en `CIV` y `PK_CALZADA` — no son variables centrales del análisis.

---

## Requisitos

```bash
pip install pandas matplotlib seaborn jupyter
```

O con conda:
```bash
conda install pandas matplotlib seaborn jupyter
```

---

## Cómo ejecutar

```bash
jupyter notebook Proyecto_DataXperience_Justin_Moreno.ipynb
```

---

## Archivos

```
.
├── Proyecto_DataXperience_Justin_Moreno.ipynb  # Análisis completo
└── historico_siniestros_bogota_d_c_-.csv                       # Dataset (199k registros)
```

---

## Contexto y relevancia

Los siniestros viales en Bogotá no solo generan víctimas — bloquean vías clave y afectan la movilidad de miles de personas diariamente. Este análisis se alinea con principios de **sostenibilidad** (movilidad fluida = menos emisiones) y **transparencia** (datos abiertos, análisis documentado y reproducible).

---

## Dataset

El dataset **no está incluido** en este repositorio por su tamaño (~199k filas).

Descárgalo directamente desde:
**[Datos Abiertos Bogotá — Histórico Siniestros](https://datosabiertos.bogota.gov.co/dataset/historico-siniestros-bogota-d-c)**

Guarda el archivo como `historico_siniestros_bogota_d_c_-.csv` en la raíz del proyecto.
