# Projeto Redução de Dimensionalidade em Imagens para Redes Neurais
Redução de Dimensionalidade em Imagens para Redes Neurais
# Projeto Redução de Dimensionalidade em Imagens para Redes Neurais

Projeto do Bootcamp DIO BairesDev - Machine Learning.

Este projeto tem como objetivo implementar técnicas de redução de dimensionalidade em imagens, com foco em pré-processamento para redes neurais. O principal desafio é a transformação de uma imagem colorida para níveis de cinza (0 a 255) e para binarização (0 e 255 - preto e branco), seguindo o exemplo do algoritmo de binarização apresentado em aula.

## Descrição

A ideia central é facilitar o processamento de imagens por modelos de Machine Learning, reduzindo sua complexidade e destacando as informações mais relevantes. O projeto inclui:

- Conversão de imagens coloridas para escala de cinza.
- Binarização de imagens (preto e branco).

## Como funciona

1. **Conversão para Escala de Cinza:**  
   Transforma cada pixel colorido (RGB) em um valor único de intensidade entre 0 e 255, representando tons de cinza.

2. **Binarização:**  
   Com base em um limiar (threshold), transforma a imagem em apenas dois valores possíveis: 0 (preto) ou 255 (branco).

## Exemplo em Python

```python
from PIL import Image

# Abrir imagem
imagem = Image.open('imagem_exemplo.jpg')

# Converter para tons de cinza
imagem_cinza = imagem.convert('L')
imagem_cinza.save('imagem_cinza.jpg')

# Binarização
limiar = 128
imagem_bin = imagem_cinza.point(lambda p: 255 if p > limiar else 0)
imagem_bin.save('imagem_binarizada.jpg')
