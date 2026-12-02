# Central de Atendimento --- Documentação da API

**Documento de integração Frontend ↔ Backend**\
**Versão:** 1.0\
**Baseado no código-fonte enviado em 02/12/2026.**

> Esta documentação descreve as rotas encontradas no projeto enviado.
> Ela não documenta funcionalidades apenas planejadas. A base de
> conhecimento possui somente busca exposta por HTTP neste snapshot;
> upload/gerenciamento de documentos ainda não aparecem nas rotas.

## 1. Visão geral

-   **Framework:** Fastify
-   **Prefixos:** `/auth`, `/user`, `/chat`, `/requerimentos`,
    `/ocorrencias`, `/knowledge-base`
-   **Porta padrão:** `3333`
-   **Formato:** JSON, exceto upload (não implementado nas rotas atuais)
-   **Autenticação:** JWT Bearer
-   **Perfis:** `ALUNO` e `ADMIN`

Em desenvolvimento, a URL base padrão é:

``` text
http://localhost:3333
```

Em produção, substitua pela URL pública configurada para o backend.

### 1.1 Headers

Para rotas protegidas, enviar:

``` http
Authorization: Bearer <token>
Content-Type: application/json
```

Nas rotas GET com query string, `Content-Type` normalmente não é
necessário.

O token é retornado por `/auth/register` e `/auth/login`. O backend
assina o JWT com `sub` (ID do usuário) e `role` (perfil). O frontend
deve armazenar o token de forma segura e enviá-lo no header
`Authorization` em cada chamada protegida.

### 1.2 CORS

O backend permite a origem definida em `FRONTEND_URL`. Em
desenvolvimento, o `.env` do projeto indica `http://localhost:5173`. Se
o frontend usar outra origem/porta, o valor do backend deverá ser
ajustado.

### 1.3 Formato geral de erros

Erros de validação retornados pelos controllers seguem, em geral, este
formato:

``` json
{
  "message": "Dados inválidos.",
  "errors": {
    "campo": ["Mensagem de validação."]
  }
}
```

A API também possui um handler global. Erros não tratados são
registrados no log e retornam:

``` json
{
  "statusCode": 500,
  "message": "Erro interno do servidor."
}
```

O handler global usa a mensagem original quando o status é inferior a
500. Não trate o texto de erro como contrato estável; utilize
principalmente o status HTTP.

## 2. Resumo dos endpoints

  -------------------------------------------------------------------------------------------
  Método         Endpoint                      Autenticação   Perfil /       Descrição
                                                              escopo         
  -------------- ----------------------------- -------------- -------------- ----------------
  GET            `/health`                     Não            Público        Verifica API e
                                                                             conexão com
                                                                             banco

  POST           `/auth/register`              Não            Público        Cadastra usuário

  POST           `/auth/login`                 Não            Público        Autentica
                                                                             usuário

  GET            `/user/me`                    JWT            Usuário        Retorna o
                                                              autenticado    usuário atual

  POST           `/chat/message`               JWT            Usuário        Envia mensagem
                                                              autenticado    ao Ceuminha

  POST           `/requerimentos`              JWT            Usuário        Cria
                                                              autenticado    requerimento
                                                                             diretamente

  GET            `/requerimentos`              JWT            Próprio        Lista
                                                              usuário        requerimentos do
                                                                             usuário

  GET            `/requerimentos/:protocolo`   JWT            Próprio        Consulta
                                                              usuário        requerimento
                                                                             pelo protocolo

  PATCH          `/requerimentos/:id/status`   JWT            ADMIN          Atualiza status
                                                                             de requerimento

  POST           `/ocorrencias`                JWT            Usuário        Registra
                                                              autenticado    ocorrência

  GET            `/ocorrencias`                JWT            ALUNO:         Lista
                                                              próprias;      ocorrências
                                                              ADMIN: todas   

  GET            `/ocorrencias/:id`            JWT            ALUNO:         Consulta
                                                              própria;       ocorrência
                                                              ADMIN:         
                                                              qualquer       

  PATCH          `/ocorrencias/:id/status`     JWT            ADMIN          Atualiza status
                                                                             de ocorrência

  GET            `/knowledge-base/search?q=`   JWT            Usuário        Busca trechos
                                                              autenticado    semanticamente
                                                                             relevantes
  -------------------------------------------------------------------------------------------

## 3. Autenticação

### 3.1 Cadastro

`POST /auth/register`

Público. Cria uma conta com perfil padrão `ALUNO`.

**Body**

``` json
{
  "nome": "Maria da Silva",
  "email": "maria@email.com",
  "senha": "senha123",
  "matricula": "202612345"
}
```

  ------------------------------------------------------------------------
  Campo            Tipo                       Obrigatório Regra
  ---------------- ---------------- --------------------- ----------------
  `nome`           string                             Sim Mínimo de 3
                                                          caracteres

  `email`          string                             Sim Deve ser e-mail
                                                          válido

  `senha`          string                             Sim Mínimo de 8
                                                          caracteres

  `matricula`      string                             Não Opcional; deve
                                                          ser única quando
                                                          informada
  ------------------------------------------------------------------------

**Sucesso --- HTTP 201**

``` json
{
  "message": "Usuário cadastrado com sucesso.",
  "user": {
    "id": "uuid",
    "nome": "Maria da Silva",
    "email": "maria@email.com",
    "matricula": "202612345",
    "role": "ALUNO",
    "createdAt": "2026-12-02T12:00:00.000Z"
  },
  "token": "jwt..."
}
```

**Possíveis respostas** - `400`: dados inválidos; retorna `errors` por
campo. - `409`: e-mail ou matrícula já cadastrados.

A senha é armazenada como hash; ela não é devolvida na resposta. O
cadastro não aceita `role` no body: novas contas recebem `ALUNO`.

### 3.2 Login

`POST /auth/login`

Público.

**Body**

``` json
{
  "email": "maria@email.com",
  "senha": "senha123"
}
```

  Campo     Tipo       Obrigatório Regra
  --------- -------- ------------- --------------------
  `email`   string             Sim E-mail válido
  `senha`   string             Sim Não pode ser vazia

**Sucesso --- HTTP 200**

``` json
{
  "message": "Login realizado com sucesso.",
  "user": {
    "id": "uuid",
    "nome": "Maria da Silva",
    "email": "maria@email.com",
    "matricula": "202612345",
    "role": "ALUNO",
    "createdAt": "2026-12-02T12:00:00.000Z",
    "updatedAt": "2026-12-02T12:00:00.000Z"
  },
  "token": "jwt..."
}
```

**Possíveis respostas** - `400`: dados inválidos. - `401`: e-mail ou
senha incorretos.

O backend converte o e-mail para letras minúsculas antes da consulta.

### 3.3 Consultar usuário autenticado

`GET /user/me`

**Autenticação:** JWT.

**Sucesso --- HTTP 200**

``` json
{
  "user": {
    "id": "uuid",
    "nome": "Maria da Silva",
    "email": "maria@email.com",
    "matricula": "202612345",
    "role": "ALUNO",
    "createdAt": "2026-12-02T12:00:00.000Z"
  }
}
```

**Possíveis respostas** - `401`: token ausente, inválido ou expirado. -
`404`: usuário não encontrado.

## 4. Chat --- Ceuminha

### Enviar mensagem

`POST /chat/message`

**Autenticação:** JWT.

**Body**

``` json
{
  "message": "Quais são meus requerimentos?",
  "conversationId": "uuid-opcional"
}
```

  --------------------------------------------------------------------------
  Campo              Tipo                       Obrigatório Regra
  ------------------ ---------------- --------------------- ----------------
  `message`          string                             Sim Após trim, entre
                                                            1 e 4000
                                                            caracteres

  `conversationId`   UUID                               Não Se omitido, uma
                                                            nova conversa é
                                                            criada
  --------------------------------------------------------------------------

**Sucesso --- HTTP 200**

``` json
{
  "message": "Mensagem enviada com sucesso.",
  "data": {
    "conversationId": "uuid",
    "userMessage": "Quais são meus requerimentos?",
    "assistantMessage": "Claro! Vou consultar seus requerimentos."
  }
}
```

A resposta textual acima é ilustrativa. O texto real de
`assistantMessage` é gerado pelo Gemini.

**Possíveis respostas** - `400`: body inválido. - `401`: token ausente
ou inválido. - `404`: `conversationId` informado não existe ou não
pertence ao usuário. - `500`: falha interna ou de serviço externo.

**Comportamento importante** - A primeira mensagem, sem
`conversationId`, cria uma conversa. - Para continuar uma conversa, o
frontend deve guardar o `conversationId` retornado e enviá-lo nas
próximas mensagens. - O backend recupera até as 20 mensagens mais
recentes para contexto. - As mensagens do usuário e do assistente são
persistidas. - O histórico é isolado por usuário. - O chatbot pode
consultar requerimentos e ocorrências do aluno e executar ações
permitidas, como preparar/confirmar requerimentos e registrar
ocorrências. - A criação de requerimento via chatbot exige preparação e
confirmação explícita do aluno. - O registro de ocorrência via chatbot
acontece diretamente quando o aluno solicita e os dados necessários
estão disponíveis.

**Fluxo recomendado no frontend** 1. Enviar `message` sem
`conversationId` na primeira interação. 2. Guardar
`data.conversationId`. 3. Renderizar `data.userMessage` e
`data.assistantMessage`. 4. Nas mensagens seguintes, enviar o mesmo
`conversationId`.

Não há endpoint HTTP de listagem de conversas ou mensagens no snapshot
analisado.

## 5. Requerimentos

Tipos permitidos:

-   `RECEBIMENTO_PROVA`
-   `APROVEITAMENTO_ESTUDOS`
-   `TRANCAMENTO`
-   `OUTRO`

Status permitidos:

-   `ABERTO`
-   `EM_ANALISE`
-   `DEFERIDO`
-   `INDEFERIDO`

### 5.1 Criar requerimento

`POST /requerimentos`

**Autenticação:** JWT.

**Body**

``` json
{
  "tipo": "TRANCAMENTO",
  "descricao": "Solicito o trancamento da matrícula do semestre atual."
}
```

  Campo         Tipo       Obrigatório Regra
  ------------- -------- ------------- ------------------------------
  `tipo`        enum               Sim Um dos quatro tipos listados
  `descricao`   string             Sim Entre 10 e 2000 caracteres

**Sucesso --- HTTP 201**

``` json
{
  "message": "Requerimento criado com sucesso.",
  "data": {
    "id": "uuid",
    "protocolo": "REQ-2026-AB12CD34",
    "tipo": "TRANCAMENTO",
    "descricao": "Solicito o trancamento da matrícula do semestre atual.",
    "status": "ABERTO",
    "userId": "uuid",
    "createdAt": "2026-12-02T12:00:00.000Z",
    "updatedAt": "2026-12-02T12:00:00.000Z"
  }
}
```

O protocolo é gerado pelo backend. Não envie `protocolo`, `status` ou
`userId` no body.

**Possível resposta** - `400`: dados inválidos. - `401`: não
autenticado.

### 5.2 Listar meus requerimentos

`GET /requerimentos`

**Autenticação:** JWT.

**Sucesso --- HTTP 200**

``` json
{
  "data": [
    {
      "id": "uuid",
      "protocolo": "REQ-2026-AB12CD34",
      "tipo": "TRANCAMENTO",
      "descricao": "Solicito o trancamento da matrícula do semestre atual.",
      "status": "ABERTO",
      "userId": "uuid",
      "createdAt": "2026-12-02T12:00:00.000Z",
      "updatedAt": "2026-12-02T12:00:00.000Z"
    }
  ]
}
```

Retorna somente os requerimentos do usuário autenticado, em ordem
decrescente de criação.

### 5.3 Consultar requerimento por protocolo

`GET /requerimentos/:protocolo`

Exemplo:

``` http
GET /requerimentos/REQ-2026-AB12CD34
```

**Autenticação:** JWT.

**Sucesso --- HTTP 200**

``` json
{
  "data": {
    "id": "uuid",
    "protocolo": "REQ-2026-AB12CD34",
    "tipo": "TRANCAMENTO",
    "descricao": "Solicito o trancamento da matrícula do semestre atual.",
    "status": "EM_ANALISE",
    "userId": "uuid",
    "createdAt": "2026-12-02T12:00:00.000Z",
    "updatedAt": "2026-12-02T13:00:00.000Z"
  }
}
```

**Possíveis respostas** - `401`: não autenticado. - `404`: requerimento
não encontrado para o usuário autenticado.

### 5.4 Atualizar status de requerimento

`PATCH /requerimentos/:id/status`

**Autenticação:** JWT. **Permissão:** somente `ADMIN`.

**Body**

``` json
{
  "status": "EM_ANALISE"
}
```

Status aceitos: `ABERTO`, `EM_ANALISE`, `DEFERIDO`, `INDEFERIDO`.

**Sucesso --- HTTP 200**

``` json
{
  "message": "Status atualizado com sucesso.",
  "data": {
    "id": "uuid",
    "protocolo": "REQ-2026-AB12CD34",
    "tipo": "TRANCAMENTO",
    "descricao": "Solicito o trancamento da matrícula do semestre atual.",
    "status": "EM_ANALISE",
    "userId": "uuid",
    "createdAt": "2026-12-02T12:00:00.000Z",
    "updatedAt": "2026-12-02T13:00:00.000Z"
  }
}
```

**Possíveis respostas** - `400`: ID ou status inválido. - `401`: não
autenticado. - `403`: perfil diferente de `ADMIN`.

**Observação técnica:** no código atual, o controller não trata
explicitamente o caso em que o ID UUID é válido, mas não existe no
banco. O service retorna `null`, e o controller ainda responde com
sucesso contendo `data: null`. Recomenda-se corrigir isso para retornar
`404` antes da integração final.

## 6. Ocorrências

Tipos permitidos:

-   `ACADEMICO`
-   `ATENDIMENTO`
-   `INFRAESTRUTURA`
-   `SISTEMA`
-   `OUTRO`

Status permitidos:

-   `ABERTA`
-   `EM_ANDAMENTO`
-   `RESOLVIDA`

### 6.1 Registrar ocorrência

`POST /ocorrencias`

**Autenticação:** JWT.

**Body**

``` json
{
  "titulo": "Problema no acesso ao portal",
  "descricao": "Não consigo acessar o portal do aluno desde ontem.",
  "tipo": "SISTEMA"
}
```

  Campo         Tipo       Obrigatório Regra
  ------------- -------- ------------- ----------------------------
  `titulo`      string             Sim Entre 5 e 100 caracteres
  `descricao`   string             Sim Entre 10 e 2000 caracteres
  `tipo`        enum               Sim Um dos tipos listados

**Sucesso --- HTTP 201**

``` json
{
  "id": "uuid",
  "titulo": "Problema no acesso ao portal",
  "descricao": "Não consigo acessar o portal do aluno desde ontem.",
  "tipo": "SISTEMA",
  "status": "ABERTA",
  "userId": "uuid",
  "createdAt": "2026-12-02T12:00:00.000Z",
  "updatedAt": "2026-12-02T12:00:00.000Z"
}
```

O status inicial é `ABERTA` e o `userId` é obtido do JWT, não do body.

**Possíveis respostas** - `400`: dados inválidos. - `401`: não
autenticado.

### 6.2 Listar ocorrências

`GET /ocorrencias`

**Autenticação:** JWT.

**Sucesso --- HTTP 200**

A resposta é um array direto, sem propriedade `data`:

``` json
[
  {
    "id": "uuid",
    "titulo": "Problema no acesso ao portal",
    "descricao": "Não consigo acessar o portal do aluno desde ontem.",
    "tipo": "SISTEMA",
    "status": "ABERTA",
    "userId": "uuid",
    "createdAt": "2026-12-02T12:00:00.000Z",
    "updatedAt": "2026-12-02T12:00:00.000Z"
  }
]
```

-   `ALUNO`: recebe somente as próprias ocorrências.
-   `ADMIN`: recebe todas as ocorrências.

### 6.3 Consultar ocorrência por ID

`GET /ocorrencias/:id`

**Autenticação:** JWT.

Exemplo:

``` http
GET /ocorrencias/550e8400-e29b-41d4-a716-446655440000
```

**Sucesso --- HTTP 200:** retorna o objeto da ocorrência diretamente,
sem envelope `data`.

**Possíveis respostas** - `400`: ID não é UUID válido. - `401`: não
autenticado. - `404`: ocorrência não encontrada ou sem permissão de
acesso.

Um aluno só consulta ocorrência própria. Um administrador pode consultar
qualquer ocorrência.

### 6.4 Atualizar status de ocorrência

`PATCH /ocorrencias/:id/status`

**Autenticação:** JWT. **Permissão:** somente `ADMIN`.

**Body**

``` json
{
  "status": "EM_ANDAMENTO"
}
```

**Sucesso --- HTTP 200:** retorna o objeto atualizado diretamente.

``` json
{
  "id": "uuid",
  "titulo": "Problema no acesso ao portal",
  "descricao": "Não consigo acessar o portal do aluno desde ontem.",
  "tipo": "SISTEMA",
  "status": "EM_ANDAMENTO",
  "userId": "uuid",
  "createdAt": "2026-12-02T12:00:00.000Z",
  "updatedAt": "2026-12-02T13:00:00.000Z"
}
```

**Possíveis respostas** - `400`: ID ou status inválido. - `401`: não
autenticado. - `403`: perfil diferente de `ADMIN`. - `404`: ocorrência
não encontrada.

## 7. Base de conhecimento

### Buscar conteúdo relevante

`GET /knowledge-base/search?q=<pergunta>`

**Autenticação:** JWT.

A query string `q` é obrigatória, com mínimo de 2 e máximo de 150
caracteres.

Exemplo:

``` http
GET /knowledge-base/search?q=Como%20solicitar%20trancamento
```

**Sucesso --- HTTP 200**

``` json
{
  "query": "Como solicitar trancamento",
  "total": 2,
  "results": [
    {
      "id": "uuid-do-chunk",
      "title": "Manual acadêmico",
      "content": "Trecho de conteúdo recuperado do documento...",
      "similarity": 0.82
    },
    {
      "id": "uuid-do-chunk-2",
      "title": "Perguntas frequentes",
      "content": "Outro trecho relacionado à pergunta...",
      "similarity": 0.76
    }
  ]
}
```

Os valores acima são exemplos ilustrativos. A busca utiliza embeddings
do Gemini e similaridade vetorial; retorna no máximo três trechos.
`similarity` é um escore de similaridade, não uma probabilidade.

**Possíveis respostas** - `400`: query ausente ou fora dos limites. -
`401`: não autenticado.

**Limite da implementação atual:** não existem rotas HTTP para upload de
PDF, cadastro de texto/FAQ/link, listagem, edição ou exclusão de
documentos. Embora existam dependências e configuração do Supabase no
projeto, elas não representam por si só endpoints disponíveis ao
frontend.

## 8. Health check

### Verificar API e banco

`GET /health`

Público, sem token.

**Sucesso --- HTTP 200**

``` json
{
  "status": "ok",
  "message": "API do Portal CEUMA funcionando.",
  "database": "connected"
}
```

**Falha de conexão com banco --- HTTP 503**

``` json
{
  "status": "error",
  "message": "Não foi possível conectar ao banco de dados.",
  "database": "disconnected"
}
```

## 9. Integração prática no frontend

### 9.1 Exemplo com Fetch

``` ts
const API_URL = "http://localhost:3333";

async function apiFetch(
  path: string,
  options: RequestInit = {},
  token?: string,
) {
  const response = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  });

  const body = await response.json().catch(() => null);

  if (!response.ok) {
    throw {
      status: response.status,
      body,
    };
  }

  return body;
}
```

**Login**

``` ts
const result = await apiFetch("/auth/login", {
  method: "POST",
  body: JSON.stringify({
    email: "maria@email.com",
    senha: "senha123",
  }),
});

const token = result.token;
```

**Enviar mensagem**

``` ts
const result = await apiFetch(
  "/chat/message",
  {
    method: "POST",
    body: JSON.stringify({
      message: "Olá, Ceuminha!",
      conversationId: undefined,
    }),
  },
  token,
);

console.log(result.data.assistantMessage);
const conversationId = result.data.conversationId;
```

Nas mensagens seguintes, envie o `conversationId` retornado.

### 9.2 Regras importantes para o frontend

1.  Não envie `senha` em chamadas posteriores ao login.
2.  Não confie no perfil armazenado apenas no estado do frontend para
    liberar ações administrativas; o backend valida o JWT e o perfil.
3.  Não envie `userId` para criar requerimentos ou ocorrências; o
    backend identifica o usuário pelo token.
4.  Trate `401` encerrando a sessão ou solicitando novo login.
5.  Trate `403` como falta de permissão.
6.  Trate `400` exibindo erros de validação quando disponíveis.
7.  Preserve os enums exatamente como definidos (por exemplo,
    `EM_ANALISE`).
8.  Observe que as respostas de ocorrências não usam o mesmo envelope
    das respostas de requerimentos.
9.  Na conversa, preserve o `conversationId` para manter o contexto.
10. Não implemente no frontend operações de base de conhecimento que
    ainda não possuem rota.

## 10. Pontos de atenção antes da integração final

Estes pontos foram observados diretamente no código enviado:

-   **Requerimentos:** o endpoint REST `POST /requerimentos` cria
    diretamente o requerimento. O fluxo de preparação e confirmação
    existe dentro do chatbot, não nesse endpoint REST.
-   **Status de requerimentos:** corrigir o tratamento de ID válido
    inexistente em `PATCH /requerimentos/:id/status`, para responder
    `404`.
-   **Admin:** o projeto contém o perfil `ADMIN`, mas o cadastro público
    sempre cria `ALUNO`. A criação/gestão de contas administrativas deve
    ser feita por processo seguro fora do cadastro público.
-   **Conversas:** não há rota REST para listar conversas ou recuperar
    mensagens antigas; o histórico é carregado internamente quando o
    frontend envia `conversationId`.
-   **Base de conhecimento:** só existe `GET /knowledge-base/search`
    exposto como rota neste snapshot.
-   **Paginação:** as rotas de listagem não recebem parâmetros de
    paginação no código atual.
-   **Documentação automática:** não foi encontrada configuração de
    Swagger/OpenAPI no código enviado.

## 11. Checklist de integração

-   [ ] Configurar `API_URL` por ambiente.
-   [ ] Implementar cadastro e login.
-   [ ] Guardar e enviar JWT nas rotas protegidas.
-   [ ] Carregar usuário com `/user/me` ao iniciar sessão.
-   [ ] Implementar chat preservando `conversationId`.
-   [ ] Implementar listagem e consulta de requerimentos.
-   [ ] Implementar abertura de requerimento.
-   [ ] Implementar registro e acompanhamento de ocorrências.
-   [ ] Implementar telas administrativas para atualização de status.
-   [ ] Implementar busca da base de conhecimento, se necessária no
    frontend.
-   [ ] Testar estados de erro `400`, `401`, `403`, `404`, `500` e
    `503`.

------------------------------------------------------------------------

**Fonte da documentação:** código-fonte do projeto
`Central-Atendimento2.zip`, incluindo `src/app.ts`, rotas, controllers,
schemas e services dos módulos, além de `prisma/schema.prisma`. Exemplos
de IDs, protocolos, datas, mensagens do Gemini e escores são
ilustrativos; os formatos e regras descritos foram extraídos da
implementação.
