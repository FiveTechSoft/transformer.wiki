[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/FiveTechSoft/transformer)

# Documentación de la clase Transformer

## Variables Protegidas

| Variable | Tipo | Descripción |
|----------|------|-------------|
| nHeads | Entero | Número de cabezas en la atención multi-cabeza |
| nModelDim | Entero | Dimensión del modelo (tamaño de los vectores de entrada/salida) |
| nFeedForwardDim | Entero | Dimensión de la capa feed-forward |
| nMaxSeqLength | Entero | Longitud máxima de la secuencia de entrada |
| aPositionalEncoding | Array | Almacena la codificación posicional para las secuencias |
| aWeights | Array | Almacena los pesos del modelo para todas las capas |
| aBiases | Array | Almacena los sesgos del modelo para todas las capas |
| aGamma | Array | Parámetro gamma para la normalización de capa |
| aBeta | Array | Parámetro beta para la normalización de capa |
| aGradients | Array | Almacena los gradientes durante el entrenamiento |
| nLayers | Entero | Número de capas en el transformer |
| nEpsilon | Flotante | Pequeño valor para evitar división por cero en cálculos |

## Métodos Exportados

| Método | Tipo | Descripción |
|--------|------|-------------|
| New() | Constructor | Inicializa un nuevo objeto Transformer con los parámetros especificados |
| Forward() | Método | Realiza el paso forward (propagación hacia adelante) del transformer |
| Backward() | Método | Realiza el paso backward (retropropagación) y actualiza los parámetros |
| Encode() | Método | Codifica la entrada utilizando la parte del codificador del transformer |
| Decode() | Método | Decodifica la entrada utilizando la parte del decodificador del transformer |

## Métodos Protegidos

| Método | Descripción |
|--------|-------------|
| InitializeParameters() | Inicializa todos los parámetros del modelo |
| GeneratePositionalEncoding() | Genera la codificación posicional para las secuencias |
| GenerateWeights() | Genera matrices de pesos inicializados |
| MultiHeadAttention() | Implementa el mecanismo de atención multi-cabeza |
| FeedForward() | Implementa la capa feed-forward del transformer |
| LayerNorm() | Aplica la normalización de capa |
| PositionalEncoding() | Aplica la codificación posicional a la entrada |
| DotProductAttention() | Implementa la atención de producto punto escalado |
| LinearProjection() | Realiza una proyección lineal de la entrada |
| ConcatenateHeads() | Concatena las salidas de las múltiples cabezas de atención |
| SoftMax() | Aplica la función softmax a un vector |
| MatMul() | Realiza la multiplicación de matrices |
| Transpose() | Transpone una matriz |
| ElementWiseAddition() | Realiza la suma elemento a elemento de dos matrices |
| ElementWiseMultiplication() | Realiza la multiplicación elemento a elemento de dos matrices |
| ReLU() | Aplica la función de activación ReLU |
| BackwardEncode() | Retropropaga el gradiente a través del codificador |
| BackwardMultiHeadAttention() | Retropropaga el gradiente a través de la atención multi-cabeza |
| BackwardFeedForward() | Retropropaga el gradiente a través de la capa feed-forward |
| BackwardLayerNorm() | Retropropaga el gradiente a través de la normalización de capa |
| UpdateParameters() | Actualiza los parámetros del modelo usando los gradientes |
| Mean() | Calcula la media de un vector |
| Variance() | Calcula la varianza de un vector |
| AssertValidMatrix() | Verifica que una matriz sea válida para operaciones |
