## Matheus Lima

Desenvolvedor no TI de uma transportadora, em Campinas (SP). Integro o sistema da empresa (ERP) ao
e-mail e ao WhatsApp: leitura de pedidos com IA, mensagens com motoristas e os serviços que sustentam
tudo isso, com monitoramento e testes antes de publicar. Aberto a propostas.

**Portfólio, com os estudos de caso:** [matheusggl.pages.dev](https://matheusggl.pages.dev)

### Projetos

Os repositórios abaixo são cópias anonimizadas de sistemas que desenvolvi: nomes, dados e endereços
foram trocados; a lógica é a original. No painel-agentes, o banco, as consultas e as regras também são
fictícios. Cada README traz o problema, a arquitetura e as decisões.

| Projeto | O que resolve | Stack |
| --- | --- | --- |
| [pedidos-por-email](https://github.com/llousss/pedidos-por-email) | Lê os e-mails de pedido de transporte, a IA extrai o pedido e o operador confere antes de gravar no ERP | Python, Flask, API do Gemini, SQL Server |
| [aviso-chegada](https://github.com/llousss/aviso-chegada) | Estadia do início ao fim: o GPS marca a chegada, a espera é contada, o motorista confirma pelo WhatsApp e a cobrança sai calculada para uma pessoa conferir e enviar | T-SQL, Python, Flask, SQL Server |
| [gateway-whatsapp](https://github.com/llousss/gateway-whatsapp) | Porta única do WhatsApp oficial: registra, deduplica e entrega cada mensagem ao sistema certo | Python, Flask, SQLite, WhatsApp Cloud API |
| [painel-servidor](https://github.com/llousss/painel-servidor) | Publica, testa numa cópia isolada, faz backup e vigia 23 sistemas internos; mapeia a rede, os PCs e as impressoras | Python, Flask, WinSW, GitHub Actions |
| [painel-agentes](https://github.com/llousss/painel-agentes) | Perguntas em português respondidas com dados do ERP: o modelo escolhe entre consultas fixas, só de leitura, e nunca escreve SQL | Python, Flask, API do Claude, SQL Server |
| [cadastros-ia](https://github.com/llousss/cadastros-ia) | Foto ou PDF de CNH, documento de veículo ou nota fiscal vira cadastro para revisar, com trava contra nota repetida | Python, API do Gemini, Flask |
| [helpdesk-nfc](https://github.com/llousss/helpdesk-nfc) | Chamado aberto pela etiqueta NFC do equipamento, com agente no Windows, ações assinadas e aviso quando o agente para | Python, Flask, Ed25519 |
| [toledo-retifica](https://github.com/llousss/toledo-retifica) | Gestão de uma retífica com três unidades: ordem de serviço, estoque, financeiro e folha | Flask, SQLAlchemy, MySQL |
| [gerador-pre-fatura](https://github.com/llousss/gerador-pre-fatura) | Planilha de pré-fatura preenchida com fretes, pedágio e taxas do ERP | Python, openpyxl |
| [calculadora-estadia](https://github.com/llousss/calculadora-estadia) | Calcula a cobrança de estadia e gera a planilha | Python |
| [busca-rotas](https://github.com/llousss/busca-rotas) | Procura rotas parecidas entre milhares de itinerários antes de criar uma nova | JavaScript |
| [fotos-armazem](https://github.com/llousss/fotos-armazem) | Fotos da carga tiradas no celular vão para a pasta do servidor, sem cabo | Python, Flask |

### Com o que eu trabalho

Python · Flask · FastAPI · JavaScript · SQL Server (T-SQL) · MySQL · SQLite · SQLAlchemy ·
API do Gemini (Vertex AI) · API do Claude · pytest · GitHub Actions · PyInstaller · serviços do Windows · PowerShell

### Contato

[LinkedIn](https://www.linkedin.com/in/matheus-lima-a83247436/) · matheusgiacomello13@gmail.com ·
[currículo (PDF)](https://matheusggl.pages.dev/curriculo-matheus-lima.pdf)

---

<details>
<summary><b>English</b></summary>

### Matheus Lima

Developer in the IT team of a trucking company in Campinas, Brazil. I integrate the company's ERP with
e-mail and WhatsApp: AI-assisted reading of transport orders, messaging with truck drivers, and the
services that run all of it, with monitoring and tests before every release. Open to opportunities.

**Portfolio with case studies:** [matheusggl.pages.dev/en](https://matheusggl.pages.dev/en/)

The repositories below are anonymized copies of systems I built: names, data and addresses were
replaced; the logic is the original. In painel-agentes, the database, queries and rules are fictional
too. Each README covers the problem, the architecture and the design decisions (in Portuguese).

| Project | What it does | Stack |
| --- | --- | --- |
| [pedidos-por-email](https://github.com/llousss/pedidos-por-email) | Reads transport orders sent by e-mail; an LLM extracts the order and an operator reviews it before it is written to the ERP | Python, Flask, Gemini API, SQL Server |
| [aviso-chegada](https://github.com/llousss/aviso-chegada) | Truck detention end to end: GPS marks the arrival, the wait is counted, the driver confirms on WhatsApp and the bill comes out calculated for a person to review and send | T-SQL, Python, Flask, SQL Server |
| [gateway-whatsapp](https://github.com/llousss/gateway-whatsapp) | Single entry point for the official WhatsApp API: signed webhook, deduplication and routing of each message to the right system | Python, Flask, SQLite, WhatsApp Cloud API |
| [painel-servidor](https://github.com/llousss/painel-servidor) | Deploys, tests on an isolated copy, backs up and monitors 23 internal systems running as Windows services; maps the network, PCs and printers | Python, Flask, WinSW, GitHub Actions |
| [painel-agentes](https://github.com/llousss/painel-agentes) | Questions in plain Portuguese answered with ERP data: the model picks from fixed, read-only queries and never writes SQL | Python, Flask, Claude API, SQL Server |
| [cadastros-ia](https://github.com/llousss/cadastros-ia) | Turns a photo or PDF of a driver's license, vehicle document or invoice into an ERP record for review, with a guard against duplicate invoices | Python, Gemini API, Flask |
| [helpdesk-nfc](https://github.com/llousss/helpdesk-nfc) | Tickets opened from an NFC tag on each device, with a Windows agent running signed actions (Ed25519) and an alert when the agent stops | Python, Flask, Ed25519 |
| [toledo-retifica](https://github.com/llousss/toledo-retifica) | Management system for an engine machine shop with three branches: work orders, stock, finance and payroll | Flask, SQLAlchemy, MySQL |

**Tech:** Python · Flask · FastAPI · JavaScript · SQL Server (T-SQL) · MySQL · SQLite · SQLAlchemy ·
Gemini API (Vertex AI) · Claude API · pytest · GitHub Actions · PyInstaller · Windows services · PowerShell

</details>
