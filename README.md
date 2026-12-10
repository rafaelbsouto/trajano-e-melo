# Trajano & Melo · Gestão Jurídica


Sistema web de gestão interna para escritório ----- Projeto Integrador I do curso de Inteligência Artificial da Unifacisa.



| **Instituição** | Unifacisa |

| **Disciplina** | Projeto Integrador I |

| **Alunos** | Rafael Barbosa e Ildefonso Melo |

| **Professor** | Leonardo |

| **Ano** | 2026 |

| **Sistema no ar** | https://rafaelbsouto.github.io/trajano-e-melo/ |


---


## Sumário


- [Sobre o projeto](#sobre-o-projeto)

- [A solução](#a-solução)

- [Fluxo do caso](#fluxo-do-caso)

- [Perfis e permissões](#perfis-e-permissões)

- [Acesso ao sistema](#acesso-ao-sistema)

- [Funcionalidades](#funcionalidades)

- [Requisitos funcionais](#requisitos-funcionais)

- [Requisitos não funcionais](#requisitos-não-funcionais)

- [Regras de negócio](#regras-de-negócio)

- [Tecnologias](#tecnologias)

- [Persistência de dados](#persistência-de-dados)

- [Estrutura do repositório](#estrutura-do-repositório)

- [Como executar](#como-executar)

- [Dados de demonstração](#dados-de-demonstração)

- [Backup e restauração](#backup-e-restauração)

- [Limitações conhecidas](#limitações-conhecidas)

- [Roadmap da Fase 2](#roadmap-da-fase-2)

- [LGPD e proteção de dados](#lgpd-e-proteção-de-dados)

- [Equipe](#equipe)


---


## Sobre o projeto


A **Trajano & Melo Advocacia** é um escritório de Campina Grande (PB), fundado em 2018, que atua com **direito empresarial e tributário**, além de questões trabalhistas e previdenciárias das empresas clientes.


O controle do escritório estava espalhado entre planilhas, pastas no computador e conversas de WhatsApp. Informações básicas ficavam dispersas: quem é o cliente, se a procuração já foi assinada, quais documentos já chegaram, o que aconteceu no caso e, principalmente, **quando vence cada prazo**.


O problema central não é a falta de informação, é a falta de um lugar único onde ela esteja organizada na ordem em que o trabalho acontece. Um prazo processual perdido significa prejuízo para o cliente e risco para o escritório.


## A solução


Um sistema web de gestão interna que segue o **caminho real de cada caso no escritório**, em vez de um cadastro genérico de clientes. Cada caso mostra em qual etapa está, e os prazos ficam sempre visíveis no painel.


O sistema foi construído em torno de uma pergunta prática: onde este caso está agora? A resposta vem da etapa do fluxo, não de um campo de status livre.


## Fluxo do caso


    1. Cliente      →  2. Procuração  →  3. Documentos  →  4. Histórico   →  5. Protocolo

       cadastrado       assinada          coletados         do caso           da peça


As cinco etapas são sequenciais e refletem a prática do escritório. O sistema controla o avanço e impede saltos indevidos, como abrir a etapa de procuração sem que ela tenha sido efetivamente assinada.


## Perfis e permissões


| Perfil | Permissões |

| --- | --- |

| **Administrador** | Acesso completo, incluindo o módulo de Usuários (criação, edição e desativação de contas) |

| **Advogado** | Acesso a todos os módulos operacionais, sem acesso ao módulo de Usuários |

| **Cliente** | Consulta ao andamento do próprio caso. Previsto para fase futura, não implementado |


## Acesso ao sistema


O sistema já vem com dados de demonstração carregados no primeiro acesso.


| Perfil | E-mail | Senha |

| --- | --- | --- |

| Administrador | admin@trajanoemelo.adv.br | adv123 |

| Advogado | adv@trajanoemelo.adv.br | adv123 |


As mesmas credenciais aparecem na tela de login, em um bloco de acesso de demonstração, para facilitar a avaliação.


## Funcionalidades


| # | Módulo | O que faz |

| --- | --- | --- |

| 01 | **Login** | Autenticação por e-mail e senha, com hash e salt por usuário (algoritmo de demonstração) |

| 02 | **Painel** | Indicadores do escritório, prazos da semana em destaque e a etapa de cada caso |

| 03 | **Clientes** | Lista de pessoas físicas e jurídicas, com busca por nome ou documento e filtro por tipo |

| 04 | **Cadastro de cliente** | Dados do cliente, representante legal e relato do primeiro atendimento |

| 05 | **Procurações** | Geração automática a partir dos dados do cliente, visualização em formato de documento, impressão e controle de assinatura |

| 06 | **Documentos** | Upload real de arquivos, organizados por cliente e caso, com download e exclusão |

| 07 | **Casos** | Todos os casos com a etapa atual, filtros por etapa e responsável, e controle de avanço |

| 08 | **Histórico do caso** | Linha do tempo de reuniões, decisões, petições e andamentos, com registro de novo andamento |

| 09 | **Protocolos** | Peças protocoladas no PJe e na SEFAZ-PB, com número, data e vínculo ao caso |

| 10 | **Prazos e audiências** | Agenda ordenada por vencimento, com alerta visual por proximidade e marcação de cumprimento |

| 11 | **Usuários** | Criação, edição e desativação de contas, exclusivo do perfil Administrador |


Recursos transversais: navegação por hash na URL, mensagens de confirmação, confirmação antes de excluir, estados vazios com orientação, interface responsiva, exportação e importação de backup em JSON e restauração dos dados de demonstração.


## Requisitos funcionais


| Código | Requisito |

| --- | --- |

| RF01 | Autenticar usuários por e-mail e senha |

| RF02 | Cadastrar, editar e listar clientes pessoa física e jurídica |

| RF03 | Gerar procuração a partir dos dados do cliente e registrar a assinatura |

| RF04 | Anexar documentos ao cliente e ao caso |

| RF05 | Abrir casos e registrar andamentos no histórico |

| RF06 | Registrar protocolos de peças com número e data |

| RF07 | Cadastrar prazos e audiências e alertar o advogado responsável |


## Requisitos não funcionais


| Código | Requisito |

| --- | --- |

| RNF01 | Senhas guardadas com hash, nunca em texto puro |

| RNF02 | Acesso restrito a usuários autenticados |

| RNF03 | Interface responsiva para computador e celular |

| RNF04 | Alerta de prazo exibido no painel no dia do vencimento |


## Regras de negócio


- Um caso só avança para a etapa **Procuração assinada** se o cliente tiver uma procuração com status assinado. Caso contrário, o sistema bloqueia a ação e explica o motivo.

- Prazos com menos de dois dias para o vencimento aparecem em vermelho. Prazos já vencidos aparecem em vermelho escuro, com etiqueta de vencido.

- O registro de um protocolo sugere o avanço do caso para a etapa **Protocolo da peça**.

- O perfil Advogado não acessa o módulo de Usuários.

- Um usuário não pode excluir a própria conta, nem a última conta de administrador ativo.


## Tecnologias


| Fase | Tecnologias |

| --- | --- |

| **Fase 1, entrega atual** | HTML, CSS e JavaScript puro, em arquivo único autocontido, sem bibliotecas externas e sem etapa de build |

| **Fase 2, evolução** | Front-end mantido em HTML, CSS e JavaScript, back-end com API e banco de dados MySQL |


A escolha de um arquivo único e sem dependências externas é deliberada: permite abrir o sistema por duplo clique, hospedar em qualquer serviço de arquivos estáticos e apresentar sem risco de falha de rede.


## Persistência de dados


Nesta fase, os dados são gravados no navegador do usuário por meio de localStorage. Isso significa que o sistema funciona por completo sem servidor, mas cada navegador mantém a sua própria base.


Consequências práticas:


- Os dados não são compartilhados entre dispositivos ou navegadores diferentes.

- Limpar os dados do site no navegador apaga os registros.

- O backup em JSON é o mecanismo de transporte de dados entre máquinas.


A camada de back-end com API e MySQL está especificada como próxima etapa e **não está implementada** nesta versão.


## Estrutura do repositório


    trajano-e-melo/

    ├── index.html              # redireciona para o sistema

    ├── video-apresentacao.mp4  # vídeo de apresentação com narração

    ├── prototipo/

    │   ├── index.html          # sistema completo, autocontido

    │   ├── painel.html, clientes.html, casos.html ...  # telas estáticas do protótipo da Entrega 1

    │   └── assets/             # logo, favicon e estilos do protótipo da Entrega 1

    ├── docs/

    │   ├── instrucoes.md       # instruções usadas na construção das telas

    │   └── telas/              # capturas de tela

    └── README.md


## Como executar


**Opção 1, abrir direto**


Baixe o repositório e abra o arquivo prototipo/index.html no navegador. Funciona sem instalação.


**Opção 2, servir localmente**


    python -m http.server 8000


Depois abra http://localhost:8000/prototipo/


**Opção 3, servidor de desenvolvimento**


    npx serve .


A extensão Live Server do VS Code também atende.


## Dados de demonstração


O primeiro carregamento cria automaticamente:


- **5 clientes**, sendo 4 pessoas jurídicas (Supermercado Bom Preço, Construtora Serra Azul, Transportes Cariri e Clínica Vida Saúde) e 1 pessoa física

- **5 casos**, distribuídos entre as cinco etapas do fluxo

- **5 prazos**, com datas calculadas a partir do dia do acesso, incluindo um vencendo em 1 dia e um já vencido

- **2 protocolos**, um no PJe e um na SEFAZ-PB

- **2 procurações**, uma assinada e uma pendente

- **Andamentos** de exemplo no caso TM-2026-001


As datas são relativas ao dia do acesso, então os alertas de prazo continuam fazendo sentido em qualquer data de apresentação.


## Backup e restauração


Na tela de Configurações existem três ações:


- **Exportar backup**: baixa um arquivo JSON com todos os dados do sistema

- **Importar backup**: restaura os dados a partir de um arquivo JSON

- **Restaurar dados de demonstração**: recria a base de exemplo original


## Limitações conhecidas


- Persistência local no navegador, sem sincronização entre dispositivos

- Back-end e banco MySQL não implementados nesta fase

- Upload de documentos limitado a 1 MB por arquivo, por restrição do armazenamento local

- Notificação de prazo apenas visual, por painel. Envio por e-mail e WhatsApp está previsto para a Fase 2

- Perfil Cliente não implementado


## Roadmap da Fase 2


1. Modelar o banco de dados MySQL com as tabelas de clientes, procurações, documentos, casos, andamentos, protocolos, prazos, usuários e perfis

2. Implementar a API de back-end e migrar a autenticação para o servidor, com hash de senha bcrypt

3. Ligar as telas do sistema ao back-end, substituindo a persistência local

4. Implantar lembretes de prazo por e-mail e WhatsApp

5. Adequar o sistema à LGPD, com política de retenção, controle de acesso por registro e trilha de auditoria


## LGPD e proteção de dados


O sistema trata dados pessoais de clientes, incluindo CPF, CNPJ, endereço e informações sobre processos judiciais. Alguns desses dados são sensíveis por natureza processual, o que exige cuidado desde a concepção.


Medidas já adotadas nesta fase:


- Senhas armazenadas com hash e salt individual, nunca em texto puro. O algoritmo desta fase (FNV-1a iterado) serve para demonstração e não substitui criptografia de produção, prevista para a Fase 2 com bcrypt no back-end

- Acesso restrito a usuários autenticados, com sessão em sessionStorage

- Separação de permissões entre Administrador e Advogado

- Dados restritos ao navegador do usuário, sem tráfego para servidores externos


Medidas previstas para a Fase 2:


- Criptografia em trânsito e em repouso

- Registro de auditoria de acesso e alteração

- Política de retenção e descarte de documentos

- Termo de confidencialidade e controle de acesso por caso


## Equipe


| Nome | Papel |

| --- | --- |

| Rafael Barbosa | Desenvolvimento e documentação |

| Ildefonso Melo | Levantamento de requisitos, validação com o escritório e documentação |


**Orientação:** Professor Daniel Abella


---


Projeto acadêmico desenvolvido para a disciplina Projeto Integrador I, Unifacisa, 2026.
