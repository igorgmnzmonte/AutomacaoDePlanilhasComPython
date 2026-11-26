# 🚀 Oficina: Python e Pandas para Engenharia
### Automação de Planilhas, Análise de Dados e Visualização Técnica

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-2.0+-150458.svg)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/matplotlib-3.7+-11557c.svg)](https://matplotlib.org/)

Guia oficial e prático da oficina de **Automação de Planilhas e Análise de Dados com Python**, desenvolvida especificamente para estudantes, pesquisadores e profissionais de engenharia que desejam dar o salto definitivo das rotinas manuais no Excel para a produtividade da programação.

---

## 👨‍🏫 Instrutores
* **Igor Monte**
* **Pedro Sales**

---

## 🎯 Por que Python para Engenharia?
No cotidiano da engenharia, planilhas tradicionais frequentemente esbarram em limites:
* **Erros humanos invisíveis** em fórmulas copiadas e coladas manualmente.
* **Lentidão e travamentos** ao lidar com dezenas de milhares de linhas ou múltiplos arquivos.
* **Dificuldade de reprodutibilidade**: repetir o mesmo relatório toda semana exige refazer todo o processo.

Com **Python e Pandas**, você transforma tarefas repetitivas em scripts executáveis em segundos:
1. **Auditoria confiável:** O código documenta exatamente cada passo de limpeza e cálculo.
2. **Escalabilidade:** Processe milhões de dados de sensores ou orçamentos sem engasgar.
3. **Integração total:** Importe de CSV/Excel, processe regras de engenharia e exporte relatórios consolidados em Excel e gráficos de alta resolução (300 DPI).
4. **Alavancagem com IA:** Use ChatGPT e Gemini como copilotos inteligentes para acelerar sua curva de aprendizado.

---

## ⏱️ Cronograma e Ementa da Oficina (3 Horas — 14:00 às 17:00)

| Bloco | Horário | Duração | Módulo | Tópicos Abordados |
| :---: | :---: | :---: | :--- | :--- |
| **1** | 14:00 - 14:35 | 35 min | **Introdução ao Ambiente e Python Essencial** | Primeiros passos no Google Colab; tipos de dados fundamentais (`int`, `float`, `str`, `bool`); variáveis; cálculo de grandezas elétricas e mecânicas (Lei de Ohm, potência); listas de medições e dicionários técnicos. |
| **2** | 14:35 - 15:25 | 50 min | **Manipulação e Limpeza de Dados com Pandas** | Introdução ao DataFrame; inspeção rápida (`head`, `info`, `describe`); seleção e filtros condicionais; tratamento de valores nulos (`isna`, `fillna`, `dropna`); engenharia de features (colunas calculadas); agrupamentos com `groupby()` e resumos gerenciais. |
| ☕ | 15:25 - 15:40 | 15 min | **Intervalo Estratégico & Networking** | Pausa para café, descanso e suporte técnico personalizado. |
| **3** | 15:40 - 16:15 | 35 min | **Visualização de Dados Técnicos com Matplotlib** | A anatomia de uma figura técnica; gráficos de barras executivos com rótulos de valores; gráficos de linhas para séries temporais e limites operacionais/alarmes; paletas de cores sóbrias e legibilidade de relatórios. |
| **4** | 16:15 - 16:45 | 30 min | **Desafio Prático Integrado e Exportação** | Resolução guiada de um case de engenharia: auditoria de custos e fornecedores de uma expansão de fábrica; geração automatizada de planilha Excel com múltiplas abas formatadas (`openpyxl`) e exportação de gráfico executivo em 300 DPI. |
| **5** | 16:45 - 17:00 | 15 min | **IA como Co-piloto para Engenharia e Encerramento** | Framework **C-P-E-S** de engenharia de prompts para análise de dados; técnicas de resolução de erros (*tracebacks*); segurança de dados e próximos passos de aprendizado. |

---

## 💻 Como Utilizar Este Material

Você tem duas formas de executar a oficina:

### Opção 1: Direto no Navegador via Google Colab (Recomendada para Alunos)
1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Clique em **Upload / Fazer Upload** e selecione o arquivo:
   * **Alunos/Participantes:** Selecione [`Guia_do_Aluno.ipynb`](Guia_do_Aluno.ipynb).
   * **Instrutores:** Selecione [`AnalisedeDadoscomPython.ipynb`](AnalisedeDadoscomPython.ipynb).
3. Pronto! Não é necessário instalar nada em seu computador; tudo roda diretamente na nuvem do Google.

### Opção 2: Localmente em sua Máquina (VS Code ou JupyterLab)

#### Pré-requisitos
* Python 3.10 ou superior instalado.
* Git (opcional).

#### Passo a Passo
```bash
# 1. Clone ou baixe o repositório
git clone https://github.com/seu-usuario/AutomacaoDePlanilhasComPython.git
cd AutomacaoDePlanilhasComPython

# 2. Crie e ative um ambiente virtual isolado
python3 -m venv .venv
source .venv/bin/activate   # No Linux/macOS
# ou no Windows: .venv\Scripts\activate

# 3. Instale as bibliotecas necessárias
pip install -r requirements.txt

# 4. Inicie o JupyterLab ou abra no VS Code
jupyter lab
```

---

## 📁 Estrutura de Arquivos

```text
AutomacaoDePlanilhasComPython/
├── Guia_do_Aluno.ipynb             # 🎓 Caderno do Participante (Teoria, exercícios "Mão na Massa", dicas e gabarito)
├── AnalisedeDadoscomPython.ipynb   # 👨‍🏫 Caderno do Instrutor (Roteiro com minutagem, condução e código mestre resolvido)
├── requirements.txt               # Lista de bibliotecas para execução local
├── README.md                      # Documento descritivo e guia da oficina
└── .gitignore                     # Arquivos e pastas ignorados pelo controle de versão
```

---

## ⚡ Guia Rápido de Atalhos (Google Colab / Jupyter)

| Atalho | Ação |
| :--- | :--- |
| `Shift + Enter` | Executa a célula atual e posiciona o cursor na próxima |
| `Ctrl + Enter` | Executa a célula atual e permanece nela |
| `Esc + A` | Insere uma nova célula **acima** (Above) |
| `Esc + B` | Insere uma nova célula **abaixo** (Below) |
| `Esc + M` | Converte a célula para **Texto / Markdown** |
| `Esc + Y` | Converte a célula para **Código Python** |
| `Esc + D + D` | Exclui a célula selecionada |

---

## 🤖 Dica Pro: Framework de Prompts para Engenharia (C-P-E-S)
Sempre que for solicitar código ou depuração para IAs generativas (ChatGPT / Gemini / Copilot), use este padrão:

* **C (Contexto):** "Sou estudante/engenheiro civil/elétrico analisando dados de obras em Python..."
* **P (Problema):** "Preciso calcular o custo médio acumulado por fornecedor..."
* **E (Entrada):** "Meu DataFrame possui as colunas `['Item', 'Categoria', 'Custo_Total_R$', 'Fornecedor']`..."
* **S (Saída):** "Gere o código comentado em Pandas e um gráfico de barras no Matplotlib com títulos e unidades claras."

---

## 📚 Materiais e Leituras Recomendadas
* [Documentação Oficial do Pandas](https://pandas.pydata.org/docs/)
* [Galeria de Exemplos do Matplotlib](https://matplotlib.org/stable/gallery/index.html)
* [Python for Data Analysis (Wes McKinney - Criador do Pandas)](https://wesmckinney.com/book/)
* [Google Colab - Visão Geral e Tutoriais](https://colab.research.google.com/notebooks/intro.ipynb)

---

<p align="center">
  <b>Desenvolvido com dedicação por Igor Monte & Pedro Sales para a comunidade de Engenharia.</b>
</p>
