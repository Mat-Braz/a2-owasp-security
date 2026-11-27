# Relatório Técnico — Tema 10: OWASP API Security Top 10 e Análise de Segurança com OWASP ZAP

> **Disciplina:** Tópicos Especiais em Sistemas para Internet III (2026-2)  
> **Instituição:** Fatec Jales — Prof. James Campos  
> **Avaliação:** A2 — Seminários Técnicos e Estudo de Caso  
> **Tema:** 10. OWASP API Security Top 10 (Segurança)  
> **Contexto de Aplicação:** SocialConnect API  
> **Integrantes do Grupo:** `[Nome 1 (RA)]`, `[Nome 2 (RA)]`, `[Nome 3 (RA)]`, `[Nome 4 (RA)]`  
> **Data:** Novembro de 2026  

---

## Sumário

1. [Introdução e Conexão com a SocialConnect](#1-introdução-e-conexão-com-a-socialconnect)
2. [Fundamentos de Segurança em APIs REST](#2-fundamentos-de-segurança-em-apis-rest)
3. [OWASP API Security Top 10 (Edição 2023)](#3-owasp-api-security-top-10-edição-2023)
4. [Injeção em APIs: Por Que Investigar Separadamente?](#4-injeção-em-apis-por-que-investigar-separadamente)
5. [Síntese de Mitigações Aplicáveis à SocialConnect](#5-síntese-de-mitigações-aplicáveis-à-socialconnect)
6. [Ferramenta de Análise Dinâmica (DAST): OWASP ZAP](#6-ferramenta-de-análise-dinâmica-dast-owasp-zap)
7. [Base Metodológica para Verificação e Classificação de Achados](#7-base-metodológica-para-verificação-e-classificação-de-achados)
8. [Impacto Social, Ética e Conformidade (LGPD)](#8-impacto-social-ética-e-conformidade-lgpd)
9. [Trade-offs e Conexões para o Debate Técnico (Jigsaw)](#9-trade-offs-e-conexões-para-o-debate-técnico-jigsaw)
10. [Conclusão](#10-conclusão)
11. [Referências Oficiais](#11-referências-oficiais)

---

## 1. Introdução e Conexão com a SocialConnect

APIs REST formam a base da comunicação entre clientes (aplicações web, mobile e integrações) e serviços de backend. Diferentemente de sistemas tradicionais renderizados integralmente no servidor, APIs expõem diretamente contratos de dados, identificadores de recursos e operações de negócio via HTTP/JSON — o que facilita a evolução do software, mas também amplia a superfície de ataque quando controles de segurança no servidor são insuficientes [1].

No contexto da **SocialConnect API** — aplicação voltada ao impacto social e à gestão de **beneficiários** —, proteger a API contra ataques comuns é um requisito tanto técnico quanto ético. Registros de beneficiários concentram dados pessoais e socioeconômicos (como identificação civil, endereço, contato e informações de elegibilidade ou atendimento), frequentemente referentes a pessoas em situação de vulnerabilidade. Uma falha de autorização, exposição excessiva de campos ou má configuração pode comprometer a privacidade dos titulares, permitir alterações indevidas de cadastros e gerar não conformidade com a **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)** [16].

Este relatório adota a **edição 2023 do OWASP API Security Top 10** [1] como referencial principal, complementada pelo estudo específico de **Injeção** [12] e pela análise do papel e das limitações do **OWASP ZAP** como ferramenta de testes dinâmicos de segurança [13, 14, 15]. Os cenários apresentados para a SocialConnect têm caráter conceitual e orientativo, servindo como base geral de investigação e mitigação para a API.

---

## 2. Fundamentos de Segurança em APIs REST

Uma investigação consistente de segurança em APIs exige diferenciar três pilares que se complementam, mas **não se substituem**:

| Conceito | Pergunta que Responde | Papel na API | O Que NÃO Substitui |
| :--- | :--- | :--- | :--- |
| **Autenticação (AuthN)** | *Quem está fazendo a requisição?* | Confirmar a identidade do solicitante (por exemplo, via sessão ou token assinado e válido). | Não determina quais registros ou operações essa identidade pode acessar. |
| **Autorização (AuthZ)** | *Esta identidade pode realizar esta ação sobre este objeto e estes campos?* | Controlar permissões no servidor em nível de função, objeto e propriedade. | Não substitui a validação de formato, tipo e limites dos dados enviados. |
| **Validação de Entrada** | *Os dados recebidos estão no formato e nos limites esperados?* | Rejeitar tipos inválidos, campos fora de domínio, tamanhos excessivos e estruturas malformadas. | Não impede que um usuário autenticado envie um identificador sintaticamente válido pertencente a outro escopo. |

### Enforcement Obrigatório no Backend

Mesmo quando o front-end restringe visualmente botões, rotas ou campos de formulário e valida entradas no navegador, **essas medidas têm finalidade de usabilidade, não de segurança**. Qualquer cliente HTTP externo pode invocar os endpoints diretamente, ignorando a interface gráfica. Por isso, a API deve aplicar no servidor:

* **Negação por padrão (*Deny by Default*):** acesso negado a menos que uma regra explícita autorize a operação.
* **Verificação em três níveis:** autorização em nível de **função** (quem pode chamar a operação), de **objeto** (quais instâncias podem ser acessadas) e de **propriedade** (quais campos podem ser lidos ou alterados).
* **Defesa em profundidade:** combinar autenticação sólida, autorização granular, validação rigorosa, limites de consumo e configurações seguras de infraestrutura.

---

## 3. OWASP API Security Top 10 (Edição 2023)

A edição 2023 do OWASP API Security Top 10 organiza os dez riscos mais críticos específicos de APIs [1]. A seguir, cada categoria é apresentada com seu mecanismo, impacto potencial na SocialConnect e medidas recomendadas de mitigação.

### API1:2023 — Broken Object Level Authorization (BOLA)

* **O que é:** Ocorre quando a API recebe o identificador de um recurso (na URL, parâmetro de consulta ou corpo JSON) e permite consultar, alterar ou excluir o objeto sem verificar se o solicitante tem permissão sobre aquela instância específica [2]. É a vulnerabilidade mais frequente e severa em APIs.
* **Impacto potencial na SocialConnect:** Um usuário autenticado com escopo restrito altera o identificador de um registro de beneficiário e consegue visualizar ou modificar dados de um beneficiário fora da sua alçada.
* **Como mitigar:**
  * Validar propriedade, vínculo organizacional ou regra de visibilidade no servidor em **toda** operação que manipule um recurso por identificador.
  * Centralizar o mecanismo de autorização para evitar omissões em novos endpoints.
  * Identificadores não sequenciais (como UUIDs) dificultam a enumeração trivial, **mas não substituem a verificação de autorização**, pois podem ser expostos em logs, links ou listagens [2].

### API2:2023 — Broken Authentication

* **O que é:** Abrange falhas na implementação de login, recuperação de conta, gerenciamento de sessão ou validação de tokens, permitindo que um atacante assuma a identidade de outro usuário [3].
* **Impacto potencial na SocialConnect:** Tentativas automatizadas de força bruta contra contas de operadores/administradores, aceitação de tokens expirados ou com assinatura inválida, ou vazamento de credenciais por sessões sem revogação adequada.
* **Como mitigar:**
  * Utilizar mecanismos e bibliotecas de autenticação consolidados, evitando implementações criptográficas próprias.
  * Aplicar proteção contra tentativas repetidas (*rate limiting*, bloqueio progressivo) em login e recuperação de senha, com armazenamento seguro de senhas (hash forte com sal).
  * Quando houver JWT, validar obrigatoriamente assinatura criptográfica, algoritmo esperado, expiração (`exp`) e demais declarações exigidas pelo sistema, além de prever renovação e revogação seguras.

### API3:2023 — Broken Object Property Level Authorization (BOPLA)

* **O que é:** Na edição 2023, o OWASP unificou dois riscos anteriores — *Excessive Data Exposure* (exposição excessiva de dados na saída) e *Mass Assignment* (atribuição em massa na entrada) — sob o conceito de autorização em nível de propriedade [4]. Ter acesso a um objeto não implica autorização para ler ou editar todos os seus campos.
* **Impacto potencial na SocialConnect:**
  * *Na saída:* endpoints de listagem ou detalhe retornam todos os atributos internos do beneficiário (inclusive dados sensíveis ou metadados internos), confiando que o front-end ocultará o excesso.
  * *Na entrada:* uma atualização aceita campos privilegiados enviados pelo cliente (como status de aprovação, perfil de acesso ou identificadores internos) e os persiste diretamente na entidade.
* **Como mitigar:**
  * Nunca vincular diretamente entidades de persistência às requisições ou respostas HTTP.
  * Definir contratos explícitos de entrada e saída (DTOs específicos por operação e perfil), selecionando apenas os campos autorizados e rejeitando ou ignorando propriedades não permitidas.

### API4:2023 — Unrestricted Resource Consumption

* **O que é:** Falha ao limitar o volume de recursos computacionais ou financeiros consumidos por requisições (CPU, memória, armazenamento, largura de banda ou serviços pagos de terceiros), abrindo margem para negação de serviço (DoS) ou aumento abrupto de custos [5].
* **Impacto potencial na SocialConnect:** Listagens de beneficiários sem paginação ou sem teto máximo de registros por página, uploads sem limite de tamanho, consultas pesadas sem timeout ou rajadas ilimitadas de requisições.
* **Como mitigar:**
  * Impor paginação obrigatória com limite máximo definido no servidor.
  * Configurar limites de tamanho de payload e upload, *timeouts* de requisição/consulta, quotas e *rate limiting* adequado ao contexto (por usuário autenticado, chave ou IP).

### API5:2023 — Broken Function Level Authorization (BFLA)

* **O que é:** Ocorre quando um usuário comum consegue invocar funcionalidades administrativas ou privilegiadas por ausência ou inconsistência na verificação de papéis/permissões no servidor [6].
* **Impacto potencial na SocialConnect:** Um operador comum executa diretamente uma operação restrita à administração — como exclusão definitiva de beneficiários, exportação integral da base ou gestão de usuários — apenas chamando o endpoint diretamente.
* **Como mitigar:**
  * Aplicar verificação centralizada de papéis e permissões no backend com negação por padrão, cobrindo tanto a rota quanto o método HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
  * Jamais depender apenas da ocultação de menus ou botões na interface do usuário.

### API6:2023 — Unrestricted Access to Sensitive Business Flows

* **O que é:** Mesmo sem esgotar CPU ou memória (diferença central em relação à API4), a automação em massa de um fluxo legítimo de negócio pode gerar fraude, spam ou degradação operacional [7].
* **Impacto potencial na SocialConnect:** Criação automatizada de cadastros fictícios de beneficiários, envio repetitivo de solicitações de benefícios ou ocupação artificial de filas e agendamentos.
* **Como mitigar:**
  * Identificar fluxos críticos de negócio e aplicar quotas por ação, regras de unicidade e idempotência, trilhas de auditoria e detecção de comportamento anômalo coerentes com o domínio.

### API7:2023 — Server Side Request Forgery (SSRF)

* **O que é:** Surge quando o servidor realiza requisições a uma URL fornecida ou influenciada pelo usuário sem restrição adequada, permitindo atingir recursos internos da rede, serviços locais ou metadados de infraestrutura em nuvem [8].
* **Impacto potencial na SocialConnect:** Qualquer funcionalidade que busque arquivos, imagens ou webhooks a partir de endereços externos informados pelo usuário sem validação estrita de destino.
* **Como mitigar:**
  * Evitar aceitar URLs arbitrárias do cliente; quando necessário, restringir via lista de permissões (*allowlist*) de domínios, protocolos (`https`) e portas.
  * Bloquear acesso a endereços de redes privadas, loopback e metadados de nuvem, controlar redirecionamentos e restringir o tráfego de saída (*egress*).

### API8:2023 — Security Misconfiguration

* **O que é:** Configurações inseguras na aplicação, no servidor, em containers, cabeçalhos HTTP, TLS, CORS ou tratamento de exceções que aumentam a exposição ou revelam detalhes internos da arquitetura [9].
* **Impacto potencial na SocialConnect:** Modo de debug ativo em produção, retorno de *stack traces* em respostas de erro, documentação interativa ou endpoints administrativos expostos publicamente sem proteção, ausência de cabeçalhos de segurança ou política de CORS excessivamente permissiva.
* **Como mitigar:**
  * Separar rigorosamente configurações de desenvolvimento e produção, desabilitando recursos de depuração e mensagens técnicas detalhadas em erros.
  * Manter dependências atualizadas, exigir TLS em produção, aplicar cabeçalhos defensivos (como `X-Content-Type-Options: nosniff` e controle adequado de cache) e restringir CORS apenas às origens confiáveis — lembrando que **CORS regula o acesso via navegador e não substitui autenticação nem protege contra clientes externos** [9].

### API9:2023 — Improper Inventory Management

* **O que é:** Descontrole sobre versões antigas, ambientes de teste expostos, endpoints esquecidos ou documentação divergente das rotas reais em execução [10].
* **Impacto potencial na SocialConnect:** Permanência de endpoints de teste, rotas legadas ou versões antigas da API sem as políticas atuais de autenticação e validação, escapando de revisões e auditorias.
* **Como mitigar:**
  * Manter inventário atualizado de hosts, ambientes, versões, endpoints e responsáveis.
  * Confrontar periodicamente as rotas realmente expostas com a especificação OpenAPI e desativar versões ou rotas obsoletas.

### API10:2023 — Unsafe Consumption of APIs

* **O que é:** Tendência de confiar cegamente em respostas de APIs de terceiros, aplicando menos validação e tratamento de falhas do que em entradas diretas de usuários [11].
* **Impacto potencial na SocialConnect:** Integrações externas (como consulta de CEP, validação cadastral ou serviços de notificação) que retornem dados inesperados, payloads excessivos ou fiquem indisponíveis, propagando falhas ou dados inválidos para o banco da SocialConnect.
* **Como mitigar:**
  * Tratar toda resposta externa como entrada não confiável: validar esquema, tipos e limites antes de processar ou persistir.
  * Utilizar TLS, definir *timeouts* e tratamento resiliente de indisponibilidade, sem repassar dados externos diretamente para consultas ou comandos.

---

## 4. Injeção em APIs: Por Que Investigar Separadamente?

Na edição **2019** do OWASP API Security Top 10, **Injection** era uma categoria própria (**API8:2019**). Na edição **2023**, deixou de figurar como item independente para dar espaço a riscos estruturais mais específicos do ecossistema de APIs (como BOPLA, fluxos de negócio sensíveis e SSRF), permanecendo indiretamente associada a práticas de validação e ao consumo inseguro de APIs (API10) [1, 12].

**Entretanto, a ausência como item isolado não elimina o risco.** Sempre que dados não confiáveis provenientes de parâmetros de busca, filtros, cabeçalhos ou campos JSON são concatenados na construção de instruções para um interpretador, o atacante pode alterar a semântica do comando executado [12]:

* **SQL Injection / JPQL-HQL Injection:** mesmo quando se utiliza um ORM, o risco persiste em consultas nativas, filtros dinâmicos construídos por concatenação de strings ou parâmetros de ordenação repassados sem controle à consulta.
* **NoSQL Injection e Command Injection:** manipulação de operadores de filtro em bancos orientados a documentos ou interpolação de entradas em chamadas de sistema operacional.
* **XSS Armazenado (impacto no consumidor):** embora a API retorne JSON, textos maliciosos persistidos em campos cadastrais podem executar scripts caso o cliente web os renderize sem a codificação adequada ao contexto de saída (HTML, PDF ou planilhas).

### Mitigação de Injeção

* Empregar exclusivamente **consultas parametrizadas** (*Prepared Statements* ou parâmetros nomeados) e APIs seguras de consulta.
* Revisar qualquer consulta nativa ou dinâmica mesmo ao usar ORM.
* Validar tipos, formatos e tamanhos na entrada, usando **listas de permissão (*allowlists*)** para nomes dinâmicos de campos e operadores (como parâmetros de ordenação).
* Garantir `Content-Type` correto nas respostas da API e codificação contextual de saída nas camadas de apresentação e exportação [12].

---

## 5. Síntese de Mitigações Aplicáveis à SocialConnect

O quadro abaixo resume os controles arquiteturais gerais que fortalecem a SocialConnect API contra os principais riscos investigados, de forma independente de detalhes específicos de implementação:

| Grupo de Risco | Controle Principal no Servidor | Boa Prática Complementar |
| :--- | :--- | :--- |
| **API1 (BOLA) e API5 (BFLA)** | Autorização obrigatória no backend por papel (função) e por vínculo/escopo (objeto). | Negação por padrão; testes automatizados com múltiplos perfis. |
| **API2 (Auth)** | Autenticação consolidada, validação completa de tokens/sessões e proteção contra força bruta. | Expiração curta de tokens de acesso, revogação e mensagens de erro genéricas no login. |
| **API3 (BOPLA)** | Contratos explícitos (DTOs separados para entrada e saída por perfil/caso de uso). | Minimização e mascaramento de dados sensíveis (ex.: CPF em listagens). |
| **API4 (Recursos) e API6 (Negócio)** | Paginação com teto máximo, limites de payload/upload, *timeouts* e *rate limiting*. | Quotas por ação sensível, idempotência e unicidade de chaves de negócio. |
| **API7 (SSRF) e API10 (Consumo)** | *Allowlist* de destinos externos, bloqueio de redes internas e validação estrita de respostas de terceiros. | TLS obrigatório, *timeouts* de integração e tratamento seguro de falhas externas. |
| **API8 (Config) e API9 (Inventário)** | Hardening de produção, tratamento padronizado de erros sem detalhes internos e CORS restrito. | Inventário contínuo de rotas confrontado com a documentação OpenAPI; remoção de rotas obsoletas. |
| **Injeção** | Consultas parametrizadas e *allowlist* para filtros e ordenação dinâmica. | Validação estrita na borda da API e codificação contextual na saída. |

---

## 6. Ferramenta de Análise Dinâmica (DAST): OWASP ZAP

O **OWASP ZAP (Zed Attack Proxy)** é uma ferramenta open source de **DAST (*Dynamic Application Security Testing*)** voltada à análise de aplicações web e APIs em tempo de execução. Ele atua interceptando e enviando requisições HTTP reais para observar o comportamento da aplicação sob a perspectiva de um cliente externo [13, 14].

### Principais Recursos para Segurança de APIs

1. **Análise Passiva (*Passive Scan*):** inspeciona requisições e respostas que trafegam pela ferramenta **sem alterar o conteúdo nem enviar payloads de ataque** [13]. É indicada para identificar rapidamente ausência de cabeçalhos de segurança, políticas de CORS permissivas, cookies inseguros e vazamento de informações técnicas em mensagens de erro.
2. **Análise Ativa (*Active Scan*):** envia requisições modificadas com payloads de teste para sondar vulnerabilidades como injeções, travessia de diretórios e falhas de tratamento de entrada [14]. Por poder criar, alterar ou corromper dados, **deve ser executada exclusivamente em ambiente local ou de testes autorizado**, utilizando dados fictícios.
3. **Suporte a OpenAPI (*OpenAPI Support*):** como APIs REST normalmente não possuem links HTML navegáveis para descoberta tradicional (*crawling*), o complemento OpenAPI permite importar a definição da API, mapear suas operações e direcionar as análises passiva e ativa para endpoints que não seriam descobertos apenas pela navegação na interface [15].

### Alcance e Limitações do ZAP

Conforme destaca a própria documentação do ZAP [14], **um alerta automatizado é uma hipótese a validar, e a ausência de alertas não comprova que a API está segura**:

| Categoria de Risco | Capacidade de Detecção Automatizada pelo ZAP | Papel dos Testes Manuais |
| :--- | :--- | :--- |
| **API8 (Configuração, headers, CORS, erros)** | **Alta** — fortemente coberta pela análise passiva. | Validar diferenças entre perfis de ambiente e exposição de endpoints internos. |
| **Injeção (SQLi, XSS, entradas malformadas)** | **Média a Alta** — testada por payloads conhecidos na análise ativa. | Investigar consultas dinâmicas, filtros complexos e contextos específicos de saída. |
| **API2 (Autenticação)** | **Baixa a Média** — pode sinalizar rotas abertas ou cabeçalhos fracos. | Verificar expiração, assinatura de tokens, força bruta e recuperação de senha. |
| **API1 (BOLA), API3 (BOPLA), API5 (BFLA)** | **Muito Baixa** — scanners não conhecem as regras de propriedade e perfis do negócio. | **Essencial:** repetir operações alternando contas/perfis para conferir autorização real. |
| **API4 (Recursos), API6 (Negócio), API9 (Inventário)** | **Baixa** — não infere regras de negócio nem descobre rotas fora da especificação. | Testar paginação, limites de uso e comparar rotas reais com a documentação. |

---

## 7. Base Metodológica para Verificação e Classificação de Achados

Como referência geral para qualquer avaliação de segurança aplicada a APIs REST — combinando análise dinâmica (OWASP ZAP) e testes manuais de lógica —, recomenda-se seguir uma abordagem estruturada em cinco etapas:

1. **Preparação segura:** utilizar exclusivamente uma instância local ou de homologação autorizada, populada com **dados fictícios** e contas representativas dos diferentes níveis de permissão (por exemplo, contas comuns distintas e conta administrativa, quando aplicável).
2. **Mapeamento da superfície:** levantar endpoints, métodos HTTP, autenticação exigida, perfis autorizados e dados sensíveis trafegados, verificando consistência com a documentação OpenAPI.
3. **Análise automatizada controlada:** executar primeiro a análise passiva (observação sem impacto) e, em seguida, a análise ativa estritamente limitada ao escopo de testes.
4. **Verificação manual de autorização:** testar deliberadamente regras de negócio que scanners não inferem — repetindo operações entre contas diferentes para validar BOLA, BOPLA e BFLA.
5. **Triagem, correção e reteste:** validar cada hipótese levantada, propor ou aplicar a correção no backend e repetir o cenário para comprovar a mitigação.

### Matriz Geral de Verificações Observáveis

A matriz abaixo traduz os riscos em verificações objetivas. Em todos os cenários, deve-se conferir não apenas o código de status HTTP, mas também o conteúdo da resposta e o efeito real sobre o estado persistido:

| Verificação | Cenário Geral de Teste | Evidência Esperada (Comportamento Seguro) |
| :--- | :--- | :--- |
| **Objeto privado (API1)** | Uma conta tenta consultar, alterar ou excluir um objeto pertencente a outro escopo/usuário. | Acesso negado pelo servidor, sem retorno de conteúdo privado nem alteração de estado. |
| **Sessão e credenciais (API2)** | Invocar rota protegida sem credencial, com token inválido ou expirado. | Operação recusada com exigência de autenticação válida. |
| **Campos protegidos (API3)** | Enviar propriedade não editável em uma atualização e inspecionar campos retornados em consultas. | Propriedade protegida não é modificada; resposta expõe apenas campos permitidos ao perfil. |
| **Limites de uso (API4 / API6)** | Enviar valores extremos de paginação, payloads grandes ou ações repetidas em alta frequência. | Limites aplicados de forma previsível, evitando processamento irrestrito ou abuso do fluxo. |
| **Função restrita (API5)** | Conta de perfil comum tenta acionar uma operação reservada à administração. | Operação negada no backend independentemente da interface, sem alteração de dados. |
| **Configuração e erros (API8)** | Observar cabeçalhos HTTP, política CORS e respostas a requisições malformadas. | Cabeçalhos defensivos presentes, CORS restrito e erros controlados sem vazamento técnico. |
| **Entradas e integrações (Injeção / API10)** | Submeter caracteres especiais/payloads em filtros e simular respostas inesperadas de serviços externos. | Entradas tratadas estritamente como dados; falhas externas respondidas de modo controlado. |

### Diretrizes para Registro e Triagem de Resultados

Para manter rigor técnico na documentação de qualquer auditoria, todo item observado deve distinguir claramente:

* **Alerta automatizado:** sinalização inicial emitida pela ferramenta (hipótese).
* **Achado confirmado:** vulnerabilidade verificada com evidência reproduzível e impacto real.
* **Falso positivo:** alerta disparado por heurística que não representa risco efetivo no contexto (por exemplo, um retorno `200 OK` não configura BOLA se o recurso for intencionalmente público).
* **Teste inconclusivo / fora de escopo:** cenário que não pôde ser validado pelas condições do ambiente analisado.

Ao documentar um achado confirmado, recomenda-se registrar: ambiente e versão analisados, endpoint e método, perfil utilizado, pré-condições, comportamento esperado versus observado, impacto e severidade contextual, categoria OWASP correspondente, correção proposta e evidência de reteste — **sempre ocultando credenciais, tokens e eventuais dados pessoais** das amostras e capturas.

---

## 8. Impacto Social, Ética e Conformidade (LGPD)

Na SocialConnect, a segurança da API ultrapassa a dimensão puramente técnica e se conecta diretamente à responsabilidade social e jurídica do sistema:

* **Proteção de dados pessoais e sensíveis (LGPD):** a Lei nº 13.709/2018 [16] estabelece princípios como **finalidade**, **necessidade** (limitação ao mínimo necessário) e **segurança** (medidas técnicas e administrativas aptas a proteger os dados contra acessos não autorizados). Mitigar **API1 (BOLA)**, **API3 (BOPLA)** e **API5 (BFLA)** é a tradução técnica direta desses princípios.
* **Redução de danos a públicos vulneráveis:** o vazamento ou a manipulação indevida de dados de beneficiários pode resultar em fraudes, exposição indevida ou interrupção de assistência social.
* **Conduta ética em testes de segurança:** análises ativas devem ser conduzidas exclusivamente em ambientes autorizados, com massas de dados sintéticas/fictícias, preservando confidencialidade nas evidências e adotando comunicação responsável sobre vulnerabilidades identificadas.

---

## 9. Trade-offs e Conexões para o Debate Técnico (Jigsaw)

No desenvolvimento real de APIs, decisões de segurança envolvem compromissos arquiteturais relevantes para discussão técnica:

### Principais Trade-offs

* **Automação DAST (OWASP ZAP) vs. Revisão Humana:** ferramentas automatizadas oferecem cobertura rápida para configurações inseguras e padrões conhecidos de entrada, inclusive em pipelines contínuos, mas produzem falsos positivos e são cegas a regras de autorização de domínio. A estratégia mais eficaz combina DAST com testes de integração de autorização e revisão de código.
* **Contratos Explícitos (DTOs) vs. Velocidade Inicial de Desenvolvimento:** separar modelos de entrada, saída e persistência aumenta o número de estruturas no código, mas previne *Mass Assignment*, evita vazamentos acidentais quando novos campos entram no banco e reduz o acoplamento entre API e camada de dados.
* **Limites Rigorosos (*Rate Limiting* e Validações) vs. Experiência do Usuário:** limites excessivamente restritivos podem prejudicar usuários legítimos operando atrás de uma mesma rede institucional; já limites ausentes expõem o serviço a indisponibilidade e abuso. O equilíbrio exige calibragem alinhada ao perfil real de uso.
* **Documentação Aberta vs. Exposição da Superfície:** especificações OpenAPI facilitam a integração do front-end e potencializam auditorias (inclusive no ZAP), porém deixar documentação interativa acessível sem restrições em ambientes produtivos facilita o reconhecimento da API por atacantes.

### Conexões com Outros Temas da Disciplina

* **Swagger / OpenAPI:** apoia diretamente o combate à **API9 (Inventário)** e alimenta a importação de endpoints no **OWASP ZAP**, exigindo cuidado de exposição sob **API8**.
* **OAuth2 e JWT:** fornece a base técnica para mitigar **API2 (Autenticação Quebrada)** e sustentar verificações de identidade para **API1** e **API5**.
* **Validação de Schemas no Cliente (Zod/Yup/Joi):** melhora a experiência de preenchimento e reduz requisições inválidas, mas precisa trabalhar em conjunto com validação e autorização no servidor.
* **Testes de Integração Automatizados (Testcontainers):** complementam o OWASP ZAP ao permitir testar de forma contínua e reproduzível regras de autorização (BOLA, BOPLA e BFLA) diretamente contra o banco real de testes.

---

## 10. Conclusão

A investigação do **OWASP API Security Top 10 (2023)**, aliada ao tratamento dedicado de **Injeção** e ao estudo do **OWASP ZAP**, demonstra que garantir a segurança de uma API como a **SocialConnect** exige mais do que autenticar usuários ou restringir a interface gráfica. A proteção efetiva nasce no backend, por meio de autorização rigorosa em nível de função, objeto e propriedade, validação consistente de entradas e respostas externas, limites claros de consumo de recursos e configurações seguras de ambiente.

Ferramentas de análise dinâmica como o **OWASP ZAP** desempenham papel estratégico na detecção de más configurações, cabeçalhos ausentes, vazamento de erros e vetores clássicos de entrada, especialmente quando apoiadas por especificações OpenAPI. Contudo, a segurança da lógica de negócio — onde residem vulnerabilidades críticas como BOLA, BOPLA e BFLA — depende indispensavelmente de verificações manuais planejadas e testes orientados a perfis distintos. Combinar esses pilares assegura não apenas robustez técnica à SocialConnect API, mas também respeito ético e conformidade legal na proteção dos dados dos seus beneficiários.

---

## 11. Referências Oficiais

* **[1]** OWASP Foundation. *OWASP API Security Top 10 — 2023*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0x11-t10/>
* **[2]** OWASP Foundation. *API1:2023 — Broken Object Level Authorization*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/>
* **[3]** OWASP Foundation. *API2:2023 — Broken Authentication*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa2-broken-authentication/>
* **[4]** OWASP Foundation. *API3:2023 — Broken Object Property Level Authorization*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization/>
* **[5]** OWASP Foundation. *API4:2023 — Unrestricted Resource Consumption*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa4-unrestricted-resource-consumption/>
* **[6]** OWASP Foundation. *API5:2023 — Broken Function Level Authorization*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa5-broken-function-level-authorization/>
* **[7]** OWASP Foundation. *API6:2023 — Unrestricted Access to Sensitive Business Flows*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/>
* **[8]** OWASP Foundation. *API7:2023 — Server Side Request Forgery*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery/>
* **[9]** OWASP Foundation. *API8:2023 — Security Misconfiguration*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa8-security-misconfiguration/>
* **[10]** OWASP Foundation. *API9:2023 — Improper Inventory Management*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xa9-improper-inventory-management/>
* **[11]** OWASP Foundation. *API10:2023 — Unsafe Consumption of APIs*. Disponível em: <https://api-security.owasp.org/editions/2023/en/0xaa-unsafe-consumption-of-apis/>
* **[12]** OWASP Foundation. *Injection Prevention Cheat Sheet*. Disponível em: <https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html>
* **[13]** ZAP Project. *ZAP Documentation — Passive Scan*. Disponível em: <https://www.zaproxy.org/docs/desktop/start/features/pscan/>
* **[14]** ZAP Project. *ZAP Documentation — Active Scan*. Disponível em: <https://www.zaproxy.org/docs/desktop/start/features/ascan/>
* **[15]** ZAP Project. *ZAP Documentation — OpenAPI Support Add-on*. Disponível em: <https://www.zaproxy.org/docs/desktop/addons/openapi-support/>
* **[16]** BRASIL. *Lei nº 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais (LGPD)*. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm>
