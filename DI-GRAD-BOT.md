# DI GRAD BOT
## Breve Descrição

O **GradBot** é um sistema de *Retrieval-Augmented Generation* (RAG) projetado para atuar como um assistente virtual especializado em documentos regulatórios e acadêmicos.

* **Função Principal:** Atuar como um chatbot inteligente que responde a perguntas baseadas estritamente no contexto de documentos (PDFs) carregados no sistema.
* **Funções Específicas:**
    * **Ingestão de Documentos:** Upload de arquivos (focando em PDFs), com extração automática de texto e conversão para Markdown.
    * **Processamento de Dados:** Fragmentação (*chunking*) inteligente e geração de *embeddings* (vetores) para busca semântica.
    * **Gerenciamento:** Listagem e remoção de documentos indexados na base de dados vetorial.
    * **Consulta:** Interface de chat interativa onde o usuário faz perguntas em linguagem natural e recebe respostas embasadas nos textos processados.
* **Público-Alvo:** O programa foi concebido para atender estudantes, professores e funcionários do **Programa de Pós-Graduação da PUC-Rio**, facilitando o acesso a informações sobre normas, regimentos e procedimentos acadêmicos.
* **Natureza do Programa:** Ferramenta utilitária funcional (protótipo avançado), composta por um *backend* em Python (FastAPI) e um *frontend* em React.
* **Ressalvas:** O sistema depende de uma chave de API da OpenAI (`OPENAI_API_KEY`) para a geração de embeddings e respostas. Além disso, a persistência dos dados vetoriais depende do serviço Qdrant estar em execução via Docker.

## Visão de Projeto

Esta seção apresenta cenários que orientam o design, o uso e a evolução do GradBot.

### Cenário Positivo 1 (Uso Acadêmico Padrão)
**Ana**, uma aluna de mestrado, precisa saber quantos créditos são necessários para defender sua dissertação, mas não quer ler o regimento inteiro. Ela acessa o GradBot, confirma que o documento "Regulamento-PG-DI-2022-12-06" já está carregado na aba de documentos. Ela vai para a aba de Chat e pergunta: "Quantos créditos em disciplinas são obrigatórios para o mestrado?". O sistema recupera os trechos relevantes do regimento, processa a informação e responde: "De acordo com a Seção 4.1 do documento, são necessários 24 créditos em disciplinas para o mestrado." Ana satisfaz sua dúvida em segundos.

### Cenário Positivo 2 (Atualização de Normas)
**Carlos**, secretário do departamento, recebeu uma nova versão das normas de concessão de bolsas. Ele acessa a aba "Gerenciar Documentos" do GradBot. Primeiro, ele localiza o arquivo antigo "Normas_Bolsas_2023.pdf" e clica no ícone de lixeira para removê-lo, garantindo que o bot não use informações obsoletas. Em seguida, ele faz o upload do novo arquivo "Normas_Bolsas_2025.pdf". O sistema processa o arquivo, extrai o texto e indexa os vetores. Carlos vai ao chat e testa: "Qual a vigência máxima da bolsa de doutorado?". O bot responde corretamente com base no novo documento inserido.

### Cenário Negativo 1 (Alucinação/Fora do Escopo)
**João** entra no GradBot e, por curiosidade, pergunta: "Qual é o cardápio do bandejão hoje?". O sistema busca na base de dados vetorial (Qdrant) e não encontra nenhuma similaridade semântica com os documentos acadêmicos indexados (regimentos, normas). O modelo de linguagem, instruído pelo *system prompt* a não usar conhecimento prévio externo e a focar apenas no contexto fornecido, responde educadamente: "Não encontrei informações suficientes sobre este tópico nos documentos normativos fornecidos. Por favor, reformule a pergunta ou consulte o site do Departamento."

### Cenário Negativo 2 (Limitação Técnica/Formato)
**Beatriz** tenta fazer o upload de uma imagem digitalizada de um documento antigo (`regimento_scan.jpg`) ou de um arquivo de texto corrompido. Embora a interface permita a seleção do arquivo, o processo de extração de texto pode não conseguir converter o conteúdo para Markdown com precisão. O sistema retorna uma mensagem de erro ou processa um texto vazio. Beatriz percebe que precisa converter a imagem para um PDF com alguma ferramenta de OCR avançada antes de tentar novamente.

## Documentação Técnica do Projeto

Esta seção detalha a arquitetura e as tecnologias para desenvolvedores que desejam manter ou evoluir o GradBot.

### Especificação de Requisitos e Tecnologias
* **Backend:** Python 3.11 utilizando **FastAPI**.
* **Frontend:** React 19 com **Tailwind CSS**.
* **Banco de Dados Vetorial:** **Qdrant** (rodando via Docker).
* **LLM & Embeddings:** Integração com **OpenAI** (modelos `gpt-5-mini` para chat e `text-embedding-3-small` para vetorização).
* **Processamento de Documentos:**
    * Extração: `docling` (conversão de documentos para Markdown).
    * Chunking: `chonkie` (fragmentação recursiva/semântica de texto).
* **Containerização:** Docker e Docker Compose.

### Arquitetura e Fluxo de Dados
O sistema opera em uma arquitetura de microsserviços orquestrada pelo `docker-compose.yml`:

1.  **Ingestão (`/documents/insert`):**
    * O usuário envia um arquivo via Frontend.
    * O Backend salva temporariamente, usa `DoclingExtractor` para converter em Markdown.
    * O texto é dividido em pedaços menores pelo `MarkdownChunker`.
    * O `OpenAiEmbedder` gera vetores para cada pedaço.
    * O `IndexManager` salva os vetores e metadados (texto original, nome do arquivo) no **Qdrant**.

2.  **Consulta (`/chat/interact`):**
    * O usuário envia uma mensagem.
    * O Backend vetoriza a pergunta.
    * O `QdrantVectorDatabase` recupera os pedaços de texto mais similares (busca semântica).
    * Um *prompt* é montado contendo a pergunta + os pedaços recuperados (Contexto).
    * A LLM (OpenAI) gera a resposta final baseada apenas no contexto.

### Sobre o Código
* **Tipagem:** O código Python utiliza *Type Hints* rigorosos (`typing.List`, `uuid.UUID`, etc.) e modelos Pydantic (`DataPoint`) para validação de dados.
* **Padrões de Projeto:** Uso intenso de Injeção de Dependência e Classes Base Abstratas (`BaseExtractor`, `BaseChunker`, `BaseVectorDatabase`) permitindo a troca fácil de implementações (ex: trocar OpenAI por Llama localmente).

## Manual de Utilização para Usuários Contemplados

### Guia de Instruções

**Tarefa A: Gerenciar Documentos (Upload e Remoção)**

Para adicionar conhecimento ao Chatbot:
1.  Acesse a aba **"Gerenciar Documentos"**.
2.  Clique na área pontilhada ou no ícone de upload para selecionar um arquivo PDF do seu computador.
3.  Aguarde o processamento (o status mudará de "Processando..." para sucesso).
4.  O documento aparecerá na lista abaixo.

Para remover um documento:
1.  Na lista de documentos carregados, localize o arquivo desejado.
2.  Clique no ícone de **Lixeira** (vermelho) ao lado do nome do arquivo.
3.  Confirme que o arquivo desapareceu da lista.

**Tarefa B: Conversar com o Bot**

Para obter informações sobre as normas:
1.  Clique na aba **"Chat"**.
2.  Digite sua pergunta na caixa de texto inferior (ex: "Quais são os prazos para qualificação?").
3.  Pressione `Enter` ou clique no botão **"Enviar"**.
4.  Aguarde a resposta do assistente baseada nos documentos carregados.

### Exceções ou potenciais problemas

**Se [O chat não responder ou der erro de API]**
{
    Então faça: Verifique se a chave da API da OpenAI está configurada corretamente nas variáveis de ambiente do Docker (`OPENAI_API_KEY`). Verifique também se o container do Backend está rodando (`docker ps`).
}

**Se [O documento não aparecer na lista após o upload]**
{
    Então faça: Clique no botão verde **"Reload"** na parte inferior da aba de documentos para forçar uma atualização da lista junto ao banco de dados.
}

**Se [A resposta for "Não encontrei informações..."]**
{
    É porque: O documento que contém essa informação ainda não foi carregado, ou a pergunta está muito diferente dos termos usados no documento. Tente carregar o documento pertinente ou reformular a pergunta usando termos mais técnicos presentes nas normas.
}