# Atividade da Unidade I — Caso TechRemote Solutions e a Evolução da Internet

**Disciplina:** Desenvolvimento de Soluções Remotas · **Unidade I:** Fundamentos das Soluções Remotas
**Aluno:** Vitor Hugo Schuindt Almeida · Ciência da Computação — UNIC Beira Rio (Cuiabá/MT)
**Materiais-base:** apresentação *TechRemote Solutions — 30 colaboradores, 100% remota*; aula *Evolução da Internet: do conceito à Internet 4.0*; revisão da unidade.

> Revisão da unidade respondida e justificada: [`revisao-50-questoes.md`](revisao-50-questoes.md)

## Sumário

1. [Objetivo](#1-objetivo)
2. [O caso em resumo](#2-o-caso-em-resumo)
3. [Da ARPANET à Internet 4.0: por que a TechRemote só é possível hoje](#3-da-arpanet-à-internet-40-por-que-a-techremote-só-é-possível-hoje)
4. [Fundamentos das soluções remotas (tópico 1.1)](#4-fundamentos-das-soluções-remotas-tópico-11)
5. [Arquitetura da solução remota da TechRemote (tópico 1.2)](#5-arquitetura-da-solução-remota-da-techremote-tópico-12)
6. [Segurança em ambientes remotos e LGPD (tópico 1.3)](#6-segurança-em-ambientes-remotos-e-lgpd-tópico-13)
7. [Análise crítica: pontos fortes, lacunas e recomendações](#7-análise-crítica-pontos-fortes-lacunas-e-recomendações)
8. [Atividade em sala: Web 1.0, 2.0, 3.0 ou Internet 4.0](#8-atividade-em-sala-web-10-20-30-ou-internet-40)
9. [Conclusão](#9-conclusão)
10. [Referências](#10-referências)

---

## 1. Objetivo

Analisar o modelo da **TechRemote Solutions**, empresa de desenvolvimento de sistemas com 30 colaboradores trabalhando 100% de forma remota, e relacioná-lo aos conteúdos da Unidade I (fundamentos, arquitetura e segurança das soluções remotas) e à evolução da Internet estudada em aula. Ao final, o trabalho aponta lacunas do modelo e propõe melhorias.

## 2. O caso em resumo

A TechRemote desenvolve sistemas web, aplicativos móveis, APIs e integrações, dashboards, automação de processos, cloud/DevOps, suporte e consultoria. Toda a operação (atendimento, gestão, desenvolvimento, testes e implantação) é digital. O próprio caso define a empresa como **remote first**: os processos foram desenhados para funcionar sem depender de escritório físico.

| Área | Pessoas | Área | Pessoas |
|---|---:|---|---:|
| Diretoria | 2 | UX/UI | 2 |
| Gestão de Projetos | 2 | QA / Testes | 3 |
| Análise de Sistemas | 3 | DevOps / Infra | 2 |
| Back-end | 5 | Suporte | 1 |
| Front-end | 5 | Comercial | 1 |
| Mobile | 3 | Adm./Financeiro/RH | 1 |
| | | **Total** | **30** |

Principais práticas descritas no caso:

- **Gestão ágil (Scrum):** sprints de 1 a 2 semanas, backlog priorizado, daily de 15 minutos, planning, review e retrospectiva.
- **Engenharia:** Git, Pull Request com revisão por pares, testes automatizados e CI/CD até o deploy.
- **Infraestrutura em nuvem:** ambientes separados de desenvolvimento, homologação e produção; bancos relacionais (PostgreSQL, MySQL, SQL Server) e NoSQL/cache (MongoDB, Redis); backup e monitoramento centralizado.
- **Segurança:** MFA, VPN ou Zero Trust, criptografia em trânsito e em repouso, antivírus/EDR, backups automáticos, acesso por função (menor privilégio), logs e atualização de patches.
- **Pessoas e comunicação:** janela comum de disponibilidade (ex.: 9h–12h e 14h–17h), comunicação síncrona e assíncrona, regra de registrar decisões fora do chat, avaliação por resultados ("resultado ≠ tempo online").
- **Continuidade:** cenários de queda de Internet, indisponibilidade da nuvem, ataque cibernético, perda de equipamento e falha de banco, com resposta baseada em backup, redundância, segurança e plano de recuperação de desastres.

## 3. Da ARPANET à Internet 4.0: por que a TechRemote só é possível hoje

### 3.1 Internet ≠ Web — e a TechRemote depende das duas

A **Internet** é a infraestrutura: redes interligadas, roteadores, provedores, endereçamento IP e transporte de dados em pacotes. A **Web** é um serviço que roda sobre ela (HTTP/HTTPS, HTML, URLs, navegadores). Na TechRemote:

- a **Internet** transporta tudo: a chamada de vídeo da daily, o `git push`, o acesso ao banco de dados na nuvem, a chamada de API do cliente;
- a **Web** é a "interface" da empresa: chat, quadro de tarefas, wiki, sistema de chamados e revisão de código são aplicações web acessadas pelo navegador.

### 3.2 Cada geração deixou uma peça que a TechRemote usa

| Marco / geração | O que trouxe | Onde aparece na TechRemote |
|---|---|---|
| Comutação de pacotes (anos 1960) | Mensagens divididas em pacotes que podem seguir caminhos diferentes | Toda reunião, commit e acesso à nuvem viaja em pacotes. Perda de pacotes explica áudio picotado em reunião (tema que volta na Unidade V) |
| ARPANET (1969) | Primeira rede de pacotes ligando instituições distantes para compartilhar recursos | É a ideia original de um time distribuído usando recursos centralizados — hoje, na nuvem |
| E-mail (anos 1970) | Primeira grande aplicação de comunicação assíncrona | Continua sendo o canal assíncrono e formal da empresa |
| TCP/IP (01/01/1983) | "Linguagem comum" entre redes diferentes | O notebook do colaborador, em qualquer provedor, alcança servidores em outra rede ou país |
| DNS (anos 1980) | Nomes amigáveis no lugar de endereços IP | Ferramentas e APIs são acessadas por nome; o DNS também é usado em ataques de phishing e em filtros de proteção |
| WWW (1989–1991) | HTTP, HTML, URL, servidor e navegador | Quase todas as ferramentas de trabalho são aplicações web |
| **Web 1.0** — ler | Sites estáticos, usuário só consome | Site institucional e portfólio da empresa |
| **Web 2.0** — escrever | Colaboração, conteúdo do usuário, aplicações web, nuvem | O núcleo da operação: chat, vídeo, documentos colaborativos, wiki, quadro de tarefas, comentários em Pull Requests |
| **Web 3.0** — interpretar | Dados estruturados e com significado, integração, identidade digital | APIs e integrações vendidas aos clientes, identidade corporativa única (SSO), dashboards e análise de dados |
| **Internet/Web 4.0** — automatizar | IA + IoT + nuvem + edge + automação, sistemas que percebem contexto | CI/CD que testa e publica sozinho, monitoramento com alertas automáticos, Zero Trust que avalia o contexto de cada acesso, assistentes de IA no desenvolvimento e na automação de processos dos clientes |

A TechRemote é, portanto, uma empresa da fase "automatizar" (4.0) apoiada em camadas de todas as fases anteriores: sem TCP/IP não há conexão entre redes, sem a Web não há ferramentas acessíveis de qualquer lugar e sem a colaboração da Web 2.0 não haveria como 30 pessoas trabalharem como um só time.

### 3.3 Pergunta norteadora da aula

> *Como seria estudar, trabalhar, comprar, conversar ou administrar uma empresa atualmente sem Internet?*

Para a TechRemote, a resposta é direta: **a empresa não existiria nesse formato**. Sem Internet, os 30 profissionais precisariam estar no mesmo prédio para compartilhar código, ter servidores próprios no escritório, fazer reuniões presenciais e atender clientes por telefone ou visita. A contratação ficaria limitada à região da sede, que é justamente a vantagem que o caso destaca. Essa dependência total explica por que **contingência de conexão** aparece entre os riscos do caso: para uma empresa 100% remota, cair a Internet é parar a produção.

## 4. Fundamentos das soluções remotas (tópico 1.1)

### 4.1 Conceito de solução remota

Uma solução remota é o conjunto de **pessoas, processos e tecnologias** que permite executar o trabalho e entregar serviços sem depender da presença física no mesmo local, com acesso seguro a dados e sistemas pela rede. Na TechRemote, ela não é uma ferramenta isolada (um aplicativo de reunião, por exemplo): é o desenho completo da operação, do requisito ao suporte.

### 4.2 Trabalho presencial, remoto e híbrido

| Modelo | Característica | Situação na TechRemote |
|---|---|---|
| Presencial | Trabalho nas dependências da empresa; processos pensados para o escritório | Não se aplica |
| Remoto | Trabalho fora das dependências, com tecnologias de informação e comunicação | **Modelo adotado para os 30 colaboradores** |
| Híbrido | Alterna dias no escritório e remotos | Apenas encontros eventuais em sala de reunião (estrutura física mínima) |

Dois termos ajudam a explicar o caso. Uma empresa **remote friendly** é presencial e apenas tolera o remoto. Uma empresa **remote first**, como a TechRemote, desenha processos, ferramentas e rituais primeiro para quem está à distância.

No Brasil, a CLT (art. 75-B, com redação da Lei 14.442/2022) considera teletrabalho a prestação de serviços fora das dependências do empregador, de maneira preponderante ou não, com uso de tecnologias de informação e comunicação. O comparecimento habitual à empresa para atividades específicas não descaracteriza o regime, o que dá base legal também ao modelo híbrido.

### 4.3 Equipes virtuais e equipes distribuídas

- **Equipe distribuída** descreve a **geografia**: os membros estão em locais diferentes.
- **Equipe virtual** descreve o **meio**: a colaboração acontece principalmente por tecnologia.

A TechRemote tem os dois. O caso mostra um *squad* de 9 pessoas (gerente de projeto, analista, 2 back-end, 2 front-end, UX/UI, QA e DevOps) que pode estar em cidades diferentes e trabalhar como uma única equipe. Os desafios típicos são combinar horários (daí a janela comum de disponibilidade), manter a comunicação clara, criar confiança e evitar o isolamento, que o caso trata com rituais e integração.

### 4.4 Transformação digital e colaboração on-line

Transformação digital não é digitalizar papel: é **redesenhar processos** para que funcionem nativamente no meio digital. Dois exemplos do caso:

- **Do requisito à operação:** requisitos → análise → design → desenvolvimento → testes → homologação → implantação → suporte, tudo registrado em ferramentas.
- **Atendimento:** cliente → portal/e-mail → ticket → triagem → equipe técnica → solução → validação → encerramento, com SLA, histórico e base de conhecimento.

A colaboração on-line combina comunicação **síncrona** (reuniões, videoconferência, chamadas, chat urgente) e **assíncrona** (e-mail, tarefas, documentação, comentários, registro de decisões). A regra "registrar decisões importantes fora do chat efêmero" é o que transforma conversa em conhecimento da empresa.

### 4.5 Infraestrutura necessária ao trabalho remoto

| Camada | O que a TechRemote prevê | Por que é necessário |
|---|---|---|
| Estação de trabalho | Notebook corporativo, headset e webcam | Padroniza o ambiente e permite aplicar controles de segurança |
| Conectividade | Internet estável e plano de contingência | Sem conexão não há trabalho |
| Identidade | Identidade corporativa com MFA | Garante que cada acesso é de quem diz ser |
| Acesso seguro | VPN ou Zero Trust | Protege o caminho até os recursos da empresa |
| Nuvem | Aplicações, bancos, armazenamento, backup e monitoramento | Substitui o "servidor da sala de TI" |
| Ferramentas | Comunicação, projetos, documentos, código, design, monitoramento e atendimento | Sustentam o trabalho diário |
| Políticas | Proteção de dados e equipamentos, acordos de comunicação | Dão regras claras para pessoas distribuídas |

## 5. Arquitetura da solução remota da TechRemote (tópico 1.2)

### 5.1 Modelo cliente-servidor e aplicações web

O notebook de cada colaborador (navegador, cliente Git, IDE) é o **cliente**; os serviços na nuvem (repositórios, ferramentas SaaS, APIs, bancos de dados) são os **servidores**, e a comunicação acontece por requisição e resposta, normalmente via HTTPS. Os sistemas que a TechRemote entrega aos clientes seguem o mesmo modelo: front-end web ou app móvel (cliente) ↔ API no back-end (servidor) ↔ banco de dados.

### 5.2 Serviços em nuvem: SaaS, PaaS e IaaS

O caso não cita fornecedores. A tabela traz **exemplos ilustrativos** de como cada necessidade se encaixa nos modelos de serviço:

| Necessidade (slides 9, 13–15) | Exemplos de serviço | Modelo |
|---|---|---|
| Comunicação: chat, vídeo, e-mail | Microsoft Teams, Google Workspace, Slack, Zoom | SaaS |
| Projetos: backlog, tarefas, prazos | Jira, Trello, Azure Boards | SaaS |
| Documentos: wiki e arquivos | Confluence, Notion, SharePoint | SaaS |
| Código: Git e revisão | GitHub, GitLab, Bitbucket | SaaS |
| Integração e entrega contínua | GitHub Actions, GitLab CI | SaaS / PaaS |
| Hospedagem de aplicações e APIs | Azure App Service, AWS Elastic Beanstalk, Google App Engine | PaaS |
| Bancos de dados gerenciados | Amazon RDS, Azure Database, Cloud SQL, MongoDB Atlas | PaaS (DBaaS) |
| Servidores para necessidades específicas | Máquinas virtuais (EC2, Azure VM, Compute Engine) | IaaS |
| Monitoramento: logs e alertas | Grafana Cloud, Datadog, CloudWatch | SaaS |
| Atendimento: tickets e SLA | Jira Service Management, Zendesk | SaaS |

**Quem cuida do quê:** no **IaaS** a empresa administra sistema operacional, runtime, aplicação e dados; no **PaaS**, só a aplicação e os dados; no **SaaS**, apenas a configuração, os usuários e os dados. Para uma empresa de 30 pessoas com 2 profissionais de DevOps, priorizar SaaS e PaaS libera o time para o que gera receita: os sistemas dos clientes.

### 5.3 Virtualização, desktop remoto e ambientes de trabalho virtual

- **Virtualização:** os servidores em nuvem são máquinas virtuais, e containers (como Docker) garantem que desenvolvimento, homologação e produção rodem o mesmo ambiente.
- **Desktop remoto e VDI:** úteis quando um cliente exige que os dados não saiam do ambiente dele, em laboratórios de teste do QA ou para terceirizados. Os dados ficam no datacenter e o notebook recebe só a imagem da tela.
- **Ambientes de trabalho virtual:** ambientes de desenvolvimento na nuvem (ex.: *dev containers*) reduzem o tempo de integração de um novo desenvolvedor, que não precisa montar tudo na própria máquina.

### 5.4 Integração entre aplicações e serviços

A integração reduz trabalho manual e cria rastreabilidade:

- **SSO** (SAML/OpenID Connect): uma identidade com MFA dá acesso a todas as ferramentas;
- **APIs e webhooks:** um merge dispara o pipeline, um alerta do monitoramento abre um ticket, um ticket resolvido atualiza o cliente;
- **Pipeline:** commit → Pull Request → build e testes (CI) → merge → deploy (CD) → monitoramento.

### 5.5 Diagrama da arquitetura

```mermaid
flowchart LR
  subgraph COLAB["30 colaboradores remotos"]
    NB["Notebook corporativo<br/>EDR + disco criptografado"]
  end
  NB -->|"Internet (TLS)"| IDP["Identidade corporativa<br/>SSO + MFA"]
  IDP -->|"Zero Trust: usuário,<br/>dispositivo e contexto"| SAAS["SaaS de colaboração<br/>chat, vídeo, tarefas, wiki, tickets"]
  IDP --> GIT["Git + Pull Request"]
  GIT --> CI["CI/CD<br/>build → testes → deploy"]
  CI --> DEV["Desenvolvimento"]
  CI --> HML["Homologação"]
  CI --> PRD["Produção<br/>apps, APIs, bancos gerenciados"]
  PRD --> MON["Monitoramento<br/>logs e alertas"]
  PRD --> BKP["Backup automatizado"]
  MON -->|"alerta vira ticket"| SAAS
  CLI["Clientes"] -->|"portal / e-mail"| SAAS
  CLI -->|"uso dos sistemas"| PRD
```

## 6. Segurança em ambientes remotos e LGPD (tópico 1.3)

### 6.1 Autenticação e autorização

- **Autenticação** responde "quem é você?": senha mais um segundo fator.
- **Autorização** responde "o que você pode fazer?": permissões concedidas depois que a identidade foi confirmada.

Exemplo: um desenvolvedor se autentica com MFA e está autorizado a enviar código ao repositório, mas não a acessar dados financeiros nem a publicar em produção sem revisão.

### 6.2 Controle de acesso e menor privilégio

O caso diz que cada colaborador acessa apenas o que precisa. Uma matriz de acesso por função (RBAC) para a TechRemote ficaria assim:

| Recurso | Diretoria | Gestão de Projetos | Engenharia (Análise, Dev, Mobile, UX) | QA | DevOps | Suporte | Comercial / Adm. / Fin. / RH |
|---|---|---|---|---|---|---|---|
| Repositórios de código | Leitura | Leitura | Escrita via Pull Request | Leitura | Escrita | — | — |
| Infraestrutura de produção | — | — | — | — | Administração com aprovação e registro | Leitura de logs | — |
| Dados de clientes em produção | — | — | Somente dados mascarados | Massa de teste anonimizada | Acesso emergencial registrado | Somente o necessário ao chamado | — |
| Sistema de chamados | Leitura | Escrita | Escrita | Escrita | Escrita | Escrita | Leitura (comercial) |
| Financeiro e RH | Leitura | — | — | — | — | — | Escrita (Adm./Fin./RH) |

Boas práticas complementares: contas individuais (nunca compartilhadas), revisão trimestral de acessos, conta administrativa separada da conta do dia a dia e acesso à produção apenas pelo tempo necessário (*just-in-time*).

### 6.3 Autenticação multifator (MFA)

O MFA combina fatores de categorias diferentes: algo que a pessoa **sabe** (senha), algo que ela **tem** (aplicativo autenticador, chave de segurança) e algo que ela **é** (biometria). Para administradores, o ideal são métodos resistentes a phishing, como chaves FIDO2 e *passkeys*. Nos aplicativos autenticadores, a confirmação por número reduz o risco de alguém aprovar uma notificação por engano.

### 6.4 VPN ou Zero Trust

| Aspecto | VPN tradicional | Zero Trust (ZTNA) |
|---|---|---|
| Premissa | Quem está "dentro" da rede é confiável | Nunca confiar, sempre verificar |
| O que é liberado | A rede ou um segmento inteiro | Cada aplicação, individualmente |
| O que é avaliado | A credencial no momento da conexão | Identidade, MFA, estado do dispositivo, local e risco, a cada acesso |
| Credencial roubada | Permite movimentação lateral pela rede | O dano fica limitado à aplicação liberada |
| Experiência | Todo o tráfego passa pelo túnel e pode degradar o vídeo | Acesso direto às ferramentas, por aplicação |
| Uso na TechRemote | Ambientes de clientes que exigem VPN | Padrão para ferramentas internas e ambientes em nuvem |

### 6.5 Criptografia

- **Em trânsito:** HTTPS/TLS em todas as ferramentas, Git por SSH ou HTTPS, túneis de VPN ou ZTNA.
- **Em repouso:** disco do notebook criptografado (BitLocker ou FileVault), criptografia nativa dos bancos gerenciados e backups criptografados.
- **Segredos:** chaves de API e senhas de banco ficam em cofre de segredos, nunca no repositório.

### 6.6 Backup e continuidade do negócio

- **Regra 3-2-1:** 3 cópias dos dados, em 2 meios ou serviços diferentes, sendo 1 fora do ambiente principal (de preferência imutável, para resistir a ransomware).
- **RPO e RTO:** definir quanto dado a empresa aceita perder (RPO) e em quanto tempo o serviço precisa voltar (RTO).
- **Teste de restauração:** backup só tem valor se a restauração funcionar; testar periodicamente e guardar evidência.

| Cenário do caso | Resposta proposta |
|---|---|
| Queda da Internet do colaborador | Chip 4G/5G de contingência ou coworking; tarefas assíncronas continuam |
| Indisponibilidade da nuvem | Aplicações em mais de uma zona de disponibilidade e roteiro de recuperação |
| Ataque cibernético | EDR, MFA, backup imutável e plano de resposta a incidentes |
| Perda ou roubo de notebook | Disco criptografado e apagamento remoto pelo gerenciamento de dispositivos |
| Falha de banco de dados | Réplicas e recuperação para um ponto no tempo (*point-in-time recovery*) |

### 6.7 Segurança de dispositivos

EDR ativo, atualizações automáticas, gerenciamento de dispositivos (inventário, políticas, apagamento remoto), bloqueio de tela, firewall local, usuário sem privilégio de administrador e regras claras para uso de equipamentos pessoais.

### 6.8 Políticas de acesso remoto

Wi-Fi público somente com túnel/ZTNA ativo, proibição de compartilhar credenciais, uso exclusivo de equipamentos corporativos para dados de clientes, comunicação imediata de incidentes e desligamento (*offboarding*) com revogação de acessos no mesmo dia.

### 6.9 Privacidade, proteção de dados e LGPD

A TechRemote trata dados pessoais em dois papéis:

- **Controladora:** dados dos próprios colaboradores e dos contatos dos clientes;
- **Operadora:** dados dos usuários finais dos sistemas que desenvolve e mantém. Nesse caso, ela trata dados em nome do cliente, que é o controlador.

Medidas alinhadas à LGPD (Lei 13.709/2018):

- seguir os princípios do art. 6º, em especial finalidade, necessidade (minimização), segurança e prevenção;
- indicar um **encarregado** (art. 41) e manter o **registro das operações de tratamento** (art. 37);
- prever cláusulas de proteção de dados nos contratos com clientes e fornecedores;
- nunca usar dados reais de produção em desenvolvimento ou homologação: mascarar ou anonimizar;
- ter um procedimento de incidentes. Quando houver risco ou dano relevante, o controlador comunica a ANPD e os titulares em até **3 dias úteis** (Resolução CD/ANPD nº 15/2024). Quando a TechRemote for operadora, deve avisar o cliente controlador imediatamente, conforme o contrato.

## 7. Análise crítica: pontos fortes, lacunas e recomendações

### 7.1 Pontos fortes

| Ponto forte | Por que importa |
|---|---|
| Modelo remote first assumido desde a origem | Ninguém fica em desvantagem por não estar no escritório |
| MFA + Zero Trust + EDR | Cobre os ataques mais comuns em equipes remotas (roubo de credencial e malware) |
| Git + Pull Request + CI/CD | Qualidade e rastreabilidade sem depender de supervisão presencial |
| Menor privilégio | Limita o estrago de uma conta comprometida |
| Registro de decisões fora do chat | Conhecimento não se perde quando alguém sai |
| Avaliação por resultados | Evita a cultura de "câmera ligada" e foca em entrega |
| Cenários de continuidade mapeados | A empresa sabe o que pode pará-la |

### 7.2 Lacunas e recomendações

| # | Lacuna observada no caso | Risco | Recomendação |
|---|---|---|---|
| 1 | LGPD aparece só como "políticas de proteção de dados", sem governança | Multas, danos à reputação e quebra de contrato com clientes | Nomear encarregado, mapear dados, definir o papel de operadora nos contratos |
| 2 | Existe plano de recuperação de desastres, mas não plano de resposta a incidentes de segurança | Demora para conter o ataque e para avisar clientes e ANPD | Criar um roteiro com papéis, prazos e contatos e simulá-lo a cada semestre |
| 3 | Acessibilidade não aparece, nem para colaboradores nem nos produtos | Exclusão de pessoas com deficiência e descumprimento do art. 63 da Lei 13.146/2015 nos sites desenvolvidos | Incluir WCAG 2.2 nível AA nos critérios de pronto das entregas e nas ferramentas internas |
| 4 | Plano de contingência de Internet é genérico | Suporte e DevOps de plantão ficam sem conexão | Chip 4G/5G corporativo para funções críticas |
| 5 | Entrada e saída de colaboradores à distância não estão descritas | Acessos esquecidos após desligamentos | Provisionamento automático pela identidade, checklist de devolução de equipamento e revogação no mesmo dia |
| 6 | Saúde e ergonomia aparecem só como "respeito a pausas" | Adoecimento e passivo trabalhista | Formalizar direito à desconexão e instruções de ergonomia (a CLT, art. 75-E, exige instrução expressa e ostensiva) |
| 7 | DevOps tem acesso amplo à produção | Erro ou conta comprometida com grande impacto | Acesso privilegiado sob demanda, com aprovação e registro |
| 8 | "Backups automatizados" sem menção a testes | Descobrir na hora da crise que o backup não restaura | Teste trimestral de restauração, com evidência |
| 9 | Não há política de uso de IA generativa | Código e dados de clientes colados em ferramentas não aprovadas | Política de IA com ferramentas homologadas e proteção de dados corporativos |
| 10 | Nuvem aparece nos custos, sem governança de gastos | Conta de nuvem crescendo sem controle | Orçamentos, alertas e etiquetas de custo por projeto (FinOps) |

## 8. Atividade em sala: Web 1.0, 2.0, 3.0 ou Internet 4.0

| Situação | Classificação | Justificativa |
|---|---|---|
| A. Site institucional apenas informativo | **Web 1.0** | Só leitura: a empresa publica e o visitante consome, sem interagir |
| B. Rede social com publicações dos usuários | **Web 2.0** | O usuário passa a produzir conteúdo e a interagir; a participação é o centro |
| C. Sistema que usa dados semanticamente relacionados | **Web 3.0** | Os dados têm estrutura e significado, então as máquinas conseguem interpretá-los e relacioná-los |
| D. Fábrica com sensores e IA ajustando máquinas | **Internet 4.0** | IoT + IA + automação em tempo real, agindo no mundo físico |
| E. Residência inteligente com automação por sensores | **Internet 4.0** | O ambiente percebe o contexto pelos sensores e age sozinho |

**Aplicando à TechRemote:** o site institucional é Web 1.0; chat, wiki e revisão de código são Web 2.0; APIs, integrações e identidade única são Web 3.0; CI/CD, monitoramento com alertas automáticos e IA no desenvolvimento são Internet 4.0.

## 9. Conclusão

A TechRemote mostra que uma empresa remota não é uma empresa sem escritório, e sim uma organização projetada para operar pela rede. Isso só é possível porque cada etapa da evolução da Internet deixou uma camada: pacotes e TCP/IP para conectar, a Web para acessar ferramentas de qualquer lugar, a Web 2.0 para colaborar, a Web 3.0 para integrar dados e sistemas, e a Internet 4.0 para automatizar. O modelo é sólido em engenharia, segurança de acesso e gestão por resultados. Para ficar completo, precisa formalizar a governança de dados (LGPD), a resposta a incidentes, a acessibilidade e o cuidado com as pessoas — temas que voltam nas próximas unidades e no Projeto Integrador.

## 10. Referências

- BERNERS-LEE, Tim; FISCHETTI, Mark. *Weaving the Web*. San Francisco: HarperCollins, 1999.
- BRASIL. Lei nº 13.146, de 6 de julho de 2015. Lei Brasileira de Inclusão da Pessoa com Deficiência. Brasília, 2015.
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, 2018.
- BRASIL. Lei nº 14.442, de 2 de setembro de 2022. Altera a CLT para dispor sobre o teletrabalho. Brasília, 2022.
- AUTORIDADE NACIONAL DE PROTEÇÃO DE DADOS (ANPD). Resolução CD/ANPD nº 15, de 24 de abril de 2024. Regulamento de Comunicação de Incidente de Segurança. Brasília, 2024.
- CASTELLS, Manuel. *A Galáxia da Internet*. Rio de Janeiro: Zahar, 2003.
- KUROSE, James F.; ROSS, Keith W. *Redes de Computadores e a Internet*. 8. ed. Porto Alegre: Bookman, 2021.
- LEINER, Barry M. et al. *A Brief History of the Internet*. Internet Society, 1997.
- MELL, Peter; GRANCE, Timothy. *The NIST Definition of Cloud Computing* (SP 800-145). Gaithersburg: NIST, 2011.
- NIST. *SP 800-46 Rev. 2: Guide to Enterprise Telework, Remote Access, and BYOD Security*. Gaithersburg: NIST, 2016.
- ROSE, Scott et al. *Zero Trust Architecture* (SP 800-207). Gaithersburg: NIST, 2020.
- TANENBAUM, Andrew S.; WETHERALL, David J. *Redes de Computadores*. 5. ed. São Paulo: Pearson, 2011.
- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*. 2023.
- Materiais da disciplina: *TechRemote Solutions — 30 colaboradores, 100% remota*; *Evolução da Internet: do conceito à Internet 4.0*; *Revisão — Desenvolvimento de Soluções Remotas*.
