# Extração de Características # 

---

## Descritores de Cor ## 

Os descritores de cor analisam as diversas cores presentes nas imagens. 

Uma aplicação, por exemplo, é na diferenciação na folha do café (se existe a presença de ferrugem ou não). 

No caso, uma folha de café saudável possui coloração verde, enquanto a ferrugem apresenta uma colocaração amarelada. 

Traduzindo em termos de visão computacional, teremos um alto threshold para os canais R e G (que, combinados, resultam na cor amarela) e um baixo valor no canal B. 

---

### Exemplo - Descritor de Cor na Folha do Café ### 

Selecionando os canais R, G e B separadamente: 

```python
folha = cv.imread('folha_ferrugem.png', cv.IMREAD_UNCHANGED) ## carrega a imagem folha com ferrugem
folha = cv.cvtColor(folha, cv.COLOR_BGR2RGB) ## converte de BGR para RGB
folha_r = folha[:,:,0] ## Seleciona o Canal R
folha_g = folha[:,:,1] ## Seleciona o Canal G
folha_b = folha[:,:,2] ## Seleciona o Canal B
```

Plotando a imagem "original": 
```python
plt.figure(figsize=(20,5))
plt.subplot(1,4,1)
plt.title('Imagem Original')
plt.imshow(folha)
plt.subplot(1,4,2)
plt.title('Canal R')
plt.imshow(folha_r, 'gray')
plt.subplot(1,4,3)
plt.title('Canal G')
plt.imshow(folha_g, 'gray')
plt.subplot(1,4,4)
plt.title('Canal B')
plt.imshow(folha_b, 'gray')
plt.show()
```

Agora, precisamos localizar o ponto de Threshold para plotar os histogramas: 
```python
plt.figure(figsize=(20,5))
plt.subplot(1,3,1)
plt.title('Histograma Canal R')
plt.hist(folha_r.ravel(),256,[0,256])
plt.subplot(1,3,2)
plt.title('Histograma Canal G')
plt.hist(folha_g.ravel(),256,[0,256])
plt.subplot(1,3,3)
plt.title('Histograma Canal B')
plt.hist(folha_b.ravel(),256,[0,256])
plt.show()
```

Com isso, definimos as máscaras: 
```python
m_r = folha_r > 140
m_g = folha_g > 150
m_b_not = folha_b < 30
mask = np.bitwise_and(np.bitwise_and(m_r, m_g), m_b_not)
```
