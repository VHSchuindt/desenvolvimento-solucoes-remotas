# Revisão da Unidade I — 50 questões respondidas e justificadas

**Disciplina:** Desenvolvimento de Soluções Remotas · **Aluno:** Vitor Hugo Schuindt Almeida
**Base:** caso *TechRemote Solutions* e revisão *Desenvolvimento de Soluções Remotas* (empresa de tecnologia, trabalho remoto, Scrum, Git, CI/CD, cloud, segurança e gestão).

As respostas foram conferidas com o gabarito do material. A justificativa explica por que a alternativa está correta e, quando útil, indica o slide do caso que a sustenta.

## Modelo remoto e infraestrutura (1–13)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 1 | **B** | *Remote first* significa planejar processos e ferramentas primeiro para o trabalho remoto. As outras alternativas descrevem o oposto. |
| 2 | **B** | Profissionais em locais diferentes só colaboram com Internet e ferramentas digitais (chat, vídeo, repositórios, nuvem). |
| 3 | **C** | O caso tem 30 colaboradores, todos remotos (slide 5). |
| 4 | **A** | Aplicações web e APIs fazem parte do portfólio da empresa (slide 4). As demais são atividades de outros setores. |
| 5 | **C** | O remoto permite contratar talentos de outras regiões, uma das vantagens do modelo (slide 24). |
| 6 | **A** | Notebook corporativo com ferramentas autorizadas permite padronizar e aplicar controles de segurança (slide 7). |
| 7 | **A** | Notebook, headset, webcam e Internet formam o kit básico do colaborador remoto (slide 7). |
| 8 | **A** | Depois da Internet, o acesso aos recursos é protegido por VPN ou Zero Trust (slides 8 e 16). |
| 9 | **B** | MFA é a sigla de *Multi-Factor Authentication* (autenticação multifator). |
| 10 | **B** | O MFA exige mais de uma forma de comprovar a identidade, como senha mais código ou biometria. |
| 11 | **A** | Computação em nuvem é o uso de recursos computacionais remotos acessados pela rede. |
| 12 | **A** | AWS, Microsoft Azure e Google Cloud são provedores de nuvem. As outras opções listam linguagens, aplicativos ou periféricos. |
| 13 | **A** | Servidores, aplicações, bancos de dados e backups podem ficar na nuvem (slide 14). |

## Engenharia de software: Git e CI/CD (14–20)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 14 | **A** | Git é o sistema de controle de versão do código-fonte. |
| 15 | **B** | A finalidade do Git é registrar versões e alterações do código e permitir trabalho paralelo. |
| 16 | **A** | GitHub, GitLab e Bitbucket hospedam repositórios Git. |
| 17 | **A** | O Pull Request é o pedido de revisão e integração de alterações no código. |
| 18 | **B** | Revisão por pares e testes reduzem erros antes da produção (slide 12). |
| 19 | **A** | CI significa *Continuous Integration* (integração contínua). |
| 20 | **A** | O CI/CD automatiza build, testes, integração e entrega ou implantação do software (slide 13). |

## Scrum e gestão de tarefas (21–30)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 21 | **A** | A metodologia ágil usada no caso é o Scrum (slide 10). |
| 22 | **A** | Sprint é um período curto em que a equipe entrega um conjunto de itens planejados. |
| 23 | **A** | O caso usa sprints de 1 a 2 semanas (slide 10). |
| 24 | **A** | A daily é uma reunião curta de alinhamento; no caso, de 15 minutos (slide 11). |
| 25 | **A** | Na daily cada membro diz o que fez, o que vai fazer e quais impedimentos tem. |
| 26 | **A** | A Sprint Planning define o trabalho da sprint. |
| 27 | **A** | A Sprint Review apresenta e avalia o que foi desenvolvido. |
| 28 | **A** | A retrospectiva avalia o processo de trabalho e define melhorias. |
| 29 | **A** | Jira e Trello são ferramentas de gestão de tarefas. PostgreSQL e MySQL são bancos de dados. |
| 30 | **A** | Uma tarefa bem registrada tem descrição, responsável, prioridade, prazo e status. |

## Comunicação (31–33)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 31 | **A** | Videoconferência em tempo real é comunicação síncrona: todos participam ao mesmo tempo. |
| 32 | **A** | E-mail e comentários em tarefas são assíncronos: a resposta pode vir depois. |
| 33 | **A** | A comunicação assíncrona deixa registro e permite responder sem que todos estejam conectados ao mesmo tempo (slide 19). |

## Dados, segurança e continuidade (34–40)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 34 | **A** | PostgreSQL é um banco relacional citado no caso (slide 15). |
| 35 | **A** | O caso cita PostgreSQL, MySQL, SQL Server, MongoDB e Redis (slide 15). |
| 36 | **A** | Menor privilégio é dar a cada usuário apenas os acessos de que a função precisa (slide 17). |
| 37 | **A** | Permissões seguem a necessidade da função; desenvolvimento não exige dados financeiros. |
| 38 | **A** | Backup cria cópias para recuperar dados em caso de perda, falha ou ataque. |
| 39 | **A** | Indisponibilidade da Internet ou da nuvem é cenário de continuidade do negócio (slide 31). |
| 40 | **A** | Backup, redundância, segurança e recuperação de desastres formam a resposta de continuidade (slide 31). |

## Processo, atendimento, desempenho e visão geral (41–50)

| Nº | Resposta | Justificativa |
|---:|:---:|---|
| 41 | **A** | Levantamento de requisitos e análise vêm antes do desenvolvimento (slide 20). |
| 42 | **A** | Sequência do caso: requisitos → análise → design → desenvolvimento → testes → homologação → implantação → suporte (slide 20). |
| 43 | **A** | Homologação é a validação da solução antes ou durante a aceitação para uso. |
| 44 | **A** | O sistema de chamados registra e acompanha as solicitações (slide 22). |
| 45 | **A** | O fluxo é cliente → chamado → classificação → equipe técnica → solução → validação → encerramento (slide 22). |
| 46 | **A** | SLA e satisfação do cliente medem a qualidade do atendimento. |
| 47 | **A** | Em empresa remota se avalia resultado: prazos, qualidade e contribuição, não tempo online (slide 23). |
| 48 | **A** | Manter comunicação, segurança e integração das equipes é o desafio real do modelo (slide 25). |
| 49 | **A** | Como atividades e sistemas são digitais, a estrutura física pode ser mínima (slide 26). |
| 50 | **A** | A arquitetura soma pessoas distribuídas, Internet, segurança, comunicação, gestão, desenvolvimento, cloud e automação (slide 33). |

**Resultado:** 50 de 50 respostas conferidas com o gabarito do material.
