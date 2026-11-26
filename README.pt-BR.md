<p align="center">
  <a href="README.md">English</a> · <strong>Português (Brasil)</strong>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mavis-logo-on-dark.png">
    <img src="assets/mavis-logo-on-light.png" alt="Mavis" width="320">
  </picture>
</p>

<p align="center">
  <strong>Automação de comentários para DM no Instagram — arquitetura do backend e decisões de engenharia</strong>
</p>

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-orange">
  <img alt="Spring Boot 4" src="https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Flyway-336791">
  <img alt="Meta Graph API" src="https://img.shields.io/badge/Meta%20Graph%20API-v27.0-0866FF">
</p>

---

Este repositório documenta o backend do **Mavis**. É uma referência de apresentação e arquitetura — o código-fonte da aplicação não é publicado aqui.

## Sumário

1. [Visão geral](#visão-geral)
2. [Funcionalidades principais](#funcionalidades-principais)
3. [Arquitetura do backend](#arquitetura-do-backend)
4. [Stack de tecnologias](#stack-de-tecnologias)
5. [Fluxo de requisição e processamento](#fluxo-de-requisição-e-processamento)
6. [Processamento do webhook](#processamento-do-webhook)
7. [Processamento assíncrono de mensagens](#processamento-assíncrono-de-mensagens)
8. [Modelo de dados](#modelo-de-dados)
9. [Segurança e confiabilidade](#segurança-e-confiabilidade)
10. [Decisões de engenharia](#decisões-de-engenharia)
11. [Estrutura do projeto](#estrutura-do-projeto)
12. [Visão geral da API](#visão-geral-da-api)
13. [Testes](#testes)
14. [Desafios técnicos](#desafios-técnicos)
15. [Status do projeto](#status-do-projeto)

---

## Visão geral

Criadores de conteúdo e pequenos negócios costumam pedir ao público que *"comente uma palavra para receber o link"*. Responder cada um desses comentários manualmente não escala.

O Mavis permite que o dono de uma conta profissional do Instagram a conecte pelo login da Meta, defina **automações** — uma ou mais palavras-chave e uma mensagem privada — e deixe o sistema responder em privado a cada pessoa que comentar uma dessas palavras. Cada comentário e cada resposta ficam registrados para que o dono acompanhe o que aconteceu.

Por trás dessa ideia simples, o backend lida com um provedor OAuth externo, webhooks assinados, correspondência de palavras-chave, uma fila de saída persistida, um worker em segundo plano que conversa com a Meta Graph API, estados de entrega com novas tentativas e isolamento rigoroso de dados por usuário.

## Funcionalidades principais

- **API REST** para gerenciar usuários, automações e contas do Instagram conectadas.
- **Autenticação JWT** (stateless, HS256) com senhas armazenadas em BCrypt.
- **Conexão com o Instagram via OAuth da Meta** — Facebook Login for Business com uma configuração de login e um `state` de uso único e com validade.
- **Recebimento de webhooks assinados** — comentários enviados pela Meta só são aceitos com assinatura HMAC-SHA256 válida.
- **Correspondência de palavras-chave** — sem distinção de acentos e maiúsculas, por palavras inteiras e com desempate determinístico.
- **Fila de mensagens persistida** no PostgreSQL, desacoplando o recebimento do evento do envio.
- **Worker em segundo plano** que envia *Private Replies* do Instagram pela Meta Graph API.
- **Idempotência e prevenção de duplicidade** na aplicação e no banco.
- **Máquina de estados de envio com novas tentativas limitadas** e tratamento explícito de resultados incertos.
- **Histórico de processamento** — cada comentário, automação acionada e status da resposta.
- **Isolamento de dados por usuário** em todas as consultas.
- **Tokens de integração criptografados** (AES-256-GCM) em repouso.
- **Exclusão de dados do usuário** — desconectar uma conta do Instagram ou excluir a conta inteira e seus dados.

## Arquitetura do backend

```mermaid
flowchart LR
  FE["Frontend web<br/>(chamadas pelo servidor)"] -- "HTTPS + JWT" --> SEC
  subgraph Backend["Aplicação Spring Boot"]
    SEC["Cadeia de filtros de segurança<br/>validação do JWT"] --> API["Controllers REST"]
    WHC["Endpoint do webhook"] --> SIG["Validador de assinatura<br/>HMAC-SHA256"]
    SIG --> WHS["Serviço do webhook<br/>correspondência + persistência"]
    API --> SVC["Serviços de domínio"]
    SVC --> REPO["Repositórios Spring Data"]
    WHS --> REPO
    WRK["Worker agendado"] --> SND["Serviço de envio de mensagens"]
    SND --> REPO
    SND --> GC["Cliente da Meta Graph API"]
    SVC --> GC
  end
  REPO --> DB[("PostgreSQL<br/>schema gerenciado pelo Flyway")]
  META["Meta / Instagram"] -- "eventos de comentário" --> WHC
  GC -- "Graph API" --> META
```

| Componente | Responsabilidade |
|---|---|
| **Cadeia de filtros de segurança** | Valida o JWT (assinatura, emissor, expiração e subject) antes de qualquer controller protegido ser executado. |
| **Controllers REST** | Traduzem HTTP em chamadas de serviço. Leem o usuário apenas do token e validam os DTOs de entrada. |
| **Serviços de domínio** | Regras de negócio e limites de transação (automações, OAuth, histórico, exclusão de dados). |
| **Repositórios** | Interfaces Spring Data JPA; os filtros por dono fazem parte das próprias consultas. |
| **Endpoint e validador do webhook** | Limite de tamanho, verificação de assinatura e leitura do JSON dos eventos da Meta. |
| **Serviço do webhook** | Identifica a conta, elimina duplicados, faz a correspondência de palavras-chave e registra o comentário — e, quando uma automação corresponde, enfileira um envio. Nunca chama a Meta. |
| **Worker agendado** | Consulta a fila persistida e conduz cada envio pelos seus estados. |
| **Cliente da Meta Graph API** | O único ponto que conversa com a Meta: troca do token, descoberta de contas, inscrição no webhook e respostas privadas. Tempos-limite curtos, sem redirecionamentos e erros normalizados em falhas tipadas. |
| **PostgreSQL** | Fonte de verdade do sistema. O schema evolui apenas por migrations versionadas do Flyway. |

## Stack de tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 25 |
| Framework | Spring Boot 4.1 (Spring Web MVC) |
| Segurança | Spring Security, OAuth2 Resource Server (JWT, HS256), BCrypt |
| Persistência | Spring Data JPA, Hibernate |
| Banco de dados | PostgreSQL |
| Migrations | Flyway (schema validado, nunca gerado automaticamente) |
| Validação | Jakarta Bean Validation |
| JSON | Jackson |
| Integração externa | Meta Graph API v27.0 via `RestClient` do Spring sobre o cliente HTTP do JDK |
| Criptografia | `javax.crypto` do JDK — AES-256-GCM, HMAC-SHA256 |
| Build | Maven (wrapper) |
| Testes | JUnit 5, Spring Boot Test, MockMvc, Mockito, Spring Security Test, banco PostgreSQL real de testes |
| Infraestrutura | Railway (aplicação + PostgreSQL gerenciado), Docker Compose para o banco local |

## Fluxo de requisição e processamento

```mermaid
flowchart LR
  A["Comentário no Instagram"] --> B["Entrega do webhook pela Meta"]
  B --> C["Validação da assinatura + payload"]
  C --> D["Identificação da conta + deduplicação"]
  D --> E["Correspondência de palavras-chave<br/>(automações ativas daquela conta)"]
  E --> F[("Registro do comentário<br/>+ envio enfileirado")]
  F --> G["Worker agendado"]
  G --> H["Reserva<br/>(lock otimista)"]
  H --> I["Meta Graph API<br/>Private Reply"]
  I --> J[("Estado do envio<br/>enviada / nova tentativa / falha / incerto")]
  J --> K["Histórico"]
```

1. **Recebimento do evento.** A Meta envia o comentário ao webhook. Tudo até a gravação do comentário acontece de forma síncrona nessa requisição, sem nenhuma chamada externa.
2. **Validação.** O corpo bruto tem tamanho limitado e sua assinatura é verificada antes da leitura do JSON.
3. **Conta e deduplicação.** O evento é associado a uma conta conectada pelo ID da conta do Instagram; um ID de comentário já registrado é ignorado.
4. **Correspondência.** O comentário é comparado apenas com as palavras-chave das automações *ativas* *daquela* conta.
5. **Persistência.** O comentário (somente metadados) e, quando há correspondência, um registro de envio são gravados na mesma transação.
6. **Envio.** O worker depois reserva o envio, chama a Graph API fora de qualquer transação de banco e registra o resultado, que fica visível no histórico.

## Processamento do webhook

- **Handshake de verificação.** Um `GET` responde ao desafio da Meta apenas quando o verify token configurado confere (comparação em tempo constante).
- **Assinatura.** Cada `POST` precisa do cabeçalho `X-Hub-Signature-256`. O HMAC é calculado sobre os bytes exatos recebidos, não sobre um JSON re-serializado, e comparado em tempo constante. Assinaturas ausentes ou inválidas são recusadas antes da leitura.
- **Payload.** Só são processados eventos `object = instagram` e alterações do campo `comments`; o resto é ignorado sem erro.
- **Identificação da conta.** Comentários de contas que não estão conectadas ao Mavis são confirmados e descartados.
- **Deduplicação.** Uma verificação de existência e uma restrição única no ID do comentário. Se duas entregas do mesmo comentário concorrerem, a restrição prevalece e a segunda é tratada como duplicada.
- **Classificação.** Cada comentário é registrado com um resultado: automação encontrada, sem correspondência, sem texto utilizável ou escrito pela própria conta (nunca respondido).
- **Regras de correspondência.** O texto é normalizado (acentos removidos, letras minúsculas, pontuação simplificada) e as palavras-chave precisam aparecer como palavras inteiras, na ordem. Se várias automações corresponderem, vence a palavra-chave mais longa e, em seguida, a automação mais antiga.
- **Minimização de dados.** O texto do comentário é lido em memória para a correspondência e nunca é armazenado.
- **Preparação do envio.** Quando há correspondência, o envio é criado na mesma transação do comentário. Seu estado inicial depende de o envio automático estar habilitado e da idade do comentário.

## Processamento assíncrono de mensagens

Receber um webhook e enviar uma mensagem são, de propósito, dois processos diferentes, ligados apenas pelo banco de dados.

| Síncrono (requisição do webhook) | Assíncrono (worker) |
|---|---|
| Validar, fazer a correspondência, registrar o comentário e enfileirar o envio | Reservar envios, chamar a Graph API, registrar resultados, tentar de novo |
| Nenhuma chamada de rede para a Meta | Todas as chamadas de saída para a Meta |
| Falha rápido; a Meta reenvia em caso de erro do servidor | Falhas viram estados persistidos, não erros HTTP |

**Worker.** Um componente `@Scheduled` do Spring, com intervalo fixo, consulta a fila em lotes pequenos. O bean só existe quando o envio automático está habilitado por configuração, então a funcionalidade pode ser desligada sem mudar código. Quando está desligada, a correspondência continua acontecendo e os envios aguardam em um estado de *aguardando liberação*.

**Estados do envio.**

```mermaid
stateDiagram-v2
  [*] --> AGUARDANDO_LIBERACAO: envio desligado ou comentário antigo
  [*] --> PENDENTE: envio ligado e comentário recente
  PENDENTE --> ENVIANDO: reservado (lock otimista)
  PENDENTE --> FALHA: automação pausada/excluída, prazo vencido, token inutilizável
  ENVIANDO --> ENVIADA: aceito pela Meta
  ENVIANDO --> PENDENTE: falha segura para nova tentativa
  ENVIANDO --> FALHA: recusado ou tentativas esgotadas
  ENVIANDO --> INCERTO: resultado desconhecido ou travado
  ENVIADA --> [*]
  FALHA --> [*]
  INCERTO --> [*]
```

- **Reserva.** Antes de chamar a Meta, o worker confere o envio de novo em uma transação curta: a automação continua ativa e ligada à mesma conta, o prazo de resposta não venceu, a mensagem é válida e o token armazenado pode ser decifrado. Só então o envio passa para *enviando* e o contador de tentativas é incrementado. Uma coluna de versão impede que dois workers reservem a mesma linha.
- **Novas tentativas.** Um número pequeno e limitado de tentativas, com esperas crescentes, aplicado apenas a falhas em que reenviar é comprovadamente seguro.
- **Resultados incertos.** Se o resultado de uma chamada não puder ser determinado — ou se um envio ficar em *enviando* tempo demais — ele é marcado como *incerto* e **nunca é reenviado automaticamente**. Preferimos uma resposta que não chegou a uma mensagem privada duplicada.
- **Problemas de token.** Uma resposta de token inválido marca a conta conectada como precisando de reconexão, em vez de tentar indefinidamente.

## Modelo de dados

Visão simplificada das principais tabelas e dos relacionamentos definidos nas migrations:

```mermaid
erDiagram
  USUARIOS ||--o{ AUTOMACOES : possui
  USUARIOS ||--o{ CONTAS_INSTAGRAM : conecta
  USUARIOS ||--o{ AUTORIZACOES_META : concede
  USUARIOS ||--o{ ESTADOS_OAUTH : inicia
  AUTORIZACOES_META ||--o{ CONTAS_INSTAGRAM : cobre
  CONTAS_INSTAGRAM ||--o{ AUTOMACOES : "roda em"
  AUTOMACOES ||--o{ PALAVRAS_CHAVE : tem
  CONTAS_INSTAGRAM ||--o{ COMENTARIOS_RECEBIDOS : recebe
  COMENTARIOS_RECEBIDOS ||--o| ENVIOS_MENSAGEM : "no máximo um"
```

- **Um envio por comentário** é garantido por uma restrição única, o que torna respostas duplicadas estruturalmente impossíveis.
- **Dono no próprio schema.** Uma automação referencia sua conta do Instagram por uma chave composta que inclui o dono, então o próprio banco recusa ligar uma automação à conta de outro usuário.
- **Cascatas no banco.** Excluir uma conta remove seus comentários e envios por regras `ON DELETE`, o que mantém a exclusão de dados como uma única operação transacional.
- **Evolução do schema.** Doze migrations versionadas do Flyway; o Hibernate apenas *valida* o schema na inicialização, então a aplicação se recusa a subir se código e banco divergirem.

## Segurança e confiabilidade

| Mecanismo | O que faz |
|---|---|
| Autenticação JWT | Tokens HS256 stateless, com expiração obrigatória e subject numérico; a identidade do usuário vem sempre do token. |
| BCrypt | Senhas são armazenadas apenas como hashes BCrypt. |
| Isolamento por usuário | Toda leitura e escrita é restrita ao usuário autenticado na própria consulta do repositório; recursos de terceiros respondem *não encontrado*. |
| Tokens de integração criptografados | Os tokens de acesso da Meta são cifrados com AES-256-GCM, com dados associados ligados ao dono, para que um valor copiado não possa ser decifrado em nome de outro usuário. |
| `state` do OAuth | Aleatório, armazenado apenas como hash, ligado ao usuário, de uso único e com validade curta. |
| Assinatura do webhook | HMAC-SHA256 sobre o corpo bruto, comparação em tempo constante e limite de tamanho do corpo. |
| Prevenção de duplicidade | Verificações na aplicação mais restrições únicas para comentários e envios. |
| Lock otimista | Coluna de versão nos envios. |
| Novas tentativas limitadas | Apenas para falhas seguras, com espera crescente. |
| Resultados incertos | Nunca reenviados automaticamente. |
| Validação de entrada | Bean Validation em todo DTO de requisição, alinhada ao motor de correspondência e aos limites de envio. |
| Tratamento de erros | Respostas `problem+json` (RFC 9457); erros inesperados são registrados sem mensagens nem stack traces que possam conter dados ou credenciais. |
| Logs sem segredos | Objetos de configuração e DTOs sobrescrevem `toString` para ocultar campos sensíveis; erros HTTP de saída que embutem URLs são descartados. |

## Decisões de engenharia

**O webhook nunca envia a mensagem.** A Meta espera respostas rápidas do webhook e reenvia em caso de erro. Chamar a Graph API dentro do webhook acoplaria os reenvios da Meta à própria latência e às falhas da Meta. Registrar o evento e enfileirar o envio mantém o recebimento rápido e torna cada resultado inspecionável.

**Uma fila no PostgreSQL em vez de um message broker.** O volume é moderado e os dados já vivem no PostgreSQL. Uma tabela com estados explícitos oferece durabilidade, enfileiramento transacional junto com o comentário e um histórico sem custo extra, sem operar mais um serviço.

**Idempotência é responsabilidade do banco.** Verificações na aplicação são rápidas, mas sujeitas a condições de corrida; restrições únicas garantem "um registro por comentário" e "um envio por comentário" mesmo com entregas concorrentes.

**Estados em vez de flags.** O envio é modelado como uma máquina de estados — aguardando liberação, pendente, enviando, enviada, falha e incerto —, cada um com um motivo. Isso transforma perguntas operacionais ("por que essa pessoa não recebeu a DM?") em uma consulta ao banco e em uma linha na página de histórico.

**Nenhuma chamada de rede dentro de transações.** A reserva e o registro do resultado são transações curtas e separadas em volta da chamada à Graph API, então uma chamada externa lenta nunca segura locks do banco.

**Melhor perder uma mensagem do que duplicá-la.** Quando o resultado de uma chamada é desconhecido, o sistema para em vez de tentar de novo.

**Isolamento por construção.** Os controllers nunca aceitam um ID de usuário vindo do corpo ou da URL; os serviços sempre passam o subject do token para consultas restritas ao dono, e o schema garante a posse onde ela é mais importante.

**O envio é uma chave de implantação.** O bean do worker é criado de forma condicional, então o envio automático pode ser desligado em um ambiente sem mexer no código; os envios continuam sendo registrados e simplesmente aguardam.

## Estrutura do projeto

```
backend/
├── config/        Segurança, encoder/decoder de JWT, hash de senhas, proteções de ambiente
├── security/      Emissão de tokens
├── exception/     Exceções de domínio e tratador global de erros
├── user/          Cadastro, login, usuário atual
├── automation/    CRUD de automações e motor de correspondência de palavras-chave
├── instagram/     OAuth da Meta, contas conectadas, cliente da Graph API, criptografia de tokens
├── webhook/       Recebimento de eventos assinados, classificação, registro de comentários
├── mensagem/      Fila de envios, worker e máquina de estados do envio
├── historico/     Consultas consolidadas do histórico
└── privacidade/   Desconexão de contas e exclusão de dados do usuário
```

Cada pacote de funcionalidade tem seus próprios controllers, serviços, DTOs, entidades e repositórios, então uma mudança em uma capacidade normalmente fica dentro de um único diretório.

## Visão geral da API

| Área | Endpoints |
|---|---|
| Autenticação | `POST /api/auth/login` |
| Usuários | `POST /api/usuarios` (cadastro), `GET /api/usuarios/me`, `DELETE /api/usuarios/me` (exclusão da conta, confirmada por senha) |
| Automações | `GET`, `POST /api/automacoes`; `GET`, `PUT`, `DELETE /api/automacoes/{id}`; `PATCH /api/automacoes/{id}/ativa` |
| Integração com o Instagram | `POST /api/instagram/conexoes` (inicia o OAuth), `POST /api/instagram/conexoes/confirmar` (conclui o OAuth), `GET /api/instagram/contas`, `DELETE /api/instagram/contas/{id}` (desconectar) |
| Histórico | `GET /api/historico` (paginado) |
| Webhooks | `GET` / `POST` no endpoint do webhook do Instagram (público, com assinatura verificada) |

Todas as rotas `/api`, exceto cadastro e login, exigem um token bearer. Os erros usam `application/problem+json`.

## Testes

O backend tem uma suíte de cerca de cinquenta classes de teste (em torno de quatrocentos casos), divididas por objetivo:

- **Testes de controller** com MockMvc e serviços simulados — roteamento, validação, códigos de status e uma suíte extensa de segurança cobrindo tokens válidos, expirados, forjados e malformados.
- **Testes unitários de serviços** — regras de automação, ciclo de vida do `state` do OAuth, correspondência de palavras-chave, transições de estado do envio e criptografia de tokens.
- **Testes de integração com um banco PostgreSQL real de testes** — repositórios, migrations, consultas de histórico, conclusão do OAuth e exclusão de dados, incluindo as cascatas do banco e o isolamento entre usuários.
- **Testes do cliente da Meta** — leitura das respostas, proteções de paginação e classificação de sucesso e falha das respostas privadas, tudo com HTTP simulado.
- **Testes do webhook** — verificação de assinatura, limites de corpo, isolamento por conta e processamento de ponta a ponta.
- **Testes do worker e do fluxo completo** — webhook, envio, Graph API (simulada) e estado final, incluindo envio desligado, chave de criptografia ausente, novas tentativas, resultados incertos e tokens inválidos.

A configuração de testes força um banco de testes dedicado e desliga o envio real, então a suíte não consegue alcançar dados de produção nem a Meta.

## Desafios técnicos

- **Comportamento "exatamente uma vez" sobre um canal "pelo menos uma vez".** Webhooks podem ser reenviados e chegar ao mesmo tempo; a correção depende de restrições únicas e de nunca reenviar envios incertos, não de tempo.
- **Modos de falha de uma API externa.** Distinguir "não enviado", "limite atingido", "recusado" e "desconhecido" define se uma nova tentativa é segura, e por isso os erros da Graph API são normalizados em falhas tipadas.
- **Verificação de assinatura.** Ela precisa rodar sobre os bytes exatos recebidos; ler o JSON primeiro e re-serializar quebraria a verificação.
- **OAuth com ativos de negócio.** O login gera um token de integração de negócio e as contas conectadas vêm dos ativos que o negócio atribuiu, o que define como as contas são descobertas e a quem pertencem.
- **Manter segredos fora da observabilidade.** Logs, respostas de erro e implementações de `toString` foram desenhados para que tokens, assinaturas e textos de comentários nunca apareçam.
- **Exclusão de dados como funcionalidade de primeira classe.** Remover uma conta, suas automações, comentários, envios e tokens em uma única transação depende das regras de cascata definidas no schema.

## Status do projeto

O Mavis é um MVP rodando em produção. O fluxo completo — conectar uma conta do Instagram, criar uma automação, receber um comentário real pelo webhook e entregar uma resposta privada — foi validado de ponta a ponta nesse ambiente.

Estado atual e limitações conhecidas:

- O app está passando pelo Meta App Review; até a aprovação, ele só pode ser usado com contas que tenham uma função no app da Meta.
- O envio automático é controlado por uma chave de implantação e fica desligado por padrão; o worker é global à implantação, e não por usuário.
- Os tokens de acesso da Meta não são renovados automaticamente; um token inválido marca a conta para reconexão.
- Ainda não há endpoint de health check nem cota por usuário.

---

<sub>O Mavis é um projeto independente e não tem vínculo com a Meta ou com o Instagram. Este repositório contém apenas documentação.</sub>
