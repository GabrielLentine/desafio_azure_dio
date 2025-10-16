# 🎙️ Desafio DIO - Azure Speech e Language Studio

## 🧠 Sobre o Projeto
Este projeto faz parte do desafio da **Digital Innovation One (DIO)** com foco em **Inteligência Artificial aplicada à fala e linguagem natural** utilizando os serviços **Azure Speech Studio** e **Language Studio**, realizado no bootcamp **"Avanade - Back-end com .NET e IA"**.

O objetivo é praticar o uso de ferramentas de IA da Microsoft, compreender como elas processam texto e fala, e documentar todo o processo de criação e análise no **GitHub**, consolidando o aprendizado técnico.

---

## 🚀 Objetivos de Aprendizagem
- Aplicar os conceitos aprendidos sobre **IA de Voz e Linguagem Natural** em um ambiente real (Azure);
- Entender o funcionamento de **Speech Studio** e **Language Studio** na prática;
- Documentar o processo técnico de forma clara e estruturada;
- Usar o **GitHub** como ferramenta de portfólio técnico.

---

## 🧩 Etapas do Projeto

### 1️⃣ Criação do Workspace no Azure Machine Learning
Para começar, foi criado um **workspace** no **Azure Machine Learning**, responsável por centralizar os recursos e projetos de IA.

**Configurações principais:**
- **Nome do workspace:** aulaAzureSpeech  
- **Grupo de recursos:** marcos.muniz97-rg  
- **Região:** East US 2  

📸 *Captura de tela:*  
![Criação do Estúdio do Azure Machine Learning](./images/Criacao_do_Estudio.png)

---

### 2️⃣ Criação do Recurso de IA – Azure AI Foundry
Em seguida, foi criado um recurso chamado **textspeech-resource** no **Azure AI Foundry**, que concentra os serviços de voz e linguagem natural.

Esse recurso permite organizar os projetos de IA e conectar ferramentas como Speech Studio e Language Studio.

📸 *Captura de tela:*  
![Criação do Recurso no Azure AI Foundry](./images/Criacao_do_Projeto.png)

---

### 3️⃣ Teste de Análise de Sentimento – Language Studio
No **Language Studio**, foi realizado um teste de **análise de sentimento** sobre a seguinte frase:

> “Hoje o dia está bonito e parece que não irá chover!”

**Resultado da análise:**
- **Sentimento geral:** Positivo  
- **Confiança:**  
  - Positivo: 97%  
  - Neutro: 3%  
  - Negativo: 0%

📸 *Captura de tela:*  
![Resultado da Análise de Sentimento](./images/Resultado_do_Projeto.png)

---

## 💡 Insights e Aprendizados
- O **Language Studio** fornece uma interface intuitiva para realizar análises de texto sem precisar escrever código.
- A **análise de sentimento** utiliza modelos de **Processamento de Linguagem Natural (NLP)** para identificar emoções no texto.
- O **Speech Studio** pode complementar esse processo convertendo fala em texto, o que abre espaço para aplicações como **chatbots de voz**, **assistentes virtuais** e **transcrições automáticas inteligentes**.
- O uso do **Azure Machine Learning Studio** centraliza a gestão e monitoramento dos recursos de IA, o que é essencial para projetos reais em produção.

---

```markdown
## 🧱 Estrutura do Repositório

📁 azure-language-speech-lab
│
├── README.md
│
└── /images
    ├── Criacao_do_Estudio.png
    ├── Criacao_do_Projeto.png
    └── Resultado_do_Projeto.png

---

## 🔗 Referências
- [Microsoft Learn - Speech Studio](https://learn.microsoft.com/azure/ai-services/speech-service/)
- [Microsoft Learn - Language Studio](https://learn.microsoft.com/azure/ai-services/language-service/)
- [Azure AI Foundry](https://ai.azure.com/)
- [GitHub Markdown Guide](https://www.markdownguide.org/)

---

## 🧾 Autor
**Gabriel Henrique Marinho Lentine**  
💻 Estudante de Inteligência Artificial e Programação  
📚 Projeto desenvolvido para o desafio da DIO – *Azure AI Fundamentals: Speech e Language Studio, com o bootcamp Avanade - Back-end com .NET e IA.*