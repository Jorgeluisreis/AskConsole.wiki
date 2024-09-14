# Documentação da Classe `Main`

A classe `Main` é o ponto de entrada principal da aplicação `AskConsole`. Sua função é configurar e iniciar a aplicação, gerenciando a inicialização dos componentes principais e exibindo o menu para o usuário.

## Descrição dos Componentes

### Objetos e Inicialização

1. **ApiKeyManager**
   - **Descrição**: Responsável por gerenciar a chave API necessária para autenticação com a API Gemini. Verifica se a chave está presente e a recupera quando necessário.
   - **Função no `main`**: Cria uma instância de `ApiKeyManager` para verificar a presença da chave API e fornecer a chave quando disponível.

2. **GeminiApiClient**
   - **Descrição**: Cliente para interagir com a API Gemini. Usa a chave API fornecida para autenticar e enviar solicitações à API.
   - **Função no `main`**: Se a chave API estiver presente, uma instância de `GeminiApiClient` é criada com a chave API para comunicação com a API Gemini.

3. **ConsoleService**
   - **Descrição**: Fornece serviços relacionados ao console, como interação com o usuário e gestão das conversas.
   - **Função no `main`**: Inicializa uma instância de `ConsoleService`. Se a chave API estiver disponível, o `ConsoleService` é configurado com o `GeminiApiClient`. Caso contrário, é inicializado sem o cliente da API.

4. **MenuManager**
   - **Descrição**: Gerencia a exibição e interação do menu principal da aplicação.
   - **Função no `main`**: Cria uma instância de `MenuManager` com o `ConsoleService` e `ApiKeyManager` e chama o método para exibir o menu.

### Fluxo de Execução

1. **Inicialização**: O método `main` começa criando uma instância de `ApiKeyManager` para verificar a presença da chave API.
2. **Configuração do Cliente da API**: Se a chave API estiver disponível, uma instância de `GeminiApiClient` é criada.
3. **Configuração do Serviço do Console**: O `ConsoleService` é inicializado com o `GeminiApiClient` se a chave API estiver presente; caso contrário, é inicializado sem o cliente da API.
4. **Inicialização do Menu**: Uma instância de `MenuManager` é criada e o menu é exibido ao usuário.

Essa estrutura garante que a aplicação seja configurada corretamente com base na disponibilidade da chave API e que o usuário tenha acesso ao menu principal para iniciar as interações.