# theHarvester — Guia de Instalação e Uso

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python)
![OSINT](https://img.shields.io/badge/Category-OSINT-red)
![Linux](https://img.shields.io/badge/Platform-Linux-black?logo=linux)
![License](https://img.shields.io/badge/License-See%20Repository-green)

## Sobre o projeto

O **theHarvester** é uma ferramenta de OSINT (Open Source Intelligence) utilizada para coletar informações públicas relacionadas a domínios e organizações.

É utilizada em reconhecimento de segurança, Pentest e investigação de exposição de informações.

### Informações que podem ser coletadas

- E-mails públicos.
- Subdomínios.
- Endereços IP.
- Hosts.
- URLs.
- Informações de infraestrutura.
- Registros de certificados digitais.

**Repositório oficial:** https://github.com/laramies/theHarvester

---

## 1. Instalação no Arch Linux

### Instalar dependências

```bash
sudo pacman -S git uv
```

### Clonar o repositório

```bash
git clone https://github.com/laramies/theHarvester.git
```

### Entrar na pasta

```bash
cd theHarvester
```

### Instalar as dependências Python

```bash
uv sync
```

### Verificar a instalação

```bash
uv run theHarvester -h
```

---

## 2. Entendendo os parâmetros

| Parâmetro | Função |
|---|---|
| `-d` | Define o domínio pesquisado |
| `-b` | Seleciona as fontes de pesquisa |
| `-l` | Limita a quantidade de resultados |
| `-S` | Define o início da paginação |
| `-j` | Define a concorrência |
| `-f` | Exporta os resultados |
| `-r` | Realiza resolução DNS |
| `-n` | Consulta DNS reverso |
| `-c` | Ativa brute force DNS |
| `-s` | Enriquece resultados com Shodan |
| `-t` | Verifica possíveis subdomain takeovers |
| `-a` | Pesquisa caminhos de API |
| `-w` | Define uma wordlist para pesquisa de APIs |
| `-q` | Modo silencioso |

Consulte sempre `-h` para verificar os parâmetros disponíveis na versão instalada.

---

## 3. Fontes de pesquisa

### crt.sh

Serviço de consulta de certificados digitais SSL/TLS e registros Certificate Transparency.

Site: https://crt.sh/

Exemplo:

```bash
uv run theHarvester -d exemplo.com -b crtsh
```

### CertSpotter

Fonte de informações sobre certificados digitais.

Exemplo:

```bash
uv run theHarvester -d exemplo.com -b certspotter
```

### Combinar fontes

```bash
uv run theHarvester -d exemplo.com -b crtsh,certspotter
```

---

## 4. Comandos de reconhecimento

### Pesquisa de subdomínios

```bash
uv run theHarvester -d exemplo.com -b crtsh
```

### Limitar resultados

```bash
uv run theHarvester -d exemplo.com -b crtsh -l 100
```

### Controlar concorrência

```bash
uv run theHarvester -d exemplo.com -b crtsh -j 5
```

### Resolver subdomínios via DNS

```bash
uv run theHarvester -d exemplo.com -b crtsh -r
```

### Utilizar resolvedores específicos

```bash
uv run theHarvester -d exemplo.com -b crtsh -r 1.1.1.1,8.8.8.8
```

### Brute force DNS

```bash
uv run theHarvester -d exemplo.com -b crtsh -c
```

### DNS reverso

```bash
uv run theHarvester -d exemplo.com -b crtsh -n
```

---

## 5. Consultas diretas ao crt.sh

Também é possível consultar o crt.sh utilizando curl.

### Consultar certificados

```bash
curl -s "https://crt.sh/?q=exemplo.com&output=json"
```

### Pesquisar subdomínios

```bash
curl -s "https://crt.sh/?q=%25.exemplo.com&output=json"
```

### Exibir nomes únicos

```bash
curl -s "https://crt.sh/?q=%25.exemplo.com&output=json" |
jq -r '.[].name_value' |
sort -u
```

### Consultar certificados não expirados

```bash
curl -s "https://crt.sh/?q=%25.exemplo.com&output=json&exclude=expired"
```

Instalar jq:

```bash
sudo pacman -S jq
```

---

## 6. Análise de infraestrutura

### Enriquecimento com Shodan

```bash
uv run theHarvester -d exemplo.com -b crtsh -r -s
```

Requer configuração de acesso à API do Shodan, conforme a versão instalada.

### Verificação de possíveis subdomain takeovers

```bash
uv run theHarvester -d exemplo.com -b crtsh -t
```

### Pesquisa de caminhos de API

```bash
uv run theHarvester -d exemplo.com -a -w wordlist.txt
```

### Screenshots

```bash
uv run playwright install chromium
```

```bash
uv run theHarvester -d exemplo.com -b crtsh --screenshot screenshots
```

---

## 7. Exportação de relatórios

### Salvar resultados

```bash
uv run theHarvester -d exemplo.com -b crtsh,certspotter -f relatorio
```

### Consultar ferramenta de relatórios

```bash
uv run harvest-report --help
```

---

## 8. Fluxo de reconhecimento OSINT

```text
        DOMÍNIO
           |
           v
      theHarvester
           |
           v
    Fontes de pesquisa
           |
           v
         crt.sh
           |
           v
    Subdomínios encontrados
           |
           v
       Resolução DNS
           |
           v
    Análise de infraestrutura
           |
           v
       Relatório OSINT
```

---

## 9. Conceitos importantes

| Conceito | Significado |
|---|---|
| OSINT | Inteligência baseada em fontes abertas |
| DNS | Sistema de nomes de domínio |
| Subdomínio | Nome subordinado a um domínio |
| SSL/TLS | Protocolos de proteção de comunicação |
| Certificate Transparency | Registro público de certificados |
| API | Interface de programação de aplicações |
| Reconhecimento | Etapa de coleta de informações |

---

## 10. Segurança e uso responsável

Utilize o theHarvester somente em domínios próprios, laboratórios ou ambientes cujo reconhecimento tenha sido autorizado.

Encontrar um subdomínio não significa que ele esteja ativo ou vulnerável.

A coleta de informações públicas deve respeitar o escopo autorizado e as regras aplicáveis.

---

## Referências

- [theHarvester — GitHub](https://github.com/laramies/theHarvester)
- [crt.sh](https://crt.sh/)
- [Certificate Transparency](https://certificate.transparency.dev/)
- [Arch Linux](https://archlinux.org/)
- [Shodan](https://www.shodan.io/)

---

**Projeto de estudo:** OSINT, Python e Segurança da Informação.

**Autor:** DeathCode
