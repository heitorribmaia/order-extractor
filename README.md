# FloraBot AI 🌸 (Extração Automática de Pedidos via WhatsApp)

Este repositório contém um fluxo de automação construído no **n8n** focado na extração inteligente de pedidos via WhatsApp. Desenvolvido para agilizar o atendimento de uma floricultura, o sistema processa mensagens de texto, áudio e imagem para consolidar as informações de compra de forma automatizada.

## 🚀 Funcionalidades Principais

* **Recepção de Webhooks:** Integração contínua com a Evolution API para capturar interações do WhatsApp em tempo real.
* **Processamento Multimídia:**
  * **Áudio:** Transcrição automática de áudios enviados por clientes utilizando a API do OpenAI (Whisper).
  * **Imagem:** Análise de fotos (buquês, referências, comprovantes) via OpenAI Langchain (`gpt-4o-mini`) para descrever os produtos com precisão.
* **Persistência de Contexto:** Armazenamento do histórico da conversa do cliente no PostgreSQL, permitindo que a IA entenda o contexto de trocas de mensagens quebradas.
* **Extração Inteligente com DeepSeek:** Utilização de um prompt estruturado que analisa o histórico e retorna um JSON padronizado com 8 campos críticos:
  1. Nome do cliente
  2. Produto escolhido
  3. Nome do presenteado
  4. Endereço completo
  5. Turno de entrega
  6. Data de entrega
  7. Mensagem do cartão
  8. Forma de pagamento

## 🛠️ Tecnologias Utilizadas

* [n8n](https://n8n.io/) - Ferramenta de automação de fluxo de trabalho.
* [Evolution API](https://evolution-api.com/) - Gateway para comunicação com o WhatsApp.
* [PostgreSQL](https://www.postgresql.org/) - Banco de dados para salvar o histórico das conversas.
* [OpenAI API](https://openai.com/) - Whisper (Áudio para texto) e GPT-4o-mini (Visão computacional).
* [DeepSeek API](https://www.deepseek.com/) - LLM focado na extração de dados JSON.

## ⚙️ Como Usar (Setup)

1. Importe o arquivo `.json` fornecido neste repositório para o seu painel do n8n.
2. Configure as credenciais necessárias no n8n:
   * **PostgreSQL** (Acesso ao seu banco de dados).
   * **OpenAI API** (Credenciais nativas do n8n e no Header Request do Whisper).
   * **DeepSeek API** (Chave de autenticação no nó HTTP Request).
3. Crie a tabela no seu banco PostgreSQL seguindo a estrutura esperada no nó `Insert rows in a table` (`historico_conversas_v4` com colunas `session_id` e `message`).
4. Aponte o Webhook do seu provedor (Evolution API) para a URL gerada pelo primeiro nó do n8n.
5. Ative o fluxo!

## 💡 Estrutura do Fluxo

O fluxo é dividido em três caminhos principais controlados por um nó *Switch*, dependendo do *payload* recebido (Texto, Imagem ou Áudio). Após processar a mídia e extrair o texto/descrição, os dados são salvos no banco. Posteriormente, todo o histórico da sessão é puxado, concatenado e enviado ao modelo DeepSeek para validação. Se todos os 8 requisitos forem atendidos (`completo: true`), a automação despacha um *callback* de volta para a Evolution API.