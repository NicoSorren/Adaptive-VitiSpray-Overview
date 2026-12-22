# Adaptive-VitiSpray — Pulverización Selectiva Trazable para Viñedos

> 🌐 **English version available:** [README_EN.md](README_EN.md)  
> 🔒 **Propiedad Intelectual:** Este repositorio es una **vidriera técnica pública (overview)** con arquitectura, resultados visuales y métricas verificadas. El código fuente completo, modelos entrenados, mundos de simulación y modelos Simulink se mantienen en un **repositorio privado** con todos los derechos reservados ([ver NOTICE](NOTICE)).

![Entorno 3D simulado en Webots — Adaptive-VitiSpray](assets/01_webots_3d_environment.jpg)

---

## Descripción general

**Adaptive-VitiSpray** es un sistema de ingeniería mecatrónica (Proyecto Final de Ingeniería — Facultad de Ingeniería, Universidad Nacional de Cuyo, Mendoza, Argentina) orientado a la **pulverización selectiva trazable** sobre hojas de vid con síntomas compatibles con oídio (*Erysiphe necator*).

El sistema integra en una misma cadena causal verificable cinco subsistemas:

1. **Percepción por visión artificial (YOLOv11s):** detección foliar curada y auditada sobre fuentes públicas de campo, priorizando separación estricta de particiones y evaluación en conjunto externo independiente.
2. **Localización 2D trazable:** proyección geométrica *pinhole* a coordenadas de hilera `(x, y)` vinculada a la pose y marca temporal exacta del fotograma capturado (soporte validado para cámaras laterales `LEFT` y `RIGHT`).
3. **Agrupamiento espacial y mapa de tratamiento acoplado al viento:** consolidación de focos y prescripción conservadora mediante emisión finita de advección–difusión evaluada con lecturas meteorológicas observadas (COVIAR) sobre un cuartel sintético de `9,8 ha`.
4. **Coordinación progresiva explorador–aplicador (Webots + auditor independiente):** separación explícita entre observación certificada, autorización causal, despacho `ETA` en red multicalle, cesión de paso `OFF` en cabeceras y acreditación de tratamiento únicamente por avance efectivo con `ON`.
5. **Control dinámico de caudal proporcional a la velocidad (`FF+P`):** evaluación comparativa en MATLAB/Simulink (`FF`, `FF+P`, `FF+PI`, `FF+PD`, `FF+PID`) y proyección espacial de huella de boquillas en Webots.

---

## Arquitectura del sistema

![Flujo de arquitectura y coordinación progresiva](assets/02_system_architecture.png)

Una característica central del diseño es la **trazabilidad causal extremo a extremo**:
- Ninguna detección utiliza pose futura ni *ground truth* del simulador.
- La autorización de un tramo exige cobertura observada consumida (y soporte de vecindad cuando aplica), distinguiendo explícitamente entre *tramo observado*, *seleccionado*, *autorizado* y *tratado con `ON` confirmado*.
- Auditores de software independientes reconstruyen cada corrida desde las trazas crudas para garantizar cero aplicación retrospectiva y cero crédito por paso en `OFF`.

---

## Resultados clave (en bancos de imágenes y simulación)

| Módulo | Banco / Evaluación | Resultado principal verificado |
|---|---|---|
| **Visión artificial (`YOLO11s`)** | `TEST` común (Portugal + Atlantide, sin fuga Roboflow) | Referencia `Control_workers2` seleccionada por balance *Precision/Recall*; mejora consistente al depurar duplicados y fugas de partición. |
| **Localización 2D (`LEFT` / `RIGHT`)** | Banco Webots con paneles fotográficos reales | Error euclídeo de localización en orden centimétrico bajo geometría nominal; convención de signos verificada en ambas cámaras (`r > 0,996`). |
| **Misión viva multicalle (`COR010`)** | Webots (3 calles, 4 caras, 2 agentes, `4 865` frames) | **`100 %`** de la selección cubierta (`15,964 m` tratados `ON`, `0 m` pendientes), **`25,552 s` de `ON`** frente a `73,846 s` en aplicación continua (**`-65,4 %`** de tiempo activo `ON` en el escenario simulado), con `126` testigos estrictos de percepción concurrente durante `ON`. |
| **Escala de cuartel (`9,8 ha`, 242 caras)** | `540 + 72` mapas con viento observado COVIAR | En patrón disperso (`T = 2 s`), el tiempo activo `ON` modelado se reduce **`62,0 %`** a `255 focos/ha`, **`38,8 %`** a `510 focos/ha` y **`22,3 %`** a `816 focos/ha`; en patrón agrupado la reducción modelada se mantiene en **`88,6 %–91,7 %`**. |
| **Comparación de arquitecturas (`1` vs `2` cámaras)** | Banco offline ideal (`10` mapas, cobertura `100 %`, `120` trazas auditadas) | Pasar de 1 a 2 cámaras simultáneas reduce el relevamiento de **`251,52 s` a `191,76 s`** (`INDEPENDIENTE`) / **`192,08 s`** (`COMPARTIDA`, `-24 %` de recorrido); la coordinación progresiva de 2 agentes mantiene el menor tiempo total en `8/10` mapas, mientras una pasada con retorno supera a dos pasadas (1 vehículo) en los `9/9` mapas con tarea. |
| **Control dinámico de caudal (`FF+P`)** | MATLAB/Simulink + integración muestreada `1 ms` en Webots | **`FF+P`** reduce el déficit durante `ON` (`J_ON`) en **`54,6 %–79,7 %`** frente a *feedforward* puro en planta equivalente de primer orden, con verificación de balance volumétrico y proyección de huella de 3 boquillas/lado. |

---

## Galería técnica

### 1. Detección foliar de oídio (YOLOv11s)
![Detección YOLO11s sobre hoja de vid](assets/03_yolo11s_powdery_mildew_detection.png)

### 2. Misión viva multicalle con coordinación progresiva (`COR010`)
![Recorrido y aplicación ON confirmada en misión multicalle](assets/04_multistreet_coordination_cor010.png)

### 3. Prescripción espacial en cuartel de 9,8 ha con viento observado (COVIAR)
![Selección geométrica en cuartel de 9,8 ha](assets/05_parcel_9p8ha_wind_prescription.png)

### 4. Proyección de volumen sobre pared vegetal con control FF+P en Webots
![Volumen proyectado en Webots](assets/06_flow_control_projection_webots.png)

### 5. Contraste de arquitecturas bajo cobertura completa: 1 cámara vs 2 cámaras simultáneas
![Comparación de arquitecturas 1 vs 2 cámaras](assets/07_architecture_comparison_1cam_vs_2cam.png)

---

## Stack tecnológico

- **Visión artificial:** Python, PyTorch, Ultralytics YOLOv11, OpenCV, curación y auditoría semántica de datasets.
- **Simulación y robótica:** Webots R2025a (Supervisor, cámaras laterales, múltiples agentes, trazas causales), planificación en red rectilínea (`ETA` + cesión `OFF`).
- **Modelado y control:** MATLAB R2024b / Simulink (modelado dinámico y control `FF+P`), NumPy / SciPy (integración numérica de emisión finita), Matplotlib.
- **Verificación:** Suites de tests unitarios y auditores independientes de trazas, reproducibilidad con semillas deterministas y manifiestos `SHA-256`.

---

## Alcance y limitaciones científicas declaradas

Para mantener rigor ingenieril y transparencia:
- Todas las métricas corresponden a **bancos de imágenes anotadas, verificación matemática y simulación integrada** (Webots, Simulink y bancos offline reproducibles).
- No se afirman eficacia biológica/agronómica en campo, calibración física de dispersión conidial ni ahorro químico real en viñedo comercial sin validación experimental futura.
- La arquitectura física definitiva (un vehículo con retorno, dos fases o dos agentes) permanece abierta y condicionada al costo operativo, autonomía y dinámica física real.

---

## Autor y contacto

**Nicolás Sorrentino** — Ingeniería Mecatrónica, Universidad Nacional de Cuyo (Mendoza, Argentina).  
Para consultas técnicas, colaboración en I+D, licenciamiento o demostraciones privadas del sistema completo, podés contactarme por LinkedIn o correo profesional.

> © 2026 Nicolás Sorrentino. Todos los derechos reservados. Ver [NOTICE](NOTICE).
