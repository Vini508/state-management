# Coletor das medições

Programa que mede as quatro versões da aplicação e calcula a estatística. O procedimento completo, com a justificativa de cada escolha, está descrito no TCC. Os dados da coleta usada no trabalho estão em `results/2026-11-22_1024/` (ver o `README.md` da raiz).

## Requisitos

O coletor foi feito para o Windows, na máquina em que a coleta do TCC rodou.

- **Node.js e npm:** as mesmas versões da aplicação (ver o `README.md` da raiz).
- **Google Chrome**, no caminho fixado em `CHROME_PATH`, no `config.mjs`. A versão usada fica registrada no `ambiente.json` de cada coleta.
- **Python 3**, acessível pelo comando `python` (a coleta do TCC usou o 3.13.3). Na primeira vez, o `npm run analyze` cria um ambiente Python em `C:\tcc-medicao\.venv` e instala sozinho os pacotes de `requirements.txt`.
- **Pasta de trabalho** `C:\tcc-medicao` (`WORK_DIR`, no `config.mjs`). Ela fica fora do OneDrive para a sincronização não interferir nas execuções.

Em outra máquina com Windows, basta ajustar `WORK_DIR` e `CHROME_PATH` no `config.mjs`. Em outro sistema, o `setup`, que usa o `tar.exe` do Windows, e o `analyze`, que procura o Python em `Scripts\python.exe`, precisam de adaptação.

## Como usar

Dentro desta pasta, na ordem:

| Comando | O que faz | Quando |
|---|---|---|
| `npm ci` | Instala as dependências do coletor | Uma vez |
| `npm run setup` | Copia as quatro branches para `C:\tcc-medicao`, instala as dependências de cada uma, gera os builds, mede o pacote, conta o código e cria uma pasta nova em `results/` | Antes de medir |
| `npm run rehearsal` | Ensaio: a coleta com só 2 blocos, numa subpasta `ensaio/`, para conferir que tudo funciona | Antes da coleta |
| `npm run collect` | Coleta completa; se for interrompida, o mesmo comando continua de onde parou | Leva horas (a do TCC, cerca de 9 horas e meia) |
| `npm run verify` | Confere se os dados estão completos e coerentes | Depois da coleta |
| `npm run analyze` | Testes estatísticos, tabelas e gráficos, na subpasta `analise/` | Depois da conferência |
| `npm run inspect -- <versão>` | Serve o build de profiling de uma versão (`context`, `redux`, `zustand` ou `jotai`) para a inspeção manual com o React DevTools | Opcional |

No PowerShell, se a política de execução bloquear o `npm`, use `npm.cmd` no lugar.

- O `setup` mede o que está **commitado** nas branches `main`, `redux`, `zustand` e `jotai`, e não o que está na pasta de trabalho. Os commits medidos ficam registrados no `ambiente.json`.
- Cada `setup` cria uma pasta `results/<data>_<hora>` e a marca como a pasta em uso, no arquivo `.current`, que não vai para o repositório. O `collect`, o `verify` e o `analyze` trabalham sobre essa pasta. Para usar outra, acrescente `-- --dir=<nome da pasta>`.
- Para refazer só a estatística sobre os dados do TCC, sem coletar de novo, use `npm run analyze -- --dir=2026-11-22_1024`. Isso regrava a subpasta `analise/` dessa coleta.
- O `collect` aceita outras opções:
  - `-- --parte=A`, `B` ou `C` roda só uma parte;
  - `-- --completar` acrescenta blocos até todo grupo ter 30 execuções válidas;
  - `-- --smoke` é um teste rápido do coletor, e os números dele não servem para análise.
- O `npm run verify -- --rehearsal` confere os dados do ensaio.

## O que a coleta mede

A coleta tem três partes, rodadas nesta ordem:

| Parte | O que mede | Combinações | Build usado | Saída |
|---|---|---|---|---|
| A | A aplicação em funcionamento, com 1.000 sensores | 4 versões × 2 cenários = 8 | profiling | `execucoes.csv` |
| B | O carregamento da página, pelo Lighthouse | 4 versões | produção normal | `lighthouse.csv` |
| C | Extensão de escala: a mesma medição da parte A, só no cenário localizado, com 100, 1.000 e 10.000 sensores | 4 versões × 3 tamanhos = 12 | profiling, um por tamanho | `execucoes.csv`, com `parte` = `C` |

- Cada combinação roda uma vez por **bloco**, e são 31 blocos. Dentro de cada bloco, a ordem das combinações é sorteada com uma semente fixa (`SHUFFLE_SEED`), para que a ordem seja a mesma se a coleta for refeita.
- O bloco 1 é aquecimento da máquina e fica fora da análise. Sobram 30 execuções válidas por grupo.
- Uma execução que falha é registrada como inválida (`valido` = `0`) e tentada de novo uma vez.
- Na coleta do TCC, foram 248 execuções na parte A (8 × 31) e 372 na parte C (12 × 31): as 620 linhas de `execucoes.csv`. A parte B teve 124 rodadas (4 × 31), em `lighthouse.csv`.
- O tamanho do pacote (`pacote.csv`) e as contagens de código (`codigo.csv`) são medidos uma vez só, no `setup`, porque não variam de uma execução para outra.

O `verify` confere, entre outras coisas: 30 execuções válidas por grupo; 2.000 atualizações e pausa automática em todas as execuções; relógio de alta precisão; grade completa e visível; valores finais iguais nas quatro versões; renderizações registradas; cerca de 60 frames por segundo; e a mesma versão do Chrome em tudo.

## Como uma execução funciona

1. **Na aplicação** (`src/measurement.ts` e `src/components/SimulationClock.tsx`): a página é aberta com `?ticks=2000&warmup=200`. As 200 primeiras atualizações são aquecimento e não entram no registro. Nas 2.000 seguintes, o relógio do navegador é lido antes e depois de cada chamada de `tick()`, e a simulação pausa sozinha no fim. O resultado fica em `window.__measurement`.
2. **No coletor** (`medicoes/execucao.mjs`): abre um Chrome novo, sem janela e com perfil limpo, numa tela de 1920 × 1080. Entra na página, escolhe o cenário, mede a memória, clica em Iniciar e lê as métricas do Chrome no início e no fim das atualizações medidas. Depois, lê o registro da página, mede a memória de novo, confere a tela e fecha o Chrome.
3. **Os servidores** (`apoio/servidores.mjs`): os builds de profiling são servidos com isolamento de origem, que dá ao relógio a precisão de 0,005 ms. O build normal, usado pelo Lighthouse, é servido sem esses cabeçalhos, porque eles atrapalham o Lighthouse.
4. **O Lighthouse** (`medicoes/carregamento.mjs`): usa a configuração padrão de desktop, só com a categoria de desempenho, num Chrome novo a cada rodada.
5. **A estatística** (`medicoes/estatistica.py`): Shapiro-Wilk e Levene para escolher o teste, depois ANOVA com Tukey ou Kruskal-Wallis com Dunn. O resumo por hipótese fica em `analise/hipoteses.md`.

## As medidas principais

| Coluna | O que é |
|---|---|
| `tick_medio_ms` | Tempo médio de uma chamada de `tick()`, do início ao retorno. Inclui o trabalho que a técnica de estado faz na hora, mas não a renderização. No Context, o `dispatch` só agenda a mudança, e por isso esse tempo não é comparável com o das bibliotecas |
| `thread_por_atualizacao_ms` | Ocupação da thread principal: o tempo em que o Chrome ficou ocupado durante as atualizações medidas (JavaScript, renderização do React e atualização da tela), dividido pelo número de atualizações. Como inclui a renderização, é a medida que compara o Context com as bibliotecas |
| `renderizacoes`, `render_total_ms`, `render_medio_ms` | Renderizações informadas pelo `<Profiler>` e o tempo gasto nelas |
| `frame_mediana_ms`, `frame_p95_ms`, `frames_atrasados_pct` | Intervalo entre frames. Um frame é atrasado quando passa de 25 ms, um frame e meio a 60 por segundo |
| `tarefas_longas`, `bloqueio_ms` | Tarefas acima de 50 ms e quanto elas passaram desse limite |
| `heap_inicial_mb`, `heap_final_mb` | Memória de JavaScript em uso, medida depois de uma coleta de lixo forçada |
| `relogio_preciso`, `grade_ok`, `pausou`, `cartoes`, `checksum` | Conferências: relógio de alta precisão, grade completa e visível, pausa automática, um cartão por sensor e um resumo dos valores finais, que precisa ser igual nas quatro versões |
| `lcp_ms`, `tbt_ms` (em `lighthouse.csv`) | LCP: quando o maior elemento da página aparece. TBT: quanto a thread principal ficou bloqueada durante o carregamento |

## Pastas

| Pasta ou arquivo | Conteúdo |
|---|---|
| `config.mjs` | Todos os parâmetros: blocos, atualizações, tamanhos da escala, tamanho da janela, caminhos da pasta de trabalho e do Chrome |
| `etapas/` | Um arquivo por comando, na ordem de uso |
| `medicoes/` | O que de fato mede: execução no Chrome, Lighthouse, contagem de código e estatística |
| `apoio/` | Utilitários: conferências dos dados, servidores locais, funções pequenas |
| `results/` | Saída das medições, uma pasta por preparação |

## O que cada medição gera

As hipóteses estão descritas no TCC. Em resumo: a H1 trata da rastreabilidade do Redux ao custo de mais código; a H2, do menor pacote e do menor carregamento do Zustand; e a H3, do menor custo de propagação do Jotai no cenário localizado.

| Arquivo em `medicoes/` | Medidas | Hipótese |
|---|---|---|
| `execucao.mjs` | Tempo de processamento por atualização, ocupação da thread, frames, renderização, memória heap | H3 e complementares |
| `carregamento.mjs` | LCP e TBT | H2 |
| `codigo.mjs` | Linhas de código, itens da API da biblioteca, tamanho do pacote | H1 e H2 |
| `estatistica.py` | Testes estatísticos sobre tudo acima | H1, H2 e H3 |
