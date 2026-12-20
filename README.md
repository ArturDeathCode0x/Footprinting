<div align="center">

# `>_` FOOTPRINTING & OSINT LABS
**Reconnaissance • Open-Source Intelligence • Attack Surface Mapping**


<p align="center">
  <img src="osint.jpeg" alt="" width="500">
</p>







<p>
  <a href="https://github.com/ArturDeathCode0x">
    <img src="https://img.shields.io/badge/AUTHOR-DeathCode-111111?style=for-the-badge&logo=github&logoColor=white" alt="Author">
  </a>
  <img src="https://img.shields.io/badge/PHASE-RECONNAISSANCE-991B1B?style=for-the-badge" alt="Phase">
  <img src="https://img.shields.io/badge/STATUS-ACTIVE_RESEARCH-D97706?style=for-the-badge" alt="Status">
</p>

<p align="center">
  Repositório técnico dedicado ao estudo prático de <strong>Footprinting</strong> e <strong>OSINT (Open-Source Intelligence)</strong>. Documentação de metodologias, ferramentas e técnicas passivas e semi-passivas para mapeamento de superfície de ataque.
</p>

</div>

---

### `01.` Overview

A fase de **Footprinting** constitui a etapa inicial e mais crítica de uma operação de *Red Team* ou *Penetration Testing*. O objetivo é coletar o máximo de informações públicas e expostas sobre um alvo (domínios, subdomínios, e-mails, credenciais vazadas, tecnologias e históricos de infraestrutura) antes de qualquer interação direta ou invasiva.

Este repositório reúne laboratórios, notas técnicas e casos de uso das principais ferramentas e fontes de inteligência aberta utilizadas no reconhecimento cibernético.

---

### `02.` Repository Architecture

Os módulos estão organizados por ferramenta e vetor de coleta, contendo documentação específica em cada diretório:

| Módulo / Diretório | Vetor de Inteligência | Escopo Técnico |
| :--- | :--- | :--- |
| [`google-hacking/`](./google-hacking) | **Search Engine Dorking** | Uso de operadores avançados de busca (*Google Dorks*) para localizar arquivos sensíveis e painéis expostos. |
| [`Google-hacking-database/`](./Google-hacking-database) | **GHDB Research** | Exploração e catalogação de assinaturas de vulnerabilidades conhecidas via *Exploit-DB GHDB*. |
| [`theHarvester/`](./theHarvester) | **Asset & Email Enumeration** | Coleta automatizada de e-mails, subdomínios, hosts e nomes de funcionários em fontes públicas. |
| [`Hunter-IO/`](./Hunter-IO) | **Corporate Recon** | Mapeamento de padrões de e-mail corporativo e identificação de colaboradores vinculados a um domínio. |
| [`Have-I-Been-Pwned/`](./Have-I-Been-Pwned) | **Breach Intelligence** | Verificação de exposição de credenciais e vazamentos de dados históricos associados ao alvo. |
| [`Wayback-Machine-OSINT/`](./Wayback-Machine-OSINT) | **Historical Web Recon** | Análise de versões arquivadas de aplicações web para descoberta de endpoints antigos e falhas legadas. |
| [`WebCrawler/`](./WebCrawler) | **Automated Mapping** | Rastreamento estruturado de URLs, diretórios, parâmetros e mapeamento da arquitetura web. |

```text
Footprinting/
├── Google-hacking-database/
├── Have-I-Been-Pwned/
├── Hunter-IO/
├── Wayback-Machine-OSINT/
├── WebCrawler/
├── google-hacking/
├── theHarvester/
└── README.md
