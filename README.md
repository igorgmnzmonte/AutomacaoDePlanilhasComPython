#  Oficina: Python e Pandas para Engenharia
### Automação de Planilhas, Análise de Dados e Visualização Técnica

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-2.0+-150458.svg)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/matplotlib-3.7+-11557c.svg)](https://matplotlib.org/)
[![openpyxl](https://img.shields.io/badge/openpyxl-3.1+-217346.svg)](https://openpyxl.readthedocs.io/)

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

Com **Python, Pandas e openpyxl**, você transforma tarefas repetitivas em scripts executáveis em segundos:
1. **Automação de verdade:** Importação direta de planilhas Excel reais (`dados_engenharia.xlsx`) com múltiplas abas.
2. **Auditoria confiável:** O código documenta exatamente cada passo de limpeza, rastreando imputações de dados.
3. **Relatórios executivos formatados:** Geração automatizada de planilhas com estilos corporativos, larguras automáticas, filtros nativos e formatação monetária brasileira (`R$ #,##0.00`).
4. **Visualização moderna:** Gráficos técnicos com rótulos de valores, eixos cotados com unidades e destaque de violações de alarmes.
5. **Alavancagem com IA e Segurança:** Uso de ChatGPT e Gemini como copilotos sob diretrizes rígidas de privacidade e sigilo corporativo.

---

## ⏱️ Cronograma e Ementa da Oficina (3 Horas — 14:00 às 17:00)

| Bloco | Horário | Duração | Módulo | Tópicos Abordados |
| :---: | :---: | :---: | :--- | :--- |
| **1** | **14:00 - 14:35** | 35 min | **Introdução ao Ambiente e Python Essencial** | Primeiros passos no Google Colab e atalhos; tipos de dados fundamentais (`int`, `float`, `str`, `bool`); variáveis; cálculo de grandezas elétricas e mecânicas com rigor conceitual; coleções de sensores e listas de medições. |
| **2** | **14:35 - 15:25** | 50 min | **Automação de Planilhas com Pandas** | Leitura de planilha Excel real (`.xlsx`) com `pd.read_excel()`; auditoria de nulos com coluna de rastreabilidade (`Custo_Imputado`); imputação de dados com `.fillna()`; discussão de unidades heterogêneas e taxa de frete; agregações e tabelas dinâmicas com `groupby()`. |
| ☕ | **15:25 - 15:40** | 15 min | **Intervalo Estratégico & Networking** | Pausa para café, descanso e suporte técnico personalizado. |
| **3** | **15:40 - 16:15** | 35 min | **Visualização Técnica com Matplotlib** | Anatomia `fig, ax`; gráfico de barras executivo com a API moderna `ax.bar_label()`; leitura de dados de sensores e gráfico de monitoramento térmico com linhas de alarme normativas e destaque visual de pontos críticos. |
| **4** | **16:15 - 16:45** | 30 min | **Desafio Integrado e openpyxl Profissional** | Resolução do case de auditoria de compras com autoverificação (`assert`); formatação executiva no Excel com `openpyxl` (cabeçalho azul marinho estilizado, larguras automáticas, congelamento de painel `A2`, autofiltro e formato moeda); exportação de gráfico em 300 DPI. |
| **5** | **16:45 - 17:00** | 15 min | **IA como Co-piloto, Segurança de Dados e Encerramento** | Framework **C-P-E-S** para prompts de engenharia; diagnóstico de erros (*tracebacks*); **diretrizes de segurança, sigilo corporativo e anonimização de dados (LGPD)**; roadmap e próximos passos pós-oficina. |
| 🏁 | **17:00+** | Extra | **Desafio Final com Auxílio de IA** | Limpeza autônoma de planilha real bagunçada (`desafio_final.xlsx`) com auxílio de prompts C-P-E-S no ChatGPT/Gemini (remoção de duplicatas, tratamento de nulos, padronização textual, conversão de formatos de moeda e visualização). |

---

## 💻 Como Utilizar Este Material

Você tem duas formas de executar a oficina:

### Opção 1: Direto no Navegador via Google Colab (Recomendada para Alunos)
1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Clique em **Upload / Fazer Upload** e selecione o arquivo:
   * **Alunos/Participantes:** Selecione [`Guia_do_Aluno.ipynb`](Guia_do_Aluno.ipynb).
   * **Instrutores:** Selecione [`AnalisedeDadoscomPython.ipynb`](AnalisedeDadoscomPython.ipynb).
3. Faça o upload do arquivo [`dados_engenharia.xlsx`](dados_engenharia.xlsx) na barra lateral de arquivos do Colab *(caso esqueça, os cadernos baixam a planilha automaticamente do repositório!)*.
4. Pronto! Tudo roda diretamente na nuvem do Google sem necessidade de instalação local.

### Opção 2: Localmente em sua Máquina (VS Code ou JupyterLab)

#### Pré-requisitos
* Python 3.10 ou superior instalado.

#### Passo a Passo
```bash
# 1. Crie e ative um ambiente virtual isolado
python3 -m venv .venv
source .venv/bin/activate   # No Linux/macOS
# ou no Windows: .venv\Scripts\activate

# 2. Instale as bibliotecas necessárias
pip install -r requirements.txt

# 3. Inicie o JupyterLab ou abra a pasta no VS Code
jupyter lab
```

---

## 📁 Estrutura de Arquivos

```text
AutomacaoDePlanilhasComPython/
├── dados_engenharia.xlsx           # 📊 Planilha Excel real de entrada (Abas: Suprimentos_Obra e Sensores_Operacao)
├── desafio_final.xlsx              # 🧪 Planilha do Desafio Final com dados reais para higienização via IA
├── Guia_do_Aluno.ipynb             # 🎓 Caderno do Aluno (Hands-on com lacunas, assert de verificação, comentários detalhados e gabarito)
├── AnalisedeDadoscomPython.ipynb   # 👨‍🏫 Caderno do Instrutor (Roteiro com minutagem, condução e código mestre comentado linha a linha)
├── requirements.txt               # 📦 Dependências com versões estritamente testadas
├── README.md                      # 📖 Documento descritivo e guia da oficina
└── .gitignore                     # 🛡️ Arquivos ignorados pelo controle de versão
```

---

## ⚡ Guia Rápido de Atalhos (Google Colab / Jupyter)

| Atalho no Colab | Atalho no Jupyter | Ação |
| :--- | :--- | :--- |
| `Shift + Enter` | `Shift + Enter` | Executa a célula atual e avança para a próxima |
| `Ctrl + Enter` | `Ctrl + Enter` | Executa a célula atual e permanece nela |
| `Ctrl + M + B` | `Esc + B` | Insere uma nova célula **abaixo** (Below) |
| `Ctrl + M + A` | `Esc + A` | Insere uma nova célula **acima** (Above) |
| `Ctrl + M + M` | `Esc + M` | Converte a célula para **Texto / Markdown** |
| `Ctrl + M + Y` | `Esc + Y` | Converte a célula para **Código Python** |
| `Ctrl + M + D` | `Esc + D + D` | Exclui a célula selecionada |

---

## 🛡️ Segurança e Privacidade com IA na Engenharia
Ao utilizar ferramentas de IA generativa (ChatGPT, Gemini, Claude, Copilot):
* **Princípio do Sigilo:** Nunca compartilhe tabelas com custos reais de fornecedores, orçamentos confidenciais de licitações, margens de lucro ou dados pessoais de colaboradores (LGPD).
* **Sanitização de Dados:** Sempre anonimize seus dados antes de solicitar ajuda a uma IA, trocando nomes de empresas por `'Fornecedor A'`, `'Equipamento X'` e valores numéricos por dados sintéticos.

---

## 🗺️ Roadmap de Evolução Pós-Oficina
Para consolidar e expandir suas habilidades em automação de engenharia:
1. **Automação em Lote (Batch):** Consolidar dezenas de arquivos Excel de uma pasta em um único relatório usando `glob` e laços `for`.
2. **Visualização Avançada:** Criar gráficos estatísticos e dashboards interativos com `seaborn` e `plotly`.
3. **Modelos Legados:** Automatizar macros e planilhas complexas com `openpyxl` e `xlwings`.
4. **Agendamento de Scripts:** Executar análises periodicamente via `cron` (Linux/macOS) ou Agendador de Tarefas do Windows.

---

## 📚 Materiais e Leituras Recomendadas
* [Documentação Oficial do Pandas](https://pandas.pydata.org/docs/)
* [Galeria Oficial do Matplotlib](https://matplotlib.org/stable/gallery/index.html)
* [Documentação do openpyxl](https://openpyxl.readthedocs.io/)
* [Python for Data Analysis (Wes McKinney - Criador do Pandas)](https://wesmckinney.com/book/)
* [Google Colab - Visão Geral e Tutoriais](https://colab.research.google.com/notebooks/intro.ipynb)

---

<p align="center">
  <b>Desenvolvido com rigor técnico e dedicação por Igor Monte & Pedro Sales para a comunidade de Engenharia.</b>
</p>
