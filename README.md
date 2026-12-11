# CLP-to-Cloud & OEE Monitor

Ferramenta web que demonstra a ponte **OT → IT** da Indústria 4.0: pega sinais brutos de um CLP (0–27648), códigos de status/alarme, tempo de ciclo e contagem de peças, trata os dados, converte para unidades de engenharia, calcula **Disponibilidade, Performance, Qualidade, OEE, MTTR, MTBF** e gera um resumo pronto para o **DDS** (Diálogo Diário de Segurança/Shift meeting).

> **Projeto de estudo prático, desenvolvido de forma autônoma com apoio de IA.**
> Todos os dados de demonstração são **simulados**. Não há dados pessoais, de empresas ou de equipamentos reais. O processamento ocorre 100% no navegador: nada é enviado a servidor algum.

## Como usar

1. Abra `index.html` no navegador (duplo clique; não precisa de servidor, internet ou instalação).
2. Clique em **▶ Carregar Simulação de Linha Industrial**, ou envie seu próprio **CSV** (ou arraste o arquivo).
3. Navegue pelas abas: Visão Geral · Paradas & Diagnóstico · Dados OT→IT · Consultas SQL · Relatório DDS · Configuração.
4. Use **⬇ Baixar CSV de exemplo** para ver o formato, edite e reenvie.

### Formato do CSV

| Coluna (aliases em PT/EN aceitos) | Descrição |
|---|---|
| `timestamp` | Data/hora (`2026-12-11 06:00:00` ou `11/12/2026 06:00`) |
| `temp_raw`, `pressure_raw`, `current_raw` | Valor bruto do módulo analógico (0–27648) |
| `plc_status` | 1 Produzindo · 2 Falha · 3 Setup · 4 Sem material · 5 Parada planejada |
| `alarm_code` | Código numérico do alarme do CLP (0 = sem alarme) |
| `cycle_time_s` | Tempo de ciclo médio da amostra (s) |
| `good_parts`, `scrap_parts` | Peças boas e refugo na amostra |

Aceita separador `,` ou `;`, decimal com vírgula e cabeçalhos como `temperatura`, `pecas_boas`, `refugo`, `alarme`, etc. Colunas ausentes geram aviso e são tratadas como ausentes.

## Arquitetura

```
CLP / Historiador ──CSV──▶  Parser  ▶  Validação de faixa  ▶  Filtro de picos + interpolação
                                                │
                       Escalonamento (NORM_X/SCALE_X) ◀───────┘
                                                │
        Dicionário de falhas ─▶ Eventos de parada ─▶ KPIs (A, P, Q, OEE, MTTR, MTBF, Pareto)
                                                │
              Tabelas `leituras` e `paradas` ─▶ Motor SQL ─▶ Gráficos · DDS · Export CSV
```

Arquivo único `index.html` com duas partes: **ENGINE** (lógica pura, sem DOM, testável em Node) e **UI** (renderização, gráficos em `<canvas>`, eventos). Sem bibliotecas externas, sem build.

## Premissas técnicas

- **Escalonamento:** `valor = mín + bruto/27648 × (máx − mín)` (equivalente a `NORM_X` + `SCALE_X` no TIA Portal; a aba *Dados OT→IT* gera o SCL correspondente).
- **Faixa válida:** −4864 a 32511 (underrange/overrange Siemens). 32767/−32768/vazio = rompimento de fio ou falha de leitura. Entre 27648 e 32511 o valor é mantido e sinalizado como `SOBREFAIXA`.
- **Picos:** ponto descartado se desviar da mediana da janela de 5 amostras mais que X% da faixa do sensor (padrão 25%); substituído por interpolação linear. Depois, média móvel configurável.
- **Tempo planejado** = todas as amostras exceto status 5. **Disponibilidade** = tempo em RUN ÷ tempo planejado (falhas, setups e falta de material contam como parada).
- **Performance** = (peças totais × ciclo ideal) ÷ tempo em RUN, limitada a 100%. **Qualidade** = boas ÷ totais. **OEE** = A × P × Q.
- **MTTR** = duração média das paradas por falha (status 2). **MTBF** = tempo em RUN ÷ nº de falhas.
- **Sinais precursores:** para cada falha, o app olha os 20 min anteriores e avisa se algum canal passou do limite (ex.: corrente subindo antes de um travamento).
- O dicionário de falhas e os limites são **exemplos didáticos**; em campo devem refletir o manual da máquina e o banco de alarmes do CLP.

## Motor SQL

Subconjunto de SQL somente leitura: `SELECT [DISTINCT]`, `WHERE` (`AND/OR/NOT`, `LIKE`, `IN`, `BETWEEN`, `IS NULL`), `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`; funções `COUNT, SUM, AVG, MIN, MAX, ROUND, ABS, UPPER, LOWER, LENGTH, COALESCE`. Sem `JOIN`/subconsultas. Tabelas: `leituras` e `paradas`.

## Limitações

Não substitui MES/historiador. Para uso real: validar ciclo ideal, limites e dicionário com engenharia e manutenção, tratar fusos/horário de verão e volumes maiores (o app foi pensado para turnos de algumas milhares de linhas).

## Publicar gratuitamente

**Opção A — GitHub Pages (recomendada para portfólio)**
1. Crie um repositório público (ex.: `clp-to-cloud-oee-monitor`) e envie `index.html` e `README.md`.
2. *Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save*.
3. Em ~1 min o site fica em `https://SEU-USUARIO.github.io/clp-to-cloud-oee-monitor/`.

**Opção B — Netlify Drop (30 segundos, sem conta Git):** acesse `app.netlify.com/drop` e arraste a pasta com `index.html`.

**Opção C — Cloudflare Pages / Vercel:** importe o repositório; sem build command e com a raiz como diretório de saída.

> Use um usuário/repositório sem dados pessoais sensíveis (sem endereço, telefone, documentos ou nome de empregadores em commits e no README).

## Roteiro de demo de 60–90 s para o LinkedIn

1. **Gancho (0–5 s):** "Do sinal 0–27648 do CLP até o OEE do turno, em 1 clique."
2. **Simulação (5–15 s):** clique em *Carregar Simulação*; mostre os KPIs e a linha do tempo.
3. **OT→IT (15–35 s):** aba *Dados OT→IT*: mostre leituras 32767 corrigidas e o SCL equivalente; no gráfico, passe o mouse sobre o ponto vermelho.
4. **Diagnóstico (35–50 s):** aba *Paradas*: código → causa provável → ação. Destaque o **sinal precursor** (corrente/temperatura subindo antes da falha).
5. **SQL (50–65 s):** execute "Top causas de parada" e "Refugo por hora".
6. **Fechamento (65–85 s):** aba *Relatório DDS*, *Copiar texto*. Diga que é um estudo prático autônomo com apoio de IA e dados simulados.

**Como gravar:** Windows `Win+G` (Xbox Game Bar) ou `Win+Alt+R`; macOS `Cmd+Shift+5`; ou OBS Studio / Loom (grátis). Grave só a aba do navegador, zoom 110–125%, 1080p, sem abas pessoais visíveis. Legendas: CapCut ou o editor do próprio LinkedIn.

**Texto sugerido para o post:**
> Construí um estudo prático que liga a lógica do CLP (escalonamento 0–27648, SCL, códigos de falha) ao mundo de dados: limpeza, SQL, OEE/MTTR e resumo de DDS, tudo rodando no navegador. Projeto autônomo com apoio de IA, com dados 100% simulados. Teste aqui: [link] · Código: [link]. Feedback de quem vive chão de fábrica é muito bem-vindo. #Indústria40 #Automação #OEE #IntegraçãoOTIT #CLP #Python #SQL
