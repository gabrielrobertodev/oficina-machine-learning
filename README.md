# 🎨 Oficina de Machine Learning com Python — ML Paint

Aplicativo desktop desenvolvido durante uma oficina introdutória de Machine Learning no evento **WECTI**. Você desenha formas na tela, ensina o programa com exemplos rotulados e depois testa: o modelo tenta adivinhar o que você desenhou.

## 🧠 Como funciona

1. Clique em **Ensinar IA** e informe o nome da forma (por exemplo, "círculo").
2. Desenhe a forma na área de desenho e clique em **Enviar teste** para registrar o exemplo (até 5 exemplos por forma).
3. Repita com outras formas para o modelo aprender a diferenciá-las.
4. Clique em **Testar**, desenhe uma forma e clique em **Enviar desenho** para ver a previsão do modelo.

O programa extrai características de cada desenho (largura, altura, proporção e número de pontos) e usa o algoritmo **KNN (K-Nearest Neighbors)** para classificar novos desenhos.

## 🛠️ Tecnologias utilizadas

- **Python** — linguagem do projeto
- **Tkinter** — interface gráfica (janela, canvas de desenho e botões)
- **scikit-learn** — modelo de Machine Learning (`KNeighborsClassifier`)

## ▶️ Como rodar

Pré-requisito: Python 3 instalado, com Tkinter (já vem incluído na maioria das instalações do Python).

```bash
pip install -r requirements.txt
python machine_learning.py
```

## 📚 Aprendizados

- Conceitos introdutórios de Inteligência Artificial e Aprendizado de Máquina
- Extração de características a partir de dados brutos (os pontos do desenho)
- Treinamento e uso de um classificador KNN
- Construção de interface gráfica com Tkinter

## 👨‍💻 Autor

**Gabriel Roberto** — estudante de Análise e Desenvolvimento de Sistemas (ADS)

🔗 GitHub: [@gabrielrobertodev](https://github.com/gabrielrobertodev)
