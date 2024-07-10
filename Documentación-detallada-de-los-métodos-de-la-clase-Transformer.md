# Documentación detallada de los métodos de la clase Transformer

## Métodos Exportados

| Método | Parámetros | Retorno | Descripción |
|--------|------------|---------|-------------|
| New | `nHeads`: Entero<br>`nModelDim`: Entero<br>`nFeedForwardDim`: Entero<br>`nMaxSeqLength`: Entero<br>`nLayers`: Entero | Objeto Transformer | Constructor de la clase Transformer. |
| Forward | `aInput`: Array | Array | Realiza la propagación hacia adelante del transformer. |
| Backward | `aOutputGradient`: Array<br>`nLearningRate`: Flotante | Ninguno | Realiza la retropropagación y actualiza los parámetros del modelo. |
| Encode | `aInput`: Array | Array | Codifica la entrada utilizando la parte del codificador del transformer. |
| Decode | `aInput`: Array<br>`aEncoderOutput`: Array | Array | Decodifica la entrada utilizando la parte del decodificador del transformer. |

## Métodos Protegidos

| Método | Parámetros | Retorno | Descripción |
|--------|------------|---------|-------------|
| InitializeParameters | Ninguno | Ninguno | Inicializa todos los parámetros del modelo. |
| GeneratePositionalEncoding | Ninguno | Array | Genera la codificación posicional para las secuencias. |
| GenerateWeights | `nInputDim`: Entero<br>`nOutputDim`: Entero<br>`cType`: Cadena | Array | Genera matrices de pesos inicializados. |
| MultiHeadAttention | `aQuery`: Array<br>`aKey`: Array<br>`aValue`: Array | Array | Implementa el mecanismo de atención multi-cabeza. |
| FeedForward | `aInput`: Array | Array | Implementa la capa feed-forward del transformer. |
| LayerNorm | `aInput`: Array | Array | Aplica la normalización de capa. |
| PositionalEncoding | `aInput`: Array | Array | Aplica la codificación posicional a la entrada. |
| DotProductAttention | `aQuery`: Array<br>`aKey`: Array<br>`aValue`: Array | Array | Implementa la atención de producto punto escalado. |
| LinearProjection | `aInput`: Array<br>`nOutputDim`: Entero<br>`cType`: Cadena | Array | Realiza una proyección lineal de la entrada. |
| ConcatenateHeads | `aHeadOutputs`: Array | Array | Concatena las salidas de las múltiples cabezas de atención. |
| SoftMax | `aVector`: Array | Array | Aplica la función softmax a un vector. |
| MatMul | `aMatrix1`: Array<br>`aMatrix2`: Array | Array | Realiza la multiplicación de matrices. |
| Transpose | `aMatrix`: Array | Array | Transpone una matriz. |
| ElementWiseAddition | `aMatrix1`: Array<br>`aMatrix2`: Array | Array | Realiza la suma elemento a elemento de dos matrices. |
| ElementWiseMultiplication | `aMatrix1`: Array<br>`aMatrix2`: Array | Array | Realiza la multiplicación elemento a elemento de dos matrices. |
| ReLU | `aInput`: Array | Array | Aplica la función de activación ReLU. |
| BackwardEncode | `aGradient`: Array | Array | Retropropaga el gradiente a través del codificador. |
| BackwardMultiHeadAttention | `aInputGradient`: Array<br>`aQuery`: Array<br>`aKey`: Array<br>`aValue`: Array | Array | Retropropaga el gradiente a través de la atención multi-cabeza. |
| BackwardFeedForward | `aInputGradient`: Array<br>`aInput`: Array | Array | Retropropaga el gradiente a través de la capa feed-forward. |
| BackwardLayerNorm | `aInputGradient`: Array<br>`aInput`: Array | Array | Retropropaga el gradiente a través de la normalización de capa. |
| UpdateParameters | `nLearningRate`: Flotante | Ninguno | Actualiza los parámetros del modelo usando los gradientes. |
| Mean | `aVector`: Array | Flotante | Calcula la media de un vector. |
| Variance | `aVector`: Array<br>`nMean`: Flotante | Flotante | Calcula la varianza de un vector. |
| AssertValidMatrix | `aMatrix`: Array<br>`cMethodName`: Cadena | Ninguno | Verifica que una matriz sea válida para operaciones. |