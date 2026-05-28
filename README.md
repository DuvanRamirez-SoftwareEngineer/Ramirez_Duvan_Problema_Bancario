# 🏦 Simulación Bancaria M/M/1 — Banco de Colombia

## 📌 Descripción del Proyecto

Este proyecto consiste en el desarrollo de una simulación de sistemas de colas M/M/1 aplicada al Banco de Colombia, con el objetivo de analizar el desempeño de los cajeros durante operaciones de retiros y pagos.

La simulación fue desarrollada en Python utilizando Google Colab y permite evaluar:

- Tiempos de espera
- Tiempos de servicio
- Desempeño de cajeros
- Cantidad de usuarios atendidos
- Configuración óptima de cajas
- Necesidad de nuevos cajeros

El proyecto fue realizado como actividad académica de simulación y teoría de colas.

---

# 🎯 Objetivos

## Objetivo General

Analizar el comportamiento del sistema bancario mediante un modelo de simulación M/M/1.

## Objetivos Específicos

- Simular el comportamiento de los cajeros durante 8 horas.
- Ejecutar 10 réplicas independientes.
- Calcular estadísticas de desempeño.
- Identificar el cajero más rápido y más lento.
- Determinar el promedio de usuarios por tipo.
- Evaluar la necesidad de agregar un nuevo cajero.
- Encontrar la configuración óptima del sistema.

---

# 📚 Tecnologías Utilizadas

- Python 🐍
- Google Colab ☁️
- NumPy
- Pandas
- Matplotlib
- SciPy
- OpenPyXL

---

# 🧠 Modelo Utilizado

Se implementó un modelo de colas M/M/1 donde:

- Las llegadas siguen una distribución de Poisson.
- Los tiempos de servicio siguen distribución exponencial.
- Cada cajero funciona como un servidor independiente.

---

# 📊 Datos del Sistema

## Usuarios

### Retiros (70%)

| Tipo Usuario | Servicio | Llegada |
|---|---|---|
| Rápido | 1 min | 1 min |
| Normal | 2 min | 2 min |
| Lento | 3 min | 3 min |
| Muy lento | 4 min | 3 min |

### Pagos / Consignaciones (30%)

| Tipo Usuario | Servicio | Llegada |
|---|---|---|
| Rápido | 3 min | 1 min |
| Normal | 3 min | 2 min |
| Lento | 5 min | 3 min |
| Muy lento | 7 min | 4 min |

---

# 🔬 Características de la Simulación

✅ 3 cajeros independientes  
✅ 8 horas de simulación  
✅ 10 réplicas automáticas  
✅ Distribución exponencial  
✅ Generación aleatoria de usuarios  
✅ Estadísticas automáticas  
✅ Exportación a Excel  
✅ Gráficas automáticas  
✅ Intervalos de confianza  

---

# 📈 Resultados Analizados

El proyecto calcula automáticamente:

- Tiempo promedio por cajero
- Cajero más rápido y más lento
- Usuarios por tipo
- Usuarios por réplica
- Tiempo promedio de espera
- Estadísticas descriptivas
- Intervalo de confianza
- Configuración óptima del banco

---

# 🎯 Configuración Óptima Encontrada

Después del análisis estadístico se concluyó que la mejor configuración es:

✅ 2 cajeros exclusivos para retiros  
✅ 1 cajero exclusivo para pagos  

Además, no fue necesario agregar un cuarto cajero debido a que el sistema mostró estabilidad operativa.

---

# 📂 Archivos del Proyecto

📁 Notebook Google Colab (.ipynb)  
📁 Archivo Excel con resultados  
📁 Documento PDF/Word  
📁 README.md  
📁 Evidencias y gráficas  

---

# ▶️ Cómo Ejecutar el Proyecto

## 1️⃣ Abrir Google Colab

Ingresar a:

```python
https://colab.research.google.com/
```

---

## 2️⃣ Cargar el Notebook

Subir el archivo `.ipynb`

---

## 3️⃣ Ejecutar las celdas

Ejecutar todas las celdas en orden.

---

## 4️⃣ Descargar Resultados

El sistema generará automáticamente:

✅ Archivo Excel  
✅ Gráficas  
✅ Estadísticas  

---

# 📊 Gráficas Generadas

El notebook genera automáticamente:

- Gráfica de cajeros
- Gráfica de usuarios
- Histograma de tiempos de espera

---

# 📦 Exportación de Resultados

Los resultados son exportados automáticamente a:

```python
Resultados_Banco.xlsx
```

Incluyendo:

- Datos completos
- Promedios por cajero
- Usuarios por tipo
- Usuarios por réplica

---

# 📝 Conclusiones

- El modelo M/M/1 permitió representar correctamente el sistema bancario.
- Los retiros representan el mayor flujo de usuarios.
- Los pagos generan mayores tiempos de servicio.
- El sistema mostró estabilidad durante las 10 réplicas.
- No fue necesario implementar un nuevo cajero.
- La mejor configuración consiste en 2 cajeros para retiros y 1 para pagos.

---

# 👨‍💻 Autor: Duván Oswaldo Ramírez Duarte.

Proyecto académico desarrollado para simulación de sistemas y teoría de colas utilizando Python y Google Colab.

---

# ⭐ Repositorio Académico

Este repositorio incluye:

✅ Código funcional  
✅ Documentación completa  
✅ Resultados estadísticos  
✅ Evidencias gráficas  
✅ Archivo Excel  
✅ Explicaciones detalladas  

---
