# Telegram Weather Chatbot - n8n Workflow

Este repositório contém um workflow automatizado para o n8n que funciona como um chatbot 
de previsão do tempo via Telegram. O bot recebe o nome de uma cidade e retorna a 
temperatura atual em tempo real utilizando a API da OpenWeather.

📋 **Descrição do Projeto**
O chatbot foi desenvolvido para atender aos seguintes requisitos técnicos:

- **Trigger**: Inicia através de mensagens de texto recebidas pelo Telegram.
- **Processamento**: Normalização de texto e tratamento de entradas do usuário.
- **Integração**: Consulta de dados climáticos via API OpenWeather com parâmetros em português e unidades em Celsius.
- **Validação**: Verificação de integridade da resposta e tratamento de erros para cidades não encontradas.
- **Saída**: Resposta formatada com emojis informativos ou mensagens de erro padronizadas.

🚀 **Instruções de Importação**
Para utilizar este workflow no seu ambiente n8n, siga os passos abaixo:

1. Faça o download do arquivo workflow-telegram-chatbot.json presente neste repositório.
2. Acesse a interface do seu n8n.
3. No menu lateral, clique em Workflows e depois em Add Workflow (ou utilize o botão +)
4. Clique no menu de três pontos (canto superior direito) e selecione Import from File.
5. Selecione o arquivo .json baixado.

⚙️ **Configuração de Credenciais e Variáveis de Ambiente**
O projeto utiliza variáveis de ambiente para garantir que nenhuma chave sensível fique exposta no workflow.

1. Preparação do arquivo .env(lembrando de criar o arquivo .env com as variaveis abaixo e deixar na raiz da pasta onde localiza do docker compose)

# Token do bot gerado pelo @BotFather no Telegram
TELEGRAM_BOT_TOKEN=seu_token_aqui

# Chave de API da OpenWeather
OPENWEATHER_API_KEY=sua_chave_aqui

# Chave ngrok opicional caso esteja usando
NGROK_TOKEN=sua_chave_aqui

# Chave WEBHOOK_URL opicional caso esteja usando (pois o bot do telegram não aceita url local para se autenticar)
SUA_WEBHOOK_URL=sua_url_acesso_externo_ngrok

2. Configuração no n8n

Telegram: Crie uma nova credencial do tipo "Telegram API" no n8n. No campo de Token, o 
n8n utilizará a variável definida no seu ambiente Docker.

OpenWeather: O nó de consulta HTTP está configurado para buscar a chave 
OPENWEATHER_API_KEY diretamente das variáveis de ambiente do sistema.

🛠️ **Como Usar**
Após ativar o workflow, envie uma mensagem para o seu bot no Telegram informando o local no formato:

Cidade,UF,BR (Exemplo: São Paulo,SP,BR).

**Sucesso**: 🌤️ A temperatura em Alvares Machado é de 25°C.
**Erro**: ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).

🐳 Como rodar via Docker (Localmente), Aviso: a versão do n8n usada no projeto foi 2.16.2.
1. Preparação: Certifique-se de ter o Docker e o Docker Compose instalados.
2. Arquivos: Baixe o arquivo docker-compose.yml e o ngrok.yml deste repositório para uma pasta local.
3. AConfiguração: Crie o arquivo .env na mesma pasta com as suas chaves, conforme as instruções da seção de credenciais.
4. Execução: Abra o terminal na pasta raiz e execute o comando: docker compose up -d
5. Verificação: Verifique se todos os serviços estão rodando com o comando docker ps. O painel do n8n estará acessível em http://localhost:5678.
