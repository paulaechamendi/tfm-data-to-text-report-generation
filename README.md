# TFM Data-to-Text Report Generation

Repositorio asociado al Trabajo de Fin de Máster **“Desarrollo de un sistema automatizado de generación de informes mediante LLMs basado en datos en consultoría cultural”**.

El proyecto aborda un problema de tipo **data-to-text**: a partir de un fichero Excel con datos estructurados sobre un ecosistema cultural y creativo, se calculan indicadores y se generan automáticamente textos descriptivos mediante diferentes aproximaciones basadas en modelos de lenguaje.

El caso de uso se centra en la automatización parcial de informes de diagnóstico cultural, tomando como referencia el ecosistema cultural y creativo de Vitoria-Gasteiz.

> Por motivos de confidencialidad, el Excel real utilizado durante el desarrollo del proyecto no se incluye en este repositorio.

## Objetivo

El objetivo principal del trabajo es explorar y desarrollar un sistema capaz de generar automáticamente apartados de informes culturales a partir de datos estructurados, reduciendo el trabajo manual asociado al cálculo de indicadores, la redacción de párrafos descriptivos y la comparación de distintas estrategias de generación textual.

El proyecto combina varias aproximaciones:

* generación determinista mediante plantillas;
* prompting con modelos generativos;
* fine-tuning de modelos;
* RAG para recuperación y reformulación de textos;
* summarization por apartado;
* clasificación de sentimiento aplicada a textos generados y de referencia.

## Estructura del repositorio

Los notebooks están numerados siguiendo el orden metodológico del proyecto:

```text
.
├── 01_plantillas_generacion_texto.ipynb
│
├── 02.1_finetuning_modelo_1.ipynb
├── 02.2_finetuning_modelo_3_mas_epochs.ipynb
├── 02.3_finetuning_modelo_5_ejemplos_reales.ipynb
├── 02.4_finetuning_evaluacion_comparativa.ipynb
│
├── 03.1_prompting_generacion.ipynb
├── 03.2_prompting_evaluacion_configs.ipynb
│
├── 04.1_rag_local_sin_api.ipynb
├── 04.2_rag_api_parafraseo.ipynb
├── 04.3_rag_evaluacion_comparativa.ipynb
│
├── 05_summarization_por_apartado_concatenado.ipynb
└── 06_classification_sentimiento.ipynb
```

## Descripción de los notebooks

### 01. Plantillas

`01_plantillas_generacion_texto.ipynb`

Implementa una aproximación determinista basada en plantillas. A partir del Excel de entrada, se calculan indicadores y se generan automáticamente párrafos descriptivos para diferentes apartados del informe.

Esta aproximación permite mantener un alto control sobre los datos numéricos incluidos en el texto generado.

### 02. Fine-tuning

`02.1_finetuning_modelo_1.ipynb`
`02.2_finetuning_modelo_3_mas_epochs.ipynb`
`02.3_finetuning_modelo_5_ejemplos_reales.ipynb`
`02.4_finetuning_evaluacion_comparativa.ipynb`

Estos notebooks recogen varios experimentos de fine-tuning con diferentes configuraciones y conjuntos de ejemplos. El objetivo es analizar hasta qué punto el ajuste de modelos puede mejorar la generación textual en un contexto con pocos datos de referencia.

El notebook de evaluación compara los resultados obtenidos por los distintos modelos entrenados.

### 03. Prompting

`03.1_prompting_generacion.ipynb`
`03.2_prompting_evaluacion_configs.ipynb`

Estos notebooks exploran la generación de texto mediante prompting. Se prueban distintas configuraciones de instrucciones de sistema y usuario para analizar cómo afectan a la calidad de los textos generados.

La evaluación compara cuatro configuraciones de prompting.

### 04. RAG

`04.1_rag_local_sin_api.ipynb`
`04.2_rag_api_parafraseo.ipynb`
`04.3_rag_evaluacion_comparativa.ipynb`

Estos notebooks implementan y evalúan aproximaciones basadas en Retrieval-Augmented Generation.

Se incluyen dos variantes principales:

* RAG local sin uso de API externa;
* RAG con API para parafrasear textos generados previamente mediante plantillas.

La evaluación compara los resultados del sistema de plantillas y las variantes RAG.

### 05. Summarization

`05_summarization_por_apartado_concatenado.ipynb`

Este notebook aplica summarization por apartado. Cada sección del informe se resume de forma independiente y, posteriormente, los resúmenes parciales se concatenan para construir una salida final.

Esta aproximación se plantea como una vía auxiliar para condensar información textual manteniendo la estructura temática del informe.

### 06. Classification

`06_classification_sentimiento.ipynb`

Este notebook aplica modelos de clasificación de sentimiento sobre diferentes grupos de párrafos. El objetivo es estudiar si los modelos preentrenados permiten aproximar una valoración positiva, negativa o neutra de los textos generados o de referencia.

El análisis se utiliza como exploración complementaria para valorar la viabilidad de automatizar partes más interpretativas del informe.

## Datos

El repositorio no incluye el Excel real utilizado en el proyecto.

Para ejecutar los notebooks con datos reales, debe colocarse manualmente el archivo correspondiente en la ruta esperada por cada notebook. En el desarrollo del proyecto se ha utilizado como entrada un Excel con la estructura del caso de Vitoria-Gasteiz.

En caso de añadir datos de ejemplo al repositorio, estos deben ser sintéticos, anonimizados o aptos para su publicación.

## Variables de entorno y API keys

Algunos notebooks pueden requerir claves de API para ejecutar modelos externos. Estas claves no deben escribirse directamente en los notebooks ni subirse al repositorio.

Se recomienda utilizar un archivo `.env` local con variables como:

```env
GROQ_API_KEY=
OPENAI_API_KEY=
HF_TOKEN=
```

El archivo `.env` no debe subirse a GitHub.

## Instalación

Se recomienda crear un entorno virtual antes de ejecutar los notebooks:

```bash
python -m venv .venv
source .venv/bin/activate
```

En Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Después, instalar las dependencias necesarias:

```bash
pip install pandas numpy openpyxl matplotlib scikit-learn nltk rouge-score evaluate bert-score transformers datasets accelerate sentence-transformers torch python-dotenv
```

En función del notebook ejecutado, pueden ser necesarias dependencias adicionales como:

```bash
pip install groq openai huggingface-hub faiss-cpu pysentimiento umap-learn
```

## Ejecución recomendada

Los notebooks pueden ejecutarse de forma independiente, pero el orden lógico de lectura es:

1. `01_plantillas_generacion_texto.ipynb`
2. `03.1_prompting_generacion.ipynb`
3. `03.2_prompting_evaluacion_configs.ipynb`
4. `04.1_rag_local_sin_api.ipynb`
5. `04.2_rag_api_parafraseo.ipynb`
6. `04.3_rag_evaluacion_comparativa.ipynb`
7. `02.1_finetuning_modelo_1.ipynb`
8. `02.2_finetuning_modelo_3_mas_epochs.ipynb`
9. `02.3_finetuning_modelo_5_ejemplos_reales.ipynb`
10. `02.4_finetuning_evaluacion_comparativa.ipynb`
11. `05_summarization_por_apartado_concatenado.ipynb`
12. `06_classification_sentimiento.ipynb`

## Limitaciones

El sistema automatiza principalmente los apartados descriptivos del informe. Las secciones más interpretativas requieren revisión experta, ya que dependen del contexto específico del ecosistema analizado y del criterio consultor.

Las aproximaciones de prompting, fine-tuning, RAG, summarization y clasificación se plantean como experimentos comparativos dentro del TFM. La vía más estable y controlada para la generación de párrafos descriptivos es la basada en plantillas, especialmente en un contexto con escasez de informes de referencia.

## Autora

Paula Echamendi Zugasti
Trabajo de Fin de Máster en Big Data
