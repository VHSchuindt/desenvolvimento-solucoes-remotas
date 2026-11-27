# Projeto Integrador — Estrutura de trabalho remoto e híbrido para a Cooperativa Sol Pantaneiro

**Disciplina:** Desenvolvimento de Soluções Remotas · **Unidades IV, V e VI**
**Aluno:** Vitor Hugo Schuindt Almeida · Ciência da Computação — UNIC Beira Rio (Cuiabá/MT)

> **Organização fictícia.** A Cooperativa Sol Pantaneiro, seus números e sua história foram criados para este trabalho. Preços de mercado, leis e normas citados são reais e foram consultados em novembro de 2026 (fontes na seção 20).

**Entregáveis:** este documento · [diagrama da solução](diagrama/) · [apresentação (PPTX e PDF)](apresentacao/) · [50 questões respondidas](questoes/50-questoes-respondidas.md)

## Sumário

1. [Resumo executivo](#1-resumo-executivo)
2. [A organização](#2-a-organização)
3. [Levantamento de necessidades](#3-levantamento-de-necessidades)
4. [Usuários e perfis de acesso](#4-usuários-e-perfis-de-acesso)
5. [Modelo de trabalho proposto](#5-modelo-de-trabalho-proposto)
6. [Infraestrutura](#6-infraestrutura)
7. [Ferramentas](#7-ferramentas)
8. [Políticas](#8-políticas)
9. [Usabilidade](#9-usabilidade)
10. [Acessibilidade](#10-acessibilidade)
11. [Arquitetura de rede](#11-arquitetura-de-rede)
12. [Segurança da informação e LGPD](#12-segurança-da-informação-e-lgpd)
13. [Diagrama da solução](#13-diagrama-da-solução)
14. [Custos e viabilidade](#14-custos-e-viabilidade)
15. [Riscos](#15-riscos)
16. [Indicadores](#16-indicadores)
17. [Plano de implantação](#17-plano-de-implantação)
18. [Apresentação](#18-apresentação)
19. [Conclusão](#19-conclusão)
20. [Referências](#20-referências)

---

## 1. Resumo executivo

A Sol Pantaneiro é uma cooperativa de geração distribuída de energia solar com sede em Cuiabá, 42 colaboradores e cerca de 4.000 cooperados. Hoje tudo funciona de forma presencial e improvisada: atendimento pelo WhatsApp pessoal dos atendentes, arquivos em servidor local e pen drives, e-mail sem MFA, senhas compartilhadas e um único link de Internet.

A proposta implanta um **modelo híbrido com nuvem em primeiro lugar e identidade como perímetro (Zero Trust)**:

- **76% das funções** (32 de 42 pessoas) passam a trabalhar de forma remota ou híbrida; a equipe de campo ganha ferramentas móveis;
- **Microsoft 365 Business Premium** concentra identidade com MFA, gestão de dispositivos, antivírus EDR, e-mail, Teams e arquivos, e venceu a matriz de decisão com 91,5% da pontuação;
- o atendimento ao cooperado migra para uma **plataforma omnichannel com a API oficial do WhatsApp**, com filas, SLA e histórico;
- o ERP que fica na sede passa a ser acessado de fora por **ZTNA** (Cloudflare Zero Trust), sem abrir portas no firewall;
- a sede ganha **segundo link, firewall com SD-WAN e rede segmentada em VLANs**, e encolhe de 380 m² para 180 m², com posições compartilhadas.

**Custos:** investimento inicial de **R$ 323.620,00** e custo recorrente de **R$ 14.742,22/mês** (R$ 351,01 por colaborador). Considerando a troca de desktops que já era obrigatória e a filial que deixa de ser aberta, o investimento se paga em cerca de **30 meses** e o custo total em 36 meses fica **R$ 40.860,08 menor** que o da situação atual. Os maiores ganhos, porém, não são financeiros: segurança dos dados dos cooperados (LGPD), continuidade da operação e possibilidade de contratar fora de Cuiabá.

## 2. A organização

| Item | Situação |
|---|---|
| Nome | Cooperativa Sol Pantaneiro (fictícia) |
| Atividade | Geração distribuída compartilhada (Lei 14.300/2022): a cooperativa opera usinas solares e distribui os créditos de energia aos cooperados, que pagam uma mensalidade com desconto em relação à tarifa |
| Sede | Escritório de 380 m² em Cuiabá/MT, com 42 estações fixas |
| Usinas | 4 usinas de minigeração solar no interior de Mato Grosso, monitoradas pelos portais dos fabricantes dos inversores |
| Cooperados | ~4.000 pessoas físicas e pequenas empresas; ~1.500 atendimentos por mês |
| Equipe | 42 colaboradores (quadro abaixo) |
| Sistemas | ERP instalado em servidor na sede; rateio dos créditos feito em planilhas Excel; e-mail em hospedagem compartilhada |

| Área | Pessoas | Área | Pessoas |
|---|---:|---|---:|
| Diretoria | 3 | Regulatório e rateio de créditos | 4 |
| Administrativo e financeiro | 6 | Operação e manutenção (O&M) de usinas — campo | 6 |
| Atendimento ao cooperado | 8 | Centro de monitoramento das usinas | 3 |
| Comercial interno | 4 | Tecnologia da informação | 2 |
| Comercial externo | 4 | RH e departamento pessoal | 2 |
| | | **Total** | **42** |

**Situação atual (problemas):**

1. **Atendimento no WhatsApp pessoal** dos atendentes: sem histórico, sem SLA, e com CPF, contas de energia e dados bancários de cooperados guardados em celulares particulares.
2. **Arquivos espalhados** entre servidor local, pen drives e contas pessoais de nuvem; backup semanal em HD externo, nunca testado.
3. **ERP acessível só dentro da sede**; o rateio mensal depende de planilhas trocadas por e-mail.
4. **E-mail sem MFA e senhas compartilhadas** nos portais da distribuidora e dos fabricantes. Em 2026, a cooperativa recebeu um e-mail falso pedindo troca dos dados bancários de um fornecedor; o pagamento só não saiu porque o financeiro ligou para confirmar.
5. **Um único link de Internet**: uma queda de dois dias parou a operação inteira.
6. **Equipe de campo no papel**: ordens de serviço em formulário impresso e fotos enviadas por WhatsApp.
7. **28 dos 42 desktops têm 7 anos**, rodam Windows 10 (suporte encerrado pela Microsoft em 14/10/2025) e não atendem aos requisitos do Windows 11: a troca já é obrigatória.
8. **Crescimento travado**: a diretoria planejava abrir em 2027 um escritório comercial em Rondonópolis (R$ 8.500/mês) e não consegue contratar analistas fora de Cuiabá.

## 3. Levantamento de necessidades

### 3.1 Como o levantamento foi feito

| Técnica | Com quem | Resultado |
|---|---|---|
| Entrevistas semiestruturadas | Diretoria e 7 coordenadores | Objetivos, restrições e dores de cada área |
| Questionário on-line | 38 dos 42 colaboradores | 74% preferem modelo híbrido ou remoto; deslocamento médio de 50 min/dia; 61% já falam com cooperados pelo WhatsApp pessoal |
| Observação do trabalho | Atendimento, rateio e O&M | Mapa dos processos e dos gargalos |
| Inventário de TI | Equipamentos, sistemas, contas e links | Base para custos e para o plano de migração |
| Análise documental | Contratos, rotinas de LGPD, normas internas | Lacunas legais e de segurança |

*(Dados do questionário são fictícios, como o restante do cenário.)*

### 3.2 Objetivos

| # | Objetivo | Meta |
|---|---|---|
| O1 | Adotar trabalho remoto ou híbrido onde a função permitir | ≥ 70% das funções em até 6 meses |
| O2 | Centralizar o atendimento ao cooperado em canal oficial | 100% dos atendimentos registrados, com SLA |
| O3 | Proteger os dados dos cooperados | 100% dos usuários com MFA; 0 dados de cooperados em aparelhos pessoais |
| O4 | Garantir continuidade | Link redundante na sede; backup testado a cada trimestre |
| O5 | Reduzir o custo de espaço físico e crescer sem filial | Sede de 380 m² para 180 m² |
| O6 | Digitalizar a operação de campo | 100% das ordens de serviço no aplicativo |

### 3.3 Requisitos

| ID | Requisito | Tipo | Prioridade |
|---|---|---|---|
| R01 | Acessar e-mail, arquivos e sistemas de qualquer lugar, com MFA | Funcional | Essencial |
| R02 | Atender cooperados por WhatsApp oficial e telefone, com filas, SLA e histórico | Funcional | Essencial |
| R03 | Arquivos com versionamento, permissões por área e retenção | Funcional | Essencial |
| R04 | Comunicação interna síncrona e assíncrona, com registro de decisões | Funcional | Essencial |
| R05 | Acessar o ERP de fora da sede sem expor o servidor à Internet | Funcional | Essencial |
| R06 | Ordens de serviço no celular, funcionando sem sinal e sincronizando depois | Funcional | Importante |
| R07 | Painéis de indicadores de atendimento, usinas e projeto | Funcional | Desejável |
| R08 | Disponibilidade ≥ 99,5% no horário comercial para atendimento e colaboração | Não funcional | Essencial |
| R09 | RPO ≤ 24 h e RTO ≤ 4 h para atendimento e ERP | Não funcional | Essencial |
| R10 | Conformidade com a LGPD e com a CLT (teletrabalho) | Não funcional | Essencial |
| R11 | Ferramentas internas com SUS ≥ 70 e portal com WCAG 2.2 nível AA | Não funcional | Essencial |
| R12 | Funcionar em conexões lentas (4G no campo) | Não funcional | Importante |

**Fora do escopo:** substituir o ERP (fica para uma fase 2, em 12 a 18 meses) e mexer nos sistemas de controle das usinas, que só são consultados pelos portais dos fabricantes.

## 4. Usuários e perfis de acesso

| Perfil | Qtd. | Modalidade | Principais tarefas | Sistemas | Dispositivo | Condições de acesso | Dados pessoais |
|---|---:|---|---|---|---|---|---|
| Diretoria | 3 | Híbrido (3 dias na sede) | Decisões, aprovações de pagamento, relação com parceiros | M365, ERP (consulta), Power BI | Notebook | MFA resistente a phishing; alvo preferencial de golpes | Agregados |
| Administrativo e financeiro | 6 | Híbrido (2 dias) | Contas a pagar e receber, cobrança, conciliação | ERP, Excel, banco | Notebook + monitor | ERP via ZTNA; pagamentos exigem dupla aprovação | Sim (bancários) |
| Atendimento | 8 | Remoto, escala 8h–18h | Responder cooperados, 2ª via, cadastro, reclamações | Plataforma omnichannel, ERP, Teams | Notebook + headset + chip 4G | Só em notebook gerenciado; sem download de listas | Sim (CPF, UC, contato) |
| Comercial interno | 4 | Remoto | Prospecção por telefone e WhatsApp, propostas | Plataforma omnichannel, M365 | Notebook + headset | Acesso só aos próprios leads | Sim (prospects) |
| Comercial externo | 4 | Campo | Visitas a empresas e eventos | M365 no celular e notebook | Notebook + smartphone | 4G; dados só em apps protegidos | Sim (prospects) |
| Regulatório e rateio | 4 | Remoto | Lista de rateio dos créditos, portal da distribuidora, ANEEL | ERP, Excel, portais | Notebook + monitor | Credenciais de portais no cofre de senhas | Sim (UC, consumo) |
| O&M — campo | 6 | Campo | Manutenção preventiva e corretiva nas usinas | App de ordens de serviço, Teams | Smartphone (F3) | 4G instável nas usinas: app precisa funcionar offline | Não |
| Centro de monitoramento | 3 | Remoto, escala com plantão | Acompanhar geração, abrir chamados de campo | Portais dos fabricantes, Power BI, Teams | Notebook + monitor + chip 4G | Plantão exige contingência de conexão | Não |
| TI | 2 | Híbrido (rodízio na sede) | Suporte, administração da nuvem e da rede | Consoles M365, firewall, Jira SM | Notebook | Conta administrativa separada; acesso privilegiado registrado | Sim (administração) |
| RH e DP | 2 | Híbrido (2 dias) | Folha, admissões, aditivos de teletrabalho | ERP (folha), M365 | Notebook | Pasta restrita com rótulo "Confidencial" | Sim (colaboradores) |

**Personas que orientam as decisões de usabilidade e acessibilidade:**

- **Ana, 28 anos, atendente remota, baixa visão.** Usa ampliação de tela e leitor de tela (NVDA). Precisa de atalhos de teclado e bom contraste na plataforma de atendimento.
- **Seu Joaquim, 52 anos, técnico de O&M.** Pouca familiaridade com aplicativos e sinal fraco nas usinas. Precisa de botões grandes, poucas telas e modo offline.
- **Marina, 34 anos, analista de rateio em Rondonópolis.** Contratada fora de Cuiabá graças ao remoto. Trabalha com planilhas grandes e precisa do ERP.
- **Carlos, 47 anos, diretor financeiro.** Aprova pagamentos e é o alvo mais provável de golpes de e-mail.

## 5. Modelo de trabalho proposto

| Modalidade | Funções | Pessoas | Presença na sede |
|---|---|---:|---|
| Remoto integral | Atendimento, comercial interno, regulatório e rateio, monitoramento | 19 | 1 encontro presencial por mês (integração) |
| Híbrido | Diretoria, administrativo e financeiro, TI, RH e DP | 13 | 2 a 3 dias por semana, com agenda por área |
| Campo | O&M e comercial externo | 10 | Base na sede para materiais e reuniões |

**Resultado:** 32 de 42 pessoas (76%) em regime remoto ou híbrido, acima da meta O1.

**Sede reduzida (180 m²):** 14 posições compartilhadas reservadas pelo Teams/Outlook, aproveitando os 14 desktops mais novos; 1 sala de reunião com kit de videoconferência; 1 sala de treinamento e arquivo físico; almoxarifado de O&M.

## 6. Infraestrutura

### 6.1 Kit do colaborador

| Item | Quem recebe | Especificação |
|---|---|---|
| Notebook corporativo | 36 (remotos, híbridos e comercial externo) | i5 ou equivalente, 16 GB, SSD 512 GB, Windows 11 Pro, TPM 2.0, webcam HD; entregue já configurado em casa pelo Windows Autopilot |
| Headset USB com cancelamento de ruído | 36 | Para atendimento, vendas e reuniões |
| Monitor 24" | 13 (financeiro, regulatório, monitoramento) | Ergonomia para planilhas e painéis |
| Smartphone corporativo | 10 (O&M e comercial externo) | Android Enterprise, gerenciado pelo Intune, capa reforçada |
| Chip 4G/5G de contingência | 13 (atendimento, monitoramento, TI) | Roteamento pelo celular quando a internet de casa cair |
| Ajuda de custo mensal | 32 | R$ 100 (remoto integral) ou R$ 50 (híbrido) para internet e energia |

**Requisito mínimo de internet em casa:** 50 Mbps de download e 10 Mbps de upload, com cabo ou Wi-Fi 5 GHz perto da estação de trabalho.

### 6.2 Sede

- **Dois links de operadoras diferentes:** fibra principal mais um segundo link, com failover automático por SD-WAN no firewall.
- **Firewall NGFW** com IPS, filtro web, VPN de contingência e QoS.
- **Switch gerenciável PoE e 2 pontos de acesso Wi-Fi 6**, com VLANs separando estações, voz, servidores, visitantes e equipamentos do prédio (seção 11).
- **Servidor do ERP** mantido na fase 1, com conector Zero Trust de saída e backup local em NAS mais cópia imutável em nuvem.
- **Nobreak** para firewall, switch e servidor.

### 6.3 Nuvem

Microsoft 365 (Teams, Exchange, SharePoint, OneDrive, Planner, Power Apps, Intune, Defender, Purview), plataforma de atendimento omnichannel (SaaS), PABX em nuvem, Cloudflare Zero Trust, Power BI, Jira Service Management e os portais IoT dos fabricantes dos inversores.

## 7. Ferramentas

### 7.1 Escolha da suíte principal

Critérios da Unidade II (seção 2.4), com peso de 1 a 5 conforme a importância para a cooperativa, e nota de 1 a 5 para cada alternativa:

| Critério | Peso | Microsoft 365 Business Premium | Google Workspace Business Plus | Ferramentas avulsas (situação atual) |
|---|---:|:---:|:---:|:---:|
| Custo | 3 | 3 | 3 | 5 |
| Segurança | 5 | 5 | 4 | 1 |
| Facilidade de uso | 4 | 4 | 5 | 4 |
| Integração | 4 | 5 | 4 | 1 |
| Escalabilidade | 3 | 4 | 4 | 2 |
| Disponibilidade | 4 | 4 | 4 | 2 |
| Recursos colaborativos | 4 | 5 | 5 | 2 |
| Compatibilidade | 5 | 5 | 3 | 3 |
| Controle de acesso | 5 | 5 | 4 | 1 |
| Relatórios e indicadores | 3 | 5 | 3 | 1 |
| **Total (máximo 200)** | | **183 (91,5%)** | **157 (78,5%)** | **85 (42,5%)** |

**Por que o Microsoft 365 venceu:** o Business Premium já inclui o que a cooperativa mais precisa em segurança, como identidade com Acesso Condicional (Entra ID P1), gestão de dispositivos (Intune) e EDR (Defender para Empresas), sem comprar ferramentas à parte. Também é compatível com as planilhas de rateio em Excel com macros e as exportações do ERP. O Google Workspace é mais simples de usar, mas exigiria EDR separado e reescrever planilhas. As ferramentas avulsas são baratas, mas não atendem LGPD nem continuidade.

### 7.2 Ferramentas escolhidas

| Necessidade | Ferramenta | Por quê | Alternativa considerada |
|---|---|---|---|
| Identidade, SSO e MFA | Microsoft Entra ID P1 (no Business Premium) | Uma identidade para tudo; Acesso Condicional por usuário, dispositivo, local e risco | Google Identity |
| Gestão de dispositivos | Microsoft Intune + Windows Autopilot | Notebook chega configurado em casa; criptografia, atualizações e apagamento remoto | — |
| Antivírus / EDR | Microsoft Defender para Empresas | Detecção e resposta incluídas na licença | Antivírus tradicional atual |
| E-mail e agenda | Exchange Online | Antiphishing, MFA e reserva de salas e posições | Hospedagem atual |
| Comunicação interna | Microsoft Teams | Chat, canais por área, reuniões com legendas e transcrição | Slack + Zoom |
| Arquivos | SharePoint (por área) e OneDrive (pessoal) | Versionamento, permissões, retenção e rótulos de sensibilidade | Servidor de arquivos local |
| Tarefas das áreas | Microsoft Planner | Incluído; quadros Kanban por área | Trello |
| Chamados internos de TI | Jira Service Management (Free, até 3 agentes) | SLA e base de conhecimento sem custo para 2 analistas | Planilha |
| Atendimento ao cooperado | Plataforma omnichannel brasileira com API oficial do WhatsApp | Filas, SLA, histórico, chatbot de triagem, perfis de acesso e integração com o ERP por API | WhatsApp Business no celular |
| Telefonia | PABX em nuvem (VoIP/SIP) com softphone | Um número para a cooperativa e ramais em casa | Linha fixa na sede |
| Ordens de serviço de campo | Power Apps + listas do SharePoint (incluídos no M365) | App simples, com fotos e modo offline | Formulário em papel |
| Acesso ao ERP de fora | Cloudflare Zero Trust (Free até 50 usuários) | Acesso por aplicação, com SSO, MFA e checagem do dispositivo; nenhuma porta aberta | VPN no firewall (mantida só como contingência) |
| Credenciais compartilhadas (portais) | Bitwarden Teams | Cofre com compartilhamento por grupo e trilha de auditoria | Planilha de senhas (situação atual) |
| Indicadores | Power BI Pro (5 licenças) | Painéis de atendimento, usinas e projeto | Planilhas |
| Backup | Microsoft 365 Backup + cópia imutável do ERP em nuvem | Restauração rápida em caso de exclusão ou ransomware | HD externo |
| Conscientização | Curso *Segurança da Informação para Todos* (Escola Virtual.Gov) + simulações de phishing com GoPhish | Gratuitos | — |

## 8. Políticas

As políticas abaixo seriam publicadas no SharePoint e aceitas por cada colaborador no primeiro acesso.

### 8.1 Política de teletrabalho e trabalho híbrido

1. **Formalização:** o regime remoto ou híbrido consta em contrato ou aditivo individual (CLT, art. 75-C). Ir à sede para atividades específicas não descaracteriza o regime (art. 75-B, §1º).
2. **Jornada e comunicação:** o trabalho é por jornada, com horários e meios de comunicação definidos em acordo individual, assegurados os repousos legais (art. 75-B, §9º). Há uma janela comum de colaboração das 9h às 11h30 e das 14h às 16h30.
3. **Direito à desconexão:** fora da jornada ninguém é obrigado a responder; o uso de ferramentas nesse período não é tempo à disposição nem sobreaviso, salvo previsão em acordo (art. 75-B, §5º). Escalas de plantão (monitoramento e TI) são formalizadas à parte.
4. **Equipamentos e despesas:** a cooperativa fornece notebook, headset e, quando previsto, monitor e chip, em comodato. A ajuda de custo é definida em contrato escrito e não integra a remuneração (art. 75-D).
5. **Saúde e ergonomia:** o colaborador recebe orientação expressa e ostensiva sobre ergonomia e prevenção de doenças e assina termo de responsabilidade (art. 75-E).
6. **Prioridade:** pessoas com deficiência e com filhos de até 4 anos têm prioridade nas vagas remotas (art. 75-F).
7. **Local:** trabalho no território nacional; mudar de cidade exige comunicação prévia ao RH, e o retorno ao presencial nesse caso segue o art. 75-C, §3º.

### 8.2 Política de comunicação

| Situação | Canal | Tempo de resposta |
|---|---|---|
| Incidente crítico (sistema fora, suspeita de ataque) | Chamada no Teams + canal *#incidentes* | Até 15 minutos |
| Dúvida operacional do dia | Chat do Teams | Até 2 horas úteis |
| Assunto formal ou com público externo | E-mail | Até 1 dia útil |
| Pedido de trabalho entre áreas | Tarefa no Planner; chamado no Jira SM para TI | Triagem em até 1 dia útil |
| Cooperado | Plataforma de atendimento (WhatsApp oficial ou telefone) | 1ª resposta em até 15 minutos no horário comercial |

**Reuniões:** pauta enviada antes; 30 minutos como padrão; câmera opcional; gravação e transcrição só com aviso aos participantes; daily de 15 minutos nas áreas operacionais, reunião semanal de coordenação e reunião geral mensal.
**Registro de decisões:** toda decisão que muda processo, prazo ou custo é registrada em até 24 horas na lista *Registro de Decisões* do SharePoint (o quê, quem decidiu, por quê, data). Decisão só no chat não vale.
**Cooperados:** só são atendidos por canais oficiais. WhatsApp pessoal para falar com cooperado é proibido.

### 8.3 Política de segurança da informação e acesso remoto

- MFA obrigatório para todos; métodos resistentes a phishing para administradores e diretoria.
- Dados de cooperados só em dispositivos gerenciados e em conformidade. Celular pessoal (BYOD) acessa apenas Teams e Outlook, dentro de aplicativos protegidos, sem copiar nem baixar arquivos.
- Wi-Fi público somente com o cliente Zero Trust ativo; bloqueio de tela após 5 minutos; disco criptografado (BitLocker); atualizações automáticas.
- Classificação da informação: **Pública**, **Interna**, **Confidencial** e **Restrita (dados pessoais)**, com rótulos de sensibilidade e prevenção de perda de dados (DLP) para CPF e dados bancários.
- Senhas de portais externos só no cofre corporativo; conta individual sempre que o portal permitir.
- Pagamentos e mudança de dados bancários exigem dupla aprovação e confirmação por telefone em número já cadastrado.
- Incidente ou suspeita é comunicado à TI em até 1 hora.
- Revisão de acessos a cada trimestre; no desligamento, acessos revogados e dispositivo bloqueado em até 1 hora.

### 8.4 Política de privacidade e proteção de dados (LGPD)

Encarregado nomeado e divulgado no site; inventário de dados e registro das operações de tratamento (LGPD, art. 37); tratamento apenas dos dados necessários à finalidade; prazos de retenção por tipo de dado; canal para os titulares exercerem seus direitos (art. 18); contratos com fornecedores (operadores) com cláusulas de proteção de dados; incidentes com risco ou dano relevante comunicados à ANPD e aos titulares em até 3 dias úteis (Resolução CD/ANPD nº 15/2024).

### 8.5 Política de backup e continuidade

Regra 3-2-1 (três cópias, em dois meios diferentes, uma fora da sede e imutável); RPO de 24 horas e RTO de 4 horas para atendimento e ERP; teste de restauração a cada trimestre, com evidência; plano de contingência por cenário (seção 15).

### 8.6 Uso aceitável e de inteligência artificial

Ferramentas e recursos corporativos são para uso profissional. Para IA generativa, só ferramentas aprovadas, como o Copilot Chat com proteção de dados corporativos do Microsoft 365. É proibido colar dados de cooperados, contratos ou senhas em ferramentas de IA não aprovadas.

## 9. Usabilidade

### 9.1 Princípios aplicados às ferramentas

| Princípio | Plataforma de atendimento | App de ordens de serviço (campo) | Intranet e arquivos |
|---|---|---|---|
| Visibilidade do estado do sistema | Tempo de espera e SLA visíveis em cada conversa | Indicador "enviado / aguardando sinal" em cada OS | Status de sincronização do OneDrive |
| Consistência e padronização | Respostas rápidas e etiquetas padronizadas | Mesmo fluxo para toda OS: abrir → fotos → checklist → enviar | Mesma estrutura de pastas em todas as áreas |
| Feedback | Confirmação ao enviar 2ª via | "OS registrada" com número de protocolo | — |
| Prevenção de erros | Confirmação antes de disparos em massa | Campos obrigatórios validados e listas no lugar de texto livre | Pastas restritas só para quem precisa |
| Simplicidade | Atalhos de teclado para as 10 ações mais comuns | Botões grandes, no máximo 5 campos por tela | Busca no lugar de navegação profunda |
| Conexões lentas | Interface web leve | Modo offline e fotos comprimidas no aparelho | Arquivos sob demanda |
| Responsividade | Funciona no notebook e no celular | Feito para celular | SharePoint responsivo |

### 9.2 Como a usabilidade será avaliada

1. **Protótipo de baixa fidelidade** do app de OS (papel ou wireframe), revisado com 2 técnicos antes de construir.
2. **Avaliação heurística** com as 10 heurísticas de Nielsen, feita por 2 avaliadores antes do piloto.
3. **Teste com usuários:** 5 participantes por perfil crítico (atendimento e O&M), com tarefas representativas, como "emitir 2ª via para um cooperado" e "abrir uma OS com foto do inversor".
4. **Métricas (ISO 9241-11):** taxa de sucesso (eficácia), tempo na tarefa (eficiência) e questionário SUS (satisfação), com meta SUS ≥ 70.
5. **Correção e novo ciclo** antes de ampliar para todas as áreas.

## 10. Acessibilidade

**Base legal e técnica:** a Lei Brasileira de Inclusão (Lei 13.146/2015, art. 63) obriga empresas com sede no país a manter seus sites acessíveis. O projeto adota a WCAG 2.2 nível AA como requisito, com o eMAG como referência complementar.

**Para os colaboradores:**

- Windows com Narrador, Lupa e alto contraste; NVDA (gratuito) instalado para quem precisar.
- Teams com legendas ao vivo e transcrição; materiais enviados antes das reuniões.
- Documentos e apresentações com títulos estruturados, texto alternativo em imagens e contraste mínimo de 4,5:1, revisados com o Verificador de Acessibilidade do Office.
- Teclados, mouses ou headsets adaptados quando necessário; prioridade de teletrabalho para pessoas com deficiência (CLT, art. 75-F).

**Para os cooperados:**

- Portal com navegação completa por teclado, foco visível, contraste adequado e o tradutor de Libras VLibras.
- Atendimento no WhatsApp que aceita áudio, linguagem simples e opção "falar com atendente" sempre disponível no chatbot.

**Como garantir:** critérios WCAG na lista de aceite de qualquer tela nova; testes automáticos (axe/Lighthouse) e manuais (teclado e NVDA); pelo menos 1 pessoa com deficiência nos testes de usabilidade.

## 11. Arquitetura de rede

### 11.1 Princípio

**Nuvem primeiro e identidade como perímetro (Zero Trust):** cada acesso é verificado por identidade, MFA, estado do dispositivo e contexto. A rede da sede deixa de ser "zona confiável" e passa a ser mais um local de acesso.

### 11.2 Sede

| VLAN | Uso | Regras principais |
|---|---|---|
| 10 — Corporativa | Posições compartilhadas e notebooks | Saída para a Internet; acesso ao ERP só pelo conector Zero Trust |
| 20 — Voz | Telefones IP e softphones | QoS com prioridade máxima (DSCP EF) |
| 30 — Servidores | ERP e NAS de backup | Nenhuma entrada vinda da Internet; acesso administrativo só da VLAN 99 |
| 40 — Visitantes | Wi-Fi de visitantes | Somente Internet, isolada de todo o resto |
| 50 — Prédio (IoT) | Câmeras e controle de acesso | Isolada; sem acesso às outras VLANs |
| 99 — Gestão | Switch, pontos de acesso, firewall | Somente TI |

Entre VLANs, tudo é bloqueado por padrão e liberado apenas o necessário. Os dois links ficam em SD-WAN, com failover automático e testes de qualidade a cada poucos segundos.

### 11.3 Colaboradores remotos, campo e usinas

- **Remotos:** internet de casa ou chip 4G. O tráfego do Microsoft 365 e do Teams vai direto à nuvem (sem passar por túnel, o que preserva a qualidade do vídeo). O ERP é acessado pelo Cloudflare Zero Trust, e o filtro de DNS do cliente bloqueia sites de phishing e malware.
- **Campo:** smartphones com 4G e aplicativos offline-first.
- **Usinas:** inversores e dataloggers enviam dados por 4G às plataformas dos fabricantes. A rede das usinas não tem nenhuma ligação com a rede da sede, e o acesso aos portais usa MFA quando o fabricante oferece.

### 11.4 Voz, vídeo e qualidade de serviço (Unidade V)

- A telefonia usa **SIP** para sinalização e **RTP/SRTP** para o áudio; o **RTCP** devolve dados de qualidade, como perda e jitter.
- **Metas:** latência de ida de até 150 ms (referência da ITU-T G.114 para voz), jitter de até 30 ms e perda de pacotes abaixo de 1%, acompanhados no painel de qualidade de chamadas do Teams e nos relatórios do PABX.
- **Dimensionamento da sede:** cerca de 10 chamadas de vídeo simultâneas, mais o ERP servido aos remotos e o backup noturno, cabem com folga em um link principal de 500 Mbps; o segundo link garante a operação se o primeiro cair.

## 12. Segurança da informação e LGPD

### 12.1 Controles por camada

| Camada | Controles |
|---|---|
| Identidade | Entra ID com MFA para 100% dos usuários; Acesso Condicional; contas administrativas separadas; revisão trimestral de acessos |
| Dispositivo | Intune (conformidade obrigatória), BitLocker, Defender para Empresas (EDR), Windows Update for Business, apagamento remoto |
| Rede | Firewall NGFW com IPS, VLANs, ZTNA, filtro de DNS, segundo link |
| Dados | Rótulos de sensibilidade e DLP (CPF, dados bancários), permissões por grupo no SharePoint, compartilhamento externo restrito, retenção |
| Aplicações | SSO em todas as ferramentas que suportam; perfis mínimos na plataforma de atendimento (atendente não exporta listas) |
| Pessoas | Curso de segurança na integração, simulações de phishing trimestrais, dupla aprovação de pagamentos |
| Operação | Logs centralizados, alertas, plano de resposta a incidentes, backup 3-2-1 com teste trimestral |

### 12.2 Regras de Acesso Condicional

| Regra | Efeito |
|---|---|
| AC-01 | MFA para todos os usuários e aplicativos |
| AC-02 | Bloqueio de protocolos de autenticação legados |
| AC-03 | ERP, SharePoint confidencial e plataforma de atendimento só em dispositivo em conformidade |
| AC-04 | Bloqueio de acessos de fora do Brasil, com exceção temporária para viagens |
| AC-05 | MFA resistente a phishing para administradores e diretoria |
| AC-06 | Navegador sem permissão de download em dispositivos não gerenciados |

### 12.3 LGPD aplicada

| Dado pessoal | Titular | Finalidade | Base legal (LGPD, art. 7º) | Quem acessa |
|---|---|---|---|---|
| Nome, CPF, contato, endereço | Cooperado | Cadastro e relação cooperativa | Execução de contrato (V) | Atendimento, comercial, financeiro |
| Unidade consumidora e consumo | Cooperado | Rateio dos créditos junto à distribuidora | Execução de contrato (V) e obrigação regulatória (II) | Regulatório e rateio |
| Dados bancários e de pagamento | Cooperado | Cobrança | Execução de contrato (V) | Financeiro |
| Dados trabalhistas | Colaborador | Folha e obrigações legais | Obrigação legal (II) | RH e DP |
| Contato para ofertas | Prospect | Comercial | Consentimento (I) | Comercial |

**Sanções:** a LGPD prevê, entre outras, multa de até 2% do faturamento, limitada a R$ 50 milhões por infração (art. 52). **Incidentes:** com risco ou dano relevante, comunicação à ANPD e aos titulares em até 3 dias úteis (Resolução CD/ANPD nº 15/2024).

## 13. Diagrama da solução

![Diagrama da solução remota da Cooperativa Sol Pantaneiro](diagrama/arquitetura.png)

*Arquivos:* [`diagrama/arquitetura.svg`](diagrama/arquitetura.svg) (vetorial) e [`diagrama/arquitetura.png`](diagrama/arquitetura.png).

**Fluxos de acesso representados:**

1. **Colaborador → Microsoft 365:** login no Entra ID com MFA; o Acesso Condicional confere usuário, dispositivo e local antes de liberar Teams, e-mail e arquivos.
2. **Colaborador → ERP:** cliente Zero Trust → Cloudflare Access (SSO + MFA + dispositivo) → túnel de saída aberto pelo próprio servidor da sede. Nenhuma porta fica exposta.
3. **Cooperado → atendimento:** WhatsApp oficial ou telefone → plataforma omnichannel → atendente; a plataforma consulta o ERP por API.
4. **Campo:** smartphone 4G → Power Apps e Teams, com sincronização quando há sinal.
5. **Usinas:** inversores → 4G → portais dos fabricantes → alertas no Teams e painéis no Power BI.
6. **Backup:** Microsoft 365 Backup na nuvem; ERP → NAS na sede → cópia imutável em nuvem.

## 14. Custos e viabilidade

Valores sem impostos. Os itens marcados com **(P)** são preços pesquisados em novembro de 2026; os marcados com **(E)** são estimativas que precisam de cotação. Câmbio de referência: **R$ 5,87 por dólar** (fechamento de 18/11/2026). As fontes estão na seção 20.

### 14.1 Investimento inicial (CAPEX)

| Item | Qtd. | Valor unitário | Total | Base |
|---|---:|---:|---:|---|
| Notebook corporativo (i5, 16 GB, SSD 512 GB, Windows 11 Pro) | 36 | R$ 5.800,00 | R$ 208.800,00 | (E) referência: Dell 15 i5/16 GB/512 GB a R$ 5.498,90 |
| Headset USB com cancelamento de ruído | 36 | R$ 250,00 | R$ 9.000,00 | (P) Logitech H390 a partir de R$ 235,28 |
| Monitor 24" para funções analíticas | 13 | R$ 800,00 | R$ 10.400,00 | (E) |
| Smartphone corporativo Android Enterprise | 10 | R$ 1.800,00 | R$ 18.000,00 | (E) |
| Firewall NGFW com SD-WAN + 1 ano de licença UTP | 1 | R$ 7.000,00 | R$ 7.000,00 | (E) referência: FortiGate 40F a R$ 2.449,20, sem licença |
| Switch gerenciável PoE + 2 pontos de acesso Wi-Fi 6 | 1 | R$ 5.000,00 | R$ 5.000,00 | (E) |
| Kit de videoconferência para a sala de reunião | 1 | R$ 4.000,00 | R$ 4.000,00 | (E) |
| Adequação do escritório para posições compartilhadas | 1 | R$ 8.000,00 | R$ 8.000,00 | (E) |
| Implantação e migração (160 h × R$ 150) | 160 | R$ 150,00 | R$ 24.000,00 | (E) |
| **Subtotal** | | | **R$ 294.200,00** | |
| Reserva de contingência (10%) | | | R$ 29.420,00 | |
| **Total do investimento** | | | **R$ 323.620,00** | |

### 14.2 Custo recorrente mensal (OPEX)

| Item | Qtd. | Valor unitário | Total/mês | Base |
|---|---:|---:|---:|---|
| Microsoft 365 Business Premium | 36 | R$ 126,00 | R$ 4.536,00 | (P) |
| Microsoft 365 F3 (equipe de campo) | 6 | R$ 57,30 | R$ 343,80 | (P) |
| Power BI Pro | 5 | R$ 80,20 | R$ 401,00 | (P) |
| Plataforma de atendimento omnichannel (8 atendentes) | 1 | R$ 1.500,00 | R$ 1.500,00 | (E) planos de entrada a partir de ~R$ 700/mês |
| WhatsApp Business Platform: 20.000 mensagens × US$ 0,0068 | 1 | R$ 798,32 | R$ 798,32 | (P) tarifa; volume (E) |
| PABX em nuvem | 12 ramais | R$ 35,00 | R$ 420,00 | (E) |
| Linhas móveis corporativas (10 smartphones + 13 chips) | 23 | R$ 60,00 | R$ 1.380,00 | (E) planos empresariais a partir de R$ 54,99 |
| Ajuda de custo — remoto integral | 19 | R$ 100,00 | R$ 1.900,00 | Decisão da política |
| Ajuda de custo — híbrido | 13 | R$ 50,00 | R$ 650,00 | Decisão da política |
| Segundo link de Internet da sede | 1 | R$ 150,00 | R$ 150,00 | (E) |
| Renovação da licença UTP do firewall (R$ 3.000/ano) | 1 | R$ 250,00 | R$ 250,00 | (E) |
| Cloudflare Zero Trust (Free, até 50 usuários) | 1 | R$ 0,00 | R$ 0,00 | (P) |
| Jira Service Management (Free, até 3 agentes) | 1 | R$ 0,00 | R$ 0,00 | (P) |
| Bitwarden Teams (US$ 4 por usuário) | 10 | R$ 23,48 | R$ 234,80 | (P) |
| Microsoft 365 Backup: 600 GB × US$ 0,15 | 1 | R$ 528,30 | R$ 528,30 | (P) tarifa; volume (E) |
| Backup do ERP em nuvem imutável (~2 TB) | 1 | R$ 150,00 | R$ 150,00 | (E) |
| Suporte especializado (banco de 10 h/mês) | 10 h | R$ 150,00 | R$ 1.500,00 | (E) |
| **Total mensal** | | | **R$ 14.742,22** | |

**Por colaborador:** R$ 351,01/mês · **Por ano:** R$ 176.906,64 · **Desembolso no 1º ano** (investimento + 12 meses): R$ 500.526,64.

**Composição do custo mensal:** licenças Microsoft e backup 39,4% · atendimento (plataforma, WhatsApp e PABX) 18,4% · ajuda de custo 17,3% · conectividade 12,1% · suporte especializado 10,2% · cofre de senhas e backup do ERP 2,6%.

### 14.3 Economias e custos evitados *(premissas do cenário fictício)*

| Item | Hoje | Proposto | Economia mensal |
|---|---:|---:|---:|
| Ocupação da sede (aluguel, condomínio e IPTU a R$ 45/m²) | R$ 17.100,00 (380 m²) | R$ 8.100,00 (180 m²) | R$ 9.000,00 |
| Energia, limpeza e manutenção do escritório | R$ 6.500,00 | R$ 3.200,00 | R$ 3.300,00 |
| TI substituída (hospedagem de e-mail e antivírus) | R$ 800,00 | — | R$ 800,00 |
| **Economia direta** | | | **R$ 13.100,00** |
| Escritório comercial em Rondonópolis que deixa de ser aberto | R$ 8.500,00 | — | R$ 8.500,00 (custo evitado) |

Além disso, a troca de **28 desktops** (R$ 4.200 cada, total de **R$ 117.600,00**) já era obrigatória pelo fim do suporte ao Windows 10, independentemente deste projeto.

### 14.4 Viabilidade

| Indicador | Valor |
|---|---:|
| Investimento incremental (R$ 323.620,00 − R$ 117.600,00 da troca já obrigatória) | R$ 206.020,00 |
| Saldo mensal só com a economia direta (R$ 13.100,00 − R$ 14.742,22) | − R$ 1.642,22 |
| Saldo mensal com a filial evitada | + R$ 6.857,78 |
| **Retorno do investimento incremental** | **≈ 30 meses** |
| Custo total em 36 meses — situação atual (com filial e troca de desktops) | R$ 1.302.000,00 |
| Custo total em 36 meses — proposta | R$ 1.261.139,92 |
| **Diferença em 36 meses** | **R$ 40.860,08 a favor da proposta** |

**Leitura honesta:** só com a economia de aluguel, o custo mensal sobe R$ 1.642,22. O projeto fica viável porque evita a filial e aproveita uma troca de máquinas que aconteceria de qualquer forma. Ganhos que não entraram na conta:

- menos risco de multa e de fraude: a LGPD prevê multa de até 2% do faturamento, e o golpe de troca de dados bancários quase deu certo;
- continuidade: dois links, backup testado e trabalho possível de qualquer lugar;
- contratação de talentos fora de Cuiabá;
- cerca de 50 minutos de deslocamento poupados por dia para cada colaborador remoto.

## 15. Riscos

Probabilidade (P) e impacto (I): B = baixo, M = médio, A = alto.

| # | Risco | P | I | Prevenção | Contingência |
|---|---|:---:|:---:|---|---|
| R1 | Queda da internet do colaborador | A | M | Requisito mínimo de conexão; chip 4G para funções críticas | Rotear pelo 4G; ir à sede ou redistribuir a fila de atendimento |
| R2 | Queda do link da sede | M | A | Segundo link de outra operadora com failover automático | Operação 100% remota até o retorno |
| R3 | Indisponibilidade de um serviço em nuvem | B | A | Fornecedores com SLA; arquivos sincronizados offline | Roteiro de operação degradada (ex.: atendimento pelo telefone) |
| R4 | Phishing e golpe de troca de dados bancários | A | A | MFA, antiphishing, treinamento, dupla aprovação de pagamentos | Bloquear a conta, revisar pagamentos, acionar banco e plano de incidentes |
| R5 | Ransomware | M | A | EDR, atualizações, menor privilégio, backup imutável | Isolar dispositivos e restaurar a partir da cópia imutável |
| R6 | Perda ou roubo de notebook ou celular | M | M | BitLocker, Intune, sem dados locais | Apagamento remoto e equipamento reserva |
| R7 | Vazamento de dados de cooperados | M | A | DLP, rótulos, perfis mínimos, fim do WhatsApp pessoal | Plano LGPD: avaliação e comunicação à ANPD e aos titulares em 3 dias úteis |
| R8 | Resistência à mudança e baixa adoção | M | M | Piloto, multiplicadores por área, treinamento prático | Reforço de treinamento e ajustes a partir do feedback |
| R9 | Isolamento e queda de engajamento | M | M | Encontro presencial mensal, conversas individuais, rituais | Pesquisa de clima e plano por equipe |
| R10 | Excesso de reuniões e mensagens fora de hora | M | M | Política de comunicação e direito à desconexão | Revisão da agenda e dos acordos de cada área |
| R11 | Aumento de custos (câmbio, licenças) | M | M | Contratos anuais em reais; revisão semestral de licenças | Remanejar licenças e renegociar |
| R12 | Passivo trabalhista no teletrabalho | B | A | Aditivos, termo de ergonomia, regras de jornada claras | Assessoria jurídica e ajuste dos aditivos |

## 16. Indicadores

| Indicador | Como medir | Meta | Fonte | Frequência |
|---|---|---|---|---|
| Disponibilidade dos serviços críticos | Tempo disponível ÷ tempo total no horário comercial | ≥ 99,5% | Monitoramento, painel de serviços M365 | Mensal |
| Tempo de 1ª resposta ao cooperado | Média no WhatsApp e telefone, horário comercial | ≤ 15 min | Plataforma de atendimento | Semanal |
| Atendimentos dentro do SLA | Resolvidos no prazo ÷ total | ≥ 90% | Plataforma de atendimento | Mensal |
| Satisfação do cooperado (CSAT) | Pesquisa ao fim do atendimento (notas 4 e 5) | ≥ 85% | Plataforma de atendimento | Mensal |
| Satisfação dos colaboradores com o modelo | Pesquisa interna (0 a 10) | ≥ 8,0 | Microsoft Forms | Trimestral |
| Usabilidade das ferramentas | Questionário SUS | ≥ 70 | Testes e pesquisa | Por ciclo |
| Usuários com MFA | Usuários com MFA ÷ total | 100% | Entra ID | Mensal |
| Dispositivos em conformidade | Em conformidade ÷ total | ≥ 95% | Intune | Semanal |
| Cliques em phishing simulado | Cliques ÷ e-mails enviados | < 5% | GoPhish | Trimestral |
| Teste de restauração | Restauração dentro do RTO de 4 h | 100% dos testes | Relatório de teste | Trimestral |
| Ordens de serviço digitais | OS no app ÷ total | 100% | Power Apps | Mensal |
| Rateio enviado no prazo | Listas entregues na data ÷ total | 100% | Regulatório | Mensal |
| Rotatividade | Desligamentos ÷ quadro médio | Redução de 20% em 12 meses | RH | Semestral |
| Custo de TI por colaborador | OPEX ÷ colaboradores | ≤ R$ 360/mês | Financeiro | Mensal |

## 17. Plano de implantação

```mermaid
gantt
  title Implantação em 20 semanas
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section Preparação
  Mobilização, comunicação e detalhamento      :a1, 2027-01-04, 14d
  section Fundação
  Entra ID, MFA, Acesso Condicional, Intune     :a2, after a1, 28d
  Firewall, segundo link e VLANs                :a3, after a1, 28d
  section Migração
  E-mail, arquivos, Teams e Planner             :a4, after a2, 28d
  Políticas publicadas e aditivos assinados     :a5, after a2, 28d
  section Piloto
  Piloto com rateio e 2 atendentes + teste SUS  :a6, 2027-03-01, 28d
  section Atendimento e campo
  Plataforma omnichannel, WhatsApp e PABX       :a7, 2027-03-15, 42d
  App de OS (Power Apps) e Zero Trust para ERP  :a8, 2027-03-15, 42d
  section Expansão
  Ondas por área e posições compartilhadas      :a9, 2027-04-12, 42d
  Teste de restauração e simulação de incidente :a10, 2027-05-10, 14d
```

| Fase | Semanas | Entregas | Critério de saída |
|---|---|---|---|
| 0. Preparação | 1–2 | Aprovação, comunicação, cronograma detalhado | Patrocínio formal da diretoria |
| 1. Fundação | 3–6 | Microsoft 365, identidade, MFA, Intune, Defender, firewall, segundo link, VLANs | 100% com MFA; failover testado |
| 2. Migração | 7–10 | E-mail, arquivos, Teams, Planner; políticas e aditivos | Servidor de arquivos somente leitura |
| 3. Piloto | 9–12 | Rateio + 2 atendentes trabalhando remotamente; avaliação heurística e teste SUS | SUS ≥ 70 e problemas críticos corrigidos |
| 4. Atendimento e campo | 11–16 | Plataforma omnichannel, WhatsApp oficial, PABX, app de OS, Zero Trust para o ERP | Fim do WhatsApp pessoal; OS 100% digitais |
| 5. Expansão | 15–20 | Ondas: atendimento → financeiro → comercial → diretoria e RH; sede reduzida | 32 pessoas no novo modelo |
| 6. Operação | Contínuo | Indicadores mensais, retrospectiva trimestral; fase 2 (ERP em nuvem) em 12–18 meses | Metas da seção 16 |

## 18. Apresentação

Os slides da apresentação final estão em [`apresentacao/`](apresentacao/), em **PPTX** (editável) e **PDF**. O roteiro segue o que se espera da etapa final: problema → necessidades → usuários → solução e diagrama → segurança, usabilidade e acessibilidade → custos e viabilidade → riscos e indicadores → implantação → conclusão.

## 19. Conclusão

A proposta resolve os problemas que hoje expõem a Sol Pantaneiro: dados de cooperados em celulares pessoais, arquivos sem controle, contas sem MFA e uma operação que para quando cai um link. A solução combina identidade como perímetro, dispositivos gerenciados, atendimento em canal oficial e uma sede menor e segmentada. Ela foi escolhida por critérios explícitos, a partir de um levantamento de necessidades e de perfis reais de uso, com usabilidade e acessibilidade tratadas como requisito desde o início. O custo foi apresentado sem maquiagem: o retorno financeiro existe (cerca de 30 meses) porque o projeto evita uma filial e aproveita uma troca obrigatória de máquinas, e os maiores ganhos estão em segurança, conformidade e capacidade de crescer.

## 20. Referências

**Leis e normas**

- BRASIL. Consolidação das Leis do Trabalho, arts. 75-A a 75-F (teletrabalho), com redação das Leis 13.467/2017 e 14.442/2022. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/lei/l14442.htm>.
- BRASIL. Lei nº 13.146, de 6 de julho de 2015 (Lei Brasileira de Inclusão), art. 63. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13146.htm>.
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018 (LGPD).
- BRASIL. Lei nº 14.300, de 6 de janeiro de 2022 (marco legal da micro e minigeração distribuída).
- ANPD. Resolução CD/ANPD nº 15, de 24 de abril de 2024 (Regulamento de Comunicação de Incidente de Segurança).
- ISO 9241-11:2018. Ergonomics of human-system interaction — Usability: definitions and concepts.
- ITU-T. Recomendação G.114: One-way transmission time.
- NIST. SP 800-46 Rev. 2: Guide to Enterprise Telework, Remote Access, and BYOD Security, 2016.
- NIST. SP 800-207: Zero Trust Architecture, 2020.
- W3C. Web Content Accessibility Guidelines (WCAG) 2.2, 2023.

**Livros e artigos**

- BROOKE, John. SUS: a "quick and dirty" usability scale. In: *Usability Evaluation in Industry*. London: Taylor & Francis, 1996.
- KUROSE, James F.; ROSS, Keith W. *Computer Networking: A Top-Down Approach*. 8. ed. Pearson, 2021.
- NIELSEN, Jakob. *Usability Engineering*. San Francisco: Morgan Kaufmann, 1993.
- PRESSMAN, Roger S.; MAXIM, Bruce R. *Software Engineering: A Practitioner's Approach*. 9. ed. McGraw-Hill, 2019.
- ROGERS, Yvonne; SHARP, Helen; PREECE, Jennifer. *Design de Interação: além da interação humano-computador*. Porto Alegre: Bookman, 2013.

**Preços consultados em novembro de 2026**

- Microsoft 365 Business Premium — R$ 126,00/usuário/mês: <https://www.microsoft.com/pt-br/security/pricing/small-medium-business>
- Microsoft 365 F3 — R$ 57,30/usuário/mês: <https://www.microsoft.com/pt-br/microsoft-365/enterprise/frontline-plans-and-pricing>
- Power BI Pro — R$ 80,20/usuário/mês: <https://www.microsoft.com/pt-br/power-platform/products/power-bi/pricing>
- Microsoft 365 Backup — US$ 0,15/GB/mês: <https://learn.microsoft.com/en-us/microsoft-365/backup/backup-pricing>
- Cloudflare Zero Trust — plano Free para equipes de até 50 usuários: <https://www.cloudflare.com/en-gb/sase/products/access/>
- Jira Service Management — Free para até 3 agentes: <https://www.atlassian.com/software/jira/service-management/pricing>
- Bitwarden Teams — US$ 4/usuário/mês: <https://bitwarden.com/pricing/>
- WhatsApp Business Platform — cobrança de mensagens de serviço a partir de 01/10/2026; tarifa de US$ 0,0068 por mensagem no Brasil: <https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages/>
- Câmbio — dólar a R$ 5,87 em 18/11/2026: <https://brasil61.com/n/dolar-fecha-em-alta-de-1-45-e-chega-a-r-5-87-bras2617492>
- Notebook Dell 15 i5/16 GB/512 GB — R$ 5.498,90: <https://www.kabum.com.br/produto/1028021/notebook-dell-15-dc15-i51334u-m70-15-6-full-hd-13-gen-intel-core-i5-16gb-512gb-ssd-win-11-preto-carbono>
- Headset Logitech H390 — R$ 235,28: <https://www.pichau.com.br/headset-logitech-h390-usb-preto-981-000014>
- Planos móveis empresariais a partir de R$ 54,99/mês: <https://www.claro.com.br/produtosclaro/claroempresas/>
- Firewall FortiGate 40F (hardware) — R$ 2.449,20: <https://m.magazineluiza.com.br/busca/fortigate+firewall+fortinet/>
- Plataformas de atendimento com planos a partir de ~R$ 700/mês: <https://blog.invgate.com/pt/alternativas-ao-octadesk>

**Materiais da disciplina:** páginas das Unidades IV, V e VI; lista de 50 questões de revisão; caso TechRemote Solutions (Unidade I).
