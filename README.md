# Calculo_Numerico

Repositório dedicada às atividades, exercícios práticos e materiais de estudo da disciplina de **Cálculo Numérico**.

### Atividades e Notebooks
- `ativ1CN.ipynb` e `Copy_of_ativ1CN.ipynb` — Exercícios iniciais de Cálculo Numérico (erros, precisão computacional e operações numéricas).
- `Ativ2.ipynb` e `aula_tvi_bolzano_bissecao_geogebra_1.ipynb` — Teorema do Valor Intermediário (TVI), método da bisseção e apoio visual/numérico.
- `Ativ_3_CN.ipynb` e `aula_7_introducao_ponto_fixo_babilonico.ipynb` — Métodos de localização de raízes e método do ponto fixo (incluindo abordagem babilônica).
- `Animação_eliminaçãodegauss.ipynb`, `Sistemas_Lineares_Gauss_LU.ipynb`, `tarefa_gauss.ipynb` e `tarefagauss_manuscrito.pdf` — Resolução de sistemas lineares por eliminação de Gauss e decomposição LU, visualização animada e resolução manuscrita.
- `Ativ_5CN.ipynb` — Atividade prática de Cálculo Numérico envolvendo sistemas lineares e métodos numéricos.
- `integracao_numerica_aula_calculo_numerico.ipynb` — Fundamentos e aplicações de integração numérica.
- `Minha_literatura_matematica` - Poema sobre a matematica de Millôr Fernandes.
- `Stencil comandos básicos em python` - Resumo sobre os comandos principais do Python.

### Interpolação Polinomial
- `atividade_explanatoria_interpolacao_polinomial.ipynb` — 
Notebook explicativo (298 KB, criado no Colab) sobre interpolação polinomial, reunindo conceitos fundamentais, exemplos práticos e desenvolvimento didático do tema.
- `tarefa_interpolacao_erros.ipynb` — Lista de exercícios em notebook (703 KB, 1.573 linhas, criado no Google Colab) voltada para interpolação polinomial e análise de erros de aproximação.
## Tecnologias e Ferramentas
- **Python** (Jupyter Notebook)
- Principais bibliotecas utilizadas nos notebooks `NumPy`, `SciPy`, `Matplotlib`, `SymPy`

## Como Executar os Notebooks

Você pode rodar os arquivos `.ipynb` diretamente no navegador pelo **Google Colab** (sem instalar nada na máquina) ou baixar o repositório para executar localmente no **Jupyter Notebook** ou **VS Code**.

### Opção 1: Google Colab (direto no navegador)
1. Acesse o [Google Colab](https://colab.research.google.com).
2. Vá em **Arquivo > Abrir notebook**, clique na aba **GitHub** e cole a URL do repositório:
   ```
   [https://github.com/amyashima27-ops/C-lculo.Num-rico](https://github.com/amyashima27-ops/C-lculo.Num-rico)

### Opção 2: Execução local (Git + Jupyter / VS Code)
1. Clone este repositório:
   ````
   git clone https://github.com/amyashima27-ops/C-lculo.Num-rico.git
2. Acesse a pasta do projeto:
   cd C-lculo.Num-rico
3. Crie e ative um ambiente virtual Python:
   python -m venv .venv
   source .venv/bin/activate (Linux/macOS)
   .venv\Scripts\Activate.ps1 (Windows (PowerShell))
4. Instale as bibliotecas nos notebooks:
   pip install numpy matplotlib scipy sympy pandas ipywidgets pillow jupyter
5. Abra a pasta no VS Code ou inicie no Jupyter Notebook no terminal:
   jupyter notebook
6. Abra o arquivo .ipynb desejado e execute as células em ordem com `Shift` + `Enter`
