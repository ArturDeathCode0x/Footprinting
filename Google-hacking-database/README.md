![Google Hacking Database — DEATHCODE0x](assets/banner.png)

<p align="center">
  <a href="https://github.com/ArturDeathCode0x/Google-Hacking-Database"><img src="https://img.shields.io/badge/GitHub-Repositório-0B1F35?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.exploit-db.com/google-hacking-database"><img src="https://img.shields.io/badge/Ferramenta-Acessar-0878C9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ferramenta"></a>
  <img src="https://img.shields.io/badge/Área-OSINT-123B5D?style=for-the-badge" alt="OSINT">
  <img src="https://img.shields.io/badge/Uso-Ético-087E8B?style=for-the-badge" alt="Uso ético">
</p>

> Coleção organizada de operadores e consultas para pesquisa responsável.

---

# Google Hacking Database

Coleção organizada de operadores e consultas de pesquisa avançada (Google Dorks) para **OSINT passivo e auditorias autorizadas**.

## Objetivo
Documentar formas de localizar informações que já estejam publicamente indexadas, apoiar inventários de exposição e estudar segurança da informação.

## Categorias
- Arquivos públicos e documentos publicados intencionalmente
- Páginas de login e painéis que devem ser revisados pelo proprietário
- Metadados e informações institucionais
- Menções a domínios e subdomínios
- Verificação defensiva de exposição acidental

## Operadores básicos
| Operador | Uso |
|---|---|
| `site:dominio.com` | Restringe a busca a um domínio |
| `filetype:pdf` | Filtra por tipo de arquivo |
| `intitle:termo` | Procura termo no título |
| `inurl:termo` | Procura termo na URL |
| `"frase exata"` | Busca uma expressão exata |

Exemplo seguro: `site:example.com filetype:pdf` — use somente em domínios próprios ou com autorização.

## Metodologia
1. Defina o escopo autorizado.
2. Registre consulta, data e domínio.
3. Valide manualmente os resultados sem tentar acessar áreas restritas.
4. Comunique exposições ao responsável pelo ativo.
5. Não baixe, divulgue ou reutilize dados pessoais ou confidenciais.

## Aviso legal
Material educacional. Utilize apenas em ativos próprios ou com autorização explícita. Não use consultas para obter credenciais, dados pessoais, documentos privados ou contornar controles de acesso.
