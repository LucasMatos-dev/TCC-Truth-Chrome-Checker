## Descrição

O **TCC - Truth Chrome Checker** é uma extensão para navegadores
**Chromium** que permite aos usuários analisar a veracidade de uma
notícia com um clique. A extensão captura automaticamente o conteúdo da
página que o usuário está visitando, utilizando **web scraping** com
Readability, Google CSE e parâmetros baseados em IA.

O sistema utiliza a API do **Google Gemini** para processar o conteúdo e
fornecer um retorno baseado em padrões de desinformação.

**Diferencial:** Esta versão opera em arquitetura **100% Client-Side**,
ou seja, toda a lógica de processamento ocorre diretamente no navegador
do usuário, sem depender de servidores intermediários, garantindo maior
privacidade e agilidade.

## Funcionalidades

-   **Análise de Texto:** Captura automaticamente o conteúdo da página
    atual, limpa "ruídos" (anúncios, menus) e analisa a veracidade.
-   **Análise de Imagem:** Permite upload ou colar imagens para
    verificar a veracidade de prints e mídias visuais.
-   **Busca de Evidências:** Realiza buscas automáticas em tempo real
    por fontes na internet para cálculo de veracidade (Cross-checking).
-   **Inteligência Artificial:** Usa a API do **Google Gemini** para
    processar o contexto, detectar sensacionalismo e validar fatos.
-   **Resultado Estruturado:** Retorna uma estimativa em porcentagem da
    probabilidade de a notícia ser verdadeira e uma justificativa
    concisa.
-   **Reanálise Inteligente:** Se a confiança inicial for baixa, o
    sistema investiga automaticamente pontos específicos de contradição
    antes de dar o veredito.
-   **Sistema de Cache Local:**
    -   Salva os resultados das análises no armazenamento local do
        navegador (`chrome.storage.local`) para economizar cota de API.
    -   Ao reanalisar uma URL dentro de 24 horas, pergunta ao usuário se
        deseja usar o resultado cacheado ou realizar uma nova análise.

## Tecnologias Utilizadas

-   **Frontend:** HTML5, CSS3, JavaScript (ES Modules)
-   **Extração de Conteúdo:** @mozilla/readability
-   **Busca de Evidências:** Google Custom Search API (CSE)
-   **IA Generativa:** Google Gemini Flash (Texto e Visão)
-   **Armazenamento:** Chrome Storage API

## Como Usar

1.  Clone este repositório:
    ```bash
    git clone https://github.com/LucasMatos-dev/TCC-Truth-Chrome-Checker.git
    ```

2. Navegue até o diretório do projeto:
   ```bash
    cd TCC-Truth-Chrome-Checker
    ```

4.  Carregue a extensão no Chrome (ou navegador baseado em Chromium):

    -   Acesse `chrome://extensions/`
    -   Ative o `Modo de desenvolvedor`.
    -   Clique em `Carregar sem compactação`.
    -   Selecione a pasta `extension` que contém o `manifest.json`.

5.  **Configure as chaves de API:**

    -   Clique no ícone da extensão.
    -   Vá para **Configurações**.
    -   Insira:
        -   **Chave API Gemini**
        -   **Chave API Custom Search**
        -   **ID do Mecanismo de Pesquisa**
    -   Clique em "Salvar Configurações".

6.  Navegue até uma notícia e clique em "Analisar Página Atual".

## Estrutura do Projeto

    TCC-TRUTH-CHROME-CHECKER/
    ├── extension/                     # Código fonte da extensão
    │   ├── assets/                    # Ícones e imagens dos tutoriais
    │   ├── content/                   # Script injetado na página (DOM)
    │   │   └── content.js             # Extração e limpeza do texto
    │   ├── lib/                       # Bibliotecas de terceiros
    │   │   └── readability.js         # Mozilla Readability
    │   ├── popup/                     # Interface do usuário (Popup)
    │   │   ├── js/                    # Lógica da aplicação
    │   │   │   ├── application/       # Regras de negócio e fluxo de análise
    │   │   │   ├── infrastructure/    # Comunicação com APIs e Storage
    │   │   │   ├── utils/             # Funções utilitárias
    │   │   │   ├── view/              # Manipulação do DOM e UI
    │   │   │   ├── config.js          # Constantes globais
    │   │   │   └── main.js            # Ponto de entrada
    │   │   ├── popup.html             # Estrutura HTML
    │   │   └── style.css              # Estilos
    │   └── manifest.json              # Configuração principal da extensão
    ├── teste_noticia/                 # Arquivos HTML para testes locais
    ├── .gitignore
    └── README.md

## Configuração da API

O projeto requer chaves de API, configuradas diretamente na interface da
extensão e salvas no armazenamento local do navegador.
