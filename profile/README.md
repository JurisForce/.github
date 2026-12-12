<p align="center">
  <a href="https://jurisforce.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-full-white.png">
      <img src="assets/logo-full-navy.png" alt="JurisForce" width="300">
    </picture>
  </a>
</p>

<p align="center">
  <b>O sistema operacional do caso jurídico.</b><br>
  E um acervo jurídico brasileiro aberto, com 44,5 milhões de decisões, leis, precedentes e enunciados, a fonte oficial
  preservada e atualização todos os dias.
</p>

<p align="center">
  <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><img alt="Decisões judiciais" src="https://img.shields.io/badge/decis%C3%B5es-44%2C5%20mi-004FFD"></a>
  <a href="https://github.com/JurisForce/acervo-juridico-brasileiro"><img alt="Normas" src="https://img.shields.io/badge/normas-1%2C2%20mi-004FFD"></a>
  <a href="https://github.com/JurisForce/jurisforce-precedentes-vinculantes"><img alt="Precedentes" src="https://img.shields.io/badge/precedentes-17%20mil-0A1128"></a>
  <a href="https://github.com/JurisForce/jurisforce-enunciados-juridicos"><img alt="Enunciados" src="https://img.shields.io/badge/enunciados-29%20mil-0A1128"></a>
  <img alt="Atualização diária" src="https://img.shields.io/badge/atualiza%C3%A7%C3%A3o-di%C3%A1ria-00C49A">
  <img alt="Licença CC BY-NC 4.0" src="https://img.shields.io/badge/licen%C3%A7a-CC%20BY--NC%204.0-555">
</p>

<p align="center">
  <a href="#dados-jurídicos-abertos">Dados abertos</a> ·
  <a href="#comece-em-60-segundos">Comece em 60 s</a> ·
  <a href="#por-que-confiar">Por que confiar</a> ·
  <a href="#a-plataforma">A plataforma</a> ·
  <a href="#engenharia">Engenharia</a> ·
  <a href="https://jurisforce.com.br">jurisforce.com.br</a>
</p>

<p align="center">
  <a href="https://github.com/JurisForce/acervo-juridico-brasileiro">
    <img src="https://raw.githubusercontent.com/JurisForce/acervo-juridico-brasileiro/main/.github/assets/acervo.svg" alt="Acervo Jurídico Brasileiro em números, atualizado diariamente" width="900">
  </a>
</p>

---

## O advogado virou a ponte entre vinte portais

Súmula num site, tema repetitivo em outro, lei estadual num diário oficial, acórdão num PDF sem busca. Quem advoga,
pesquisa ou constrói IA para o Direito no Brasil gasta mais tempo **achando** o material do que **usando** o material.

A JurisForce inverteu essa conta: reunimos o que é público, organizamos num formato único e mantivemos em cada registro o
caminho de volta até a fonte oficial. E abrimos tudo.

> **Nossa missão:** simplificar a advocacia, democratizar o acesso à Inteligência Artificial e ajudar os advogados a
> alcançarem o ápice de suas carreiras.

## Dados jurídicos abertos

Seis repositórios públicos. Escolha pelo que você precisa hoje:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/JurisForce/acervo-juridico-brasileiro">Acervo Jurídico Brasileiro</a></h3>
      <b>44,5 mi de decisões · 1,2 mi de normas</b><br>
      O acervo completo: decisões de 2º grau e tribunais superiores de 79 tribunais e órgãos, legislação federal,
      estadual e municipal, precedentes e enunciados. Publica só o que mudou, todos os dias.<br>
      <sub>Para jurimetria, bases de pesquisa e treinamento de modelos.</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/JurisForce/jurisforce-vade-mecum">Vade Mecum</a></h3>
      <b>CF/88 + 44 códigos e leis · 11.369 dispositivos</b><br>
      Artigo por artigo, com o <b>Antes e Depois</b> de cada alteração legislativa e explicação prática, monitorado
      diariamente no Planalto. Inclui a Reforma Tributária (LC 214/2025) e a Lei 14.133/2021.<br>
      <sub>Para RAG, agentes de IA e consulta rápida.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/JurisForce/jurisforce-precedentes-vinculantes">Precedentes Vinculantes</a></h3>
      <b>17.268 precedentes de 68 tribunais</b><br>
      Súmulas, súmulas vinculantes, repercussão geral, repetitivos, IRDR, IAC e OJs. 100% com tese ou questão
      jurídica: nenhuma casca vazia.<br>
      <sub>Para fundamentar peça e conferir tese vigente.</sub>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/JurisForce/jurisforce-enunciados-juridicos">Enunciados Jurídicos</a></h3>
      <b>29.475 enunciados</b><br>
      Jornadas do CJF, ENFAM, FONAJE, PGFN e TCU, saneados, sem duplicatas e com URL oficial em todos os registros.<br>
      <sub>Para doutrina institucional e licitações.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/JurisForce/jurisforce-tpu-cnj">TPU do CNJ</a></h3>
      <b>8.844 itens · 4 tabelas</b><br>
      Classes, Assuntos, Movimentos e Documentos oficiais (Resolução CNJ nº 46/2007) com a hierarquia reconstruída,
      em JSONL.gz e CSV.<br>
      <sub>Para quem integra com PJe, eproc, e-SAJ e Projudi.</sub>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/JurisForce/jurisforce-acervo-starter">Acervo Starter</a></h3>
      <b>Amostra de ~3 MB · JSON Schemas 2020-12</b><br>
      Exemplos prontos em DuckDB, Python e RAG, índice dos Releases e a especificação do
      <b>JurisForce Legal Benchmark BR</b> para avaliar LLMs jurídicos.<br>
      <sub>Para começar sem baixar 28 GiB.</sub>
    </td>
  </tr>
</table>

## Comece em 60 segundos

```bash
git clone https://github.com/JurisForce/jurisforce-acervo-starter
cd jurisforce-acervo-starter
python exemplos/03_validar_amostra.py
python exemplos/02_busca_ancorada_rag.py "nepotismo"
```

Quer o artigo 5º da Constituição em uma linha? No [Vade Mecum](https://github.com/JurisForce/jurisforce-vade-mecum):

```python
import json
cf = json.load(open("normas/constituicao-federal-1988.json", encoding="utf-8"))
print(next(d for d in cf["dispositivos"] if d["artigo_normalizado"] == "5")["texto"][:300])
```

## Por que confiar

- **Fonte oficial em cada registro.** Ementa, enunciado e texto de norma entram literais, com o link da origem:
  tribunais superiores, TRFs, TJs, TRTs, CJF, ENFAM, TCU, CNJ e Senado Federal.
- **Nada inventado.** Data ausente fica vazia. Nenhum texto gerado por IA entra como dado oficial.
- **ID próprio e estável.** Cada registro tem um ID JurisForce que não muda entre atualizações, para citar, cruzar e
  versionar sem retrabalho.
- **Transparência sobre o que falta.** A cobertura por tribunal e UF está em
  [`COVERAGE.md`](https://github.com/JurisForce/jurisforce-acervo-starter/blob/main/COVERAGE.md). Processos em segredo
  de justiça não entram.

## Este acervo também é seu

Se você advoga, estuda jurimetria, monta a base de pesquisa do escritório ou constrói IA para o Direito, comece por
aqui. Três jeitos de participar:

- **Dê uma ⭐ nos repositórios que você usar**: é o que faz outras pessoas os encontrarem.
- **Abra uma issue** quando achar um dado errado ou uma fonte oficial que falta.
- **Cite** *"Acervo Jurídico Brasileiro, JurisForce"* no seu trabalho (cada repositório tem `CITATION.cff`).

## A plataforma

Os dados abertos são uma das bases da JurisForce, o sistema operacional do caso jurídico: casos, estratégia, prazos,
equipe, financeiro e pesquisa no mesmo fluxo, com o contexto preservado do começo ao próximo passo.
**A tecnologia assiste; o advogado decide.**

| Área | O que você faz |
| --- | --- |
| Operação | Gerencie casos, clientes, prazos e agenda. Acompanhe processos e publicações. |
| Estratégia | Pesquise jurisprudência e jurimetria e elabore teses e peças com assistência de IA. |
| Pesquisa | Faça consultas e investigações patrimoniais e visualize vínculos entre pessoas e empresas. |
| Gestão | Organize as finanças e a equipe do escritório e faça cálculos jurídicos. |

<p align="center">
  <a href="https://jurisforce.com.br">
    <img src="assets/landing-jurisforce.png" alt="Página inicial da JurisForce" width="860">
  </a>
</p>

<p align="center"><a href="https://jurisforce.com.br"><b>Conheça a JurisForce em jurisforce.com.br →</b></a></p>

## Engenharia

O frontend usa React, TypeScript, Vite e Tailwind CSS. A API usa Node.js, Express e MongoDB; os contratos entre frontend
e API são compartilhados com Zod. Os apps iOS e Android usam Capacitor. Os dados abertos saem de um pipeline diário que
coleta, normaliza, deduplica e publica só as partições que mudaram.

### Repositórios e como se conectam

Os links de repositórios privados exigem permissão no GitHub.

| Repositório | Como se conecta à JurisForce |
| --- | --- |
| [JurisForce](https://github.com/JurisForce/JurisForce) | Monorepo principal: aplicação web, apps iOS e Android, API e contratos compartilhados. |
| [acervo-juridico-brasileiro](https://github.com/JurisForce/acervo-juridico-brasileiro) e os 5 satélites acima | Dados jurídicos abertos (públicos). Servem de base para a pesquisa da plataforma e ficam disponíveis para a comunidade. |
| [JurisForce-osint-workers](https://github.com/JurisForce/JurisForce-osint-workers) | Serviço separado de investigação em fontes abertas. Quando configurado, recebe tarefas autorizadas da API principal por HTTP autenticado, sem acesso direto ao banco da aplicação. |
| [jurissync-app](https://github.com/JurisForce/jurissync-app) | Origem do JurisIntel, serviço de pesquisa e análise em FastAPI. A aplicação conversa com o JurisIntel pela API principal, não por um portal separado no navegador. |
| [jurisforce-consultas-workers](https://github.com/JurisForce/jurisforce-consultas-workers) | Catálogo e serviço de consultas públicas. Compartilha parte dos catálogos versionados com a aplicação. |
| [jurisforce-consulta-placa](https://github.com/JurisForce/jurisforce-consulta-placa) | Ferramenta autônoma de consulta por placa. Não é o serviço de consulta veicular oficial chamado pela API principal. |
| [jurisforcex-extension](https://github.com/JurisForce/jurisforcex-extension) | Extensão complementar do navegador para sincronização de processos e importações. Envia os dados a um backend configurável e inclui um receptor de referência. |
| [jurisforce-mcp-teste](https://github.com/JurisForce/jurisforce-mcp-teste) | Ambiente separado para validar o conector MCP, fora do fluxo da aplicação principal. |
| [docs](https://github.com/JurisForce/docs) e [whoami-knowledge](https://github.com/JurisForce/whoami-knowledge) | Documentação de projeto e guias internos de operação, sem dependência em tempo de execução. |

### Fluxo da aplicação

As setas mostram as chamadas em tempo de execução. O MongoDB é o banco da aplicação; JurisIntel, workers OSINT e
consulta veicular são integrações configuráveis.

```mermaid
flowchart TD
    subgraph JF["Monorepo JurisForce"]
        Web["Aplicação web · React / Vite"]
        Mobile["Apps iOS e Android · Capacitor"]
        API["API principal · Node.js / Express"]
    end
    Web --> API
    Mobile --> API
    API --> DB[("MongoDB")]
    API -->|Pesquisa e análise| Intel["JurisIntel · FastAPI"]
    API -->|Tarefas de investigação| OSINT["JurisForce-osint-workers"]
    API -->|Consultas veiculares oficiais| Veiculos["Serviço de consulta veicular"]
    Pipeline["Pipeline diário do acervo"] -->|Publica só o que mudou| Acervo["Repositórios de dados abertos"]
```

<details>
<summary><b>Rodar a aplicação web localmente (equipe)</b></summary>

Com acesso ao repositório da aplicação, Node.js 20, npm e Docker Compose, clone a aplicação e, na raiz, prepare o ambiente:

```sh
npm ci
npm ci --prefix server --include=dev
ln -sfn ../server/node_modules shared/node_modules
cp -n server/.env.example server/.env
```

Em `server/.env`, use um MongoDB local, configure `JWT_ACCESS_SECRET` e `JWT_REFRESH_SECRET` com valores diferentes de
pelo menos 32 caracteres e mantenha `PORT=3001`. Defina `FRONTEND_URL=http://localhost:8090`, inclua essa origem em
`CORS_ORIGINS` e deixe `JURISINTEL_INTERNAL_JWT_SECRET` ausente se não for usar essa integração. Não versione o arquivo
`.env`.

```sh
docker compose up -d mongo
npm run dev --prefix server
```

Em outro terminal, na raiz do repositório:

```sh
API_PROXY_TARGET=http://localhost:3001 npm run dev
```

Abra [http://localhost:8090](http://localhost:8090). Esse ambiente básico não habilita integrações que dependem de
serviços externos.

</details>

## Licença dos dados e LGPD

Os dados abertos são licenciados sob **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br)**; o
código de exemplo, sob MIT. Uso comercial (SaaS, APIs pagas, treinamento de modelos comerciais) tem licença separada,
sob consulta em [jurisforce.com.br/contato](https://jurisforce.com.br/contato). Pedidos de remoção ou correção (LGPD,
arts. 18 e 41) vão pelo mesmo canal, com o ID JurisForce do registro.
