# TNS Control Tower — Especificação de Design de Componentes

> **Fonte de verdade** para comportamento visual de componentes nas telas:
> `/monitor-cargas` · `/monitores/alertas-ocorrencias` · `/monitores/tracking-da-viagem` · `/monitores/produtividade`
>
> Escrito em Português BR. Atualizado em: Março 2026.

---

## 1. Tokens Globais

### 1.1 Cores

| Token | Valor | Uso |
|---|---|---|
| **Primária** | `#FF3D03` | Ações primárias, ativo, bordas de foco |
| **Primária hover** | `#E03500` | Hover em botões primários |
| **Primária active** | `#C42F00` | mouseDown em botões primários |
| **Sucesso** | `#16A34A` | Status "No Prazo", "Entregue", severidade Baixa |
| **Atenção** | `#F59E0B` | Status "Em Risco", severidade Alta |
| **Atenção (Escuro)** | `#EA580C` | Variante "alta" para ícones/cards |
| **Erro / Crítica** | `#DC2626` | Status "Atrasado", severidade Crítica, capacidade de time |
| **Info** | `#2563EB` | Séries de meta, severidade Média, Em Trânsito |
| **Roxo projeção** | `#7C3AED` | Projeção secundária (por fila) em gráficos |
| **Texto primário** | `#1A1A1A` | Títulos, valores, corpo principal |
| **Texto secundário** | `#6B7280` | Labels, descrições, texto auxiliar |
| **Texto muted** | `#9CA3AF` | Placeholders, datas, eixos de gráfico |
| **Borda padrão** | `#E5E7EB` | Inputs, cards, tabelas, separadores |
| **Borda hover** | `#D1D5DB` | Hover em cards inativos |
| **Fundo neutro** | `#F5F5F5` | Hover em botões secundários, badges inativos |
| **Fundo card** | `#FFFFFF` | Cards, modais, inputs |
| **Fundo sutil** | `#F9FAFB` | Linhas de tabela, variante cancelada |
| **Fundo alerta card** | `#FFFBF9` | Cards de alerta de produtividade (bg) |
| **Borda alerta card** | `#FFD4C2` | Cards de alerta de produtividade (border) |
| **Botão mais filtros** | `#606774` | Background do BotaoMaisFiltros inativo |

> ⚠️ **Regra absoluta:** Nunca utilizar preto puro `#000000`. O contraste máximo é `#1A1A1A`.

### 1.2 Fundos semânticos por severidade/status

| Severidade/Status | Background | Texto |
|---|---|---|
| Crítica | `#FEF2F2` | `#DC2626` |
| Alta | `#FFFBEB` | `#F59E0B` |
| Média | `#EFF6FF` | `#2563EB` |
| Baixa | `#F0FDF4` | `#16A34A` |
| Atrasado | `#FEF2F2` | `#DC2626` |
| Em Risco | `#FFFBEB` | `#F59E0B` |
| No Prazo | `#F0FDF4` | `#16A34A` |

### 1.3 Tipografia

| Família | Pesos | Uso |
|---|---|---|
| **Barlow** | 300, 500, 600 | Títulos de seção (TituloSecaoPadrao), títulos de drawer, valores de card (28px 500) |
| **Open Sans** | 400, 500, 600, 700 | Corpo, botões, formulários, labels de filtro, células de tabela, eixos de gráfico |

> ⚠️ **Regra absoluta:** Nunca utilizar JetBrains Mono ou qualquer fonte monospace.

**Tamanhos recorrentes:**

| Contexto | Tamanho | Peso | Família |
|---|---|---|---|
| Título de seção (padrão) | 24px (1.5rem) | 300 | Barlow |
| Título de seção (accent) | 18px | 600 | Barlow |
| Valor de card indicador | 28px | 500 | Barlow |
| Corpo / células de tabela | 14px | 400/600 | Open Sans |
| Label de filtro | 13px | 500 | Open Sans |
| Badge/chip de status | 11px | 600 | Open Sans |
| Eixos de gráfico | 11px | 400 | Open Sans |
| Label de evento (gráfico) | 9px | 500 | Open Sans |
| Placeholder/muted text | 13px | 400 | Open Sans |

### 1.4 Espaçamentos

Escala base de 4px: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64px`

| Contexto | Valor |
|---|---|
| Gap entre cards de indicador | 12px |
| Gap entre seções de página | 24px |
| Padding lateral de página | 24px |
| Padding interno de card | 12–16px |
| Padding interno de bottom-sheet | 40px (topo/lateral), 32px (inferior) |
| Gap entre filtros na barra | 8px |

### 1.5 Border-radius

| Elemento | Valor |
|---|---|
| Badge / chip de status | 4px |
| Input / botão | 8px |
| Card | 12px |
| Modal / bottom-sheet | 16px (topo) |
| Pill / chip de período | 20px |
| SwitchView | 6px |

### 1.6 Sombras

| Token | Valor | Uso |
|---|---|---|
| **Sutil** | `0 1px 3px rgba(0,0,0,0.06)` | Cards em repouso, inputs |
| **Card hover** | `0 2px 4px rgba(0,0,0,0.04), 0 4px 8px rgba(0,0,0,0.05)` | Cards de indicador no hover e ativo |
| **Hover alerta** | `0 4px 12px rgba(0,0,0,0.08)` | Cards de alerta/indicador no hover (inativo) |
| **Bottom-sheet** | `0 -4px 24px rgba(0,0,0,0.12), 0 -1px 6px rgba(0,0,0,0.06)` | Bottom-sheets |

### 1.7 Transições

| Token | Duração | Uso |
|---|---|---|
| **fast** | 150ms | Hover de botões, borda de input, cor de texto |
| **normal** | 200ms | Box-shadow de cards, fechamento de bottom-sheet |
| **slow** | 300ms | Abertura de bottom-sheet (slide-up), sidebar collapse |

> ⚠️ **Regra absoluta:** Nunca utilizar `transition: all`. Transições devem ser explícitas por propriedade (ex: `background-color 150ms ease-in-out`).

---

## 2. Botões

### 2.1 BotaoPrimario

| Propriedade | Valor |
|---|---|
| Fonte | Open Sans 500, 14px |
| Padding | 8px 16px |
| Border-radius | 8px |
| Background default | `#FF3D03` |
| Background hover | `#E03500` |
| Background active | `#C42F00` |
| Cor texto | `#FFFFFF` |
| Background disabled | `#E5E7EB` |
| Cor texto disabled | `#9CA3AF` |
| Cursor disabled | `not-allowed` |
| Borda | nenhuma |
| Transição | `background-color 150ms ease-in-out` |

### 2.2 BotaoSecundario

| Propriedade | Valor |
|---|---|
| Fonte | Open Sans 500, 14px |
| Padding | 8px 16px |
| Border-radius | 8px |
| Background default | `#FFFFFF` |
| Background hover | `#F5F5F5` |
| Background active | `#E5E7EB` |
| Cor texto | `#1A1A1A` |
| Borda | `1.5px solid #E5E7EB` |
| Disabled | `opacity: 0.5`, `cursor: not-allowed` |

### 2.3 BotaoSecundarioSmall (Compacto)

| Propriedade | Valor |
|---|---|
| Padding | 4px 10px |
| Border-radius | 6px |
| Fonte | Open Sans 500, 12px |
| Demais tokens | idênticos ao BotaoSecundario |

### 2.4 BotaoGhost

| Propriedade | Valor |
|---|---|
| Padding | 8px 16px |
| Background | transparente |
| Cor texto default | `#6B7280` |
| Cor texto hover | `#1A1A1A` |
| Disabled | `opacity: 0.4` |

### 2.5 Icon-only (ex: botão fechar, maximizar)

| Propriedade | Valor |
|---|---|
| Dimensão | 36px × 36px |
| Padding | 0 20px (com label) ou centralizado |
| Border | `1.5px solid #E5E7EB` |
| Border-radius | 8px |
| Background | `#FFFFFF` |
| Hover | `background-color: #F5F5F5` |
| Ícone | Lucide, 16px |

> **Regras absolutas:**
> - Sem outline de focus visível (outline: none).
> - Sem mudança de border-color no hover em botões.

---

## 3. Inputs

### 3.1 Input de texto / busca (BuscaGlobal)

| Estado | Background | Borda | Cor texto |
|---|---|---|---|
| Default | `#FFFFFF` | `1.5px solid #E5E7EB` | `#1A1A1A` |
| Focus | `#FFFFFF` | `1.5px solid #FF3D03` | `#1A1A1A` |
| Disabled | — | — | — |

| Propriedade | Valor |
|---|---|
| Altura | 36px |
| Border-radius | 8px |
| Padding | 0 36px (ambos lados — espaço para ícone + clear) |
| Fonte | Open Sans 400, 13px |
| Sombra | `0 1px 3px rgba(0,0,0,0.06)` |
| Placeholder | cor `#9CA3AF` |
| Ícone busca (esquerda) | Lucide Search, 14px, `#9CA3AF`, `pointer-events: none` |
| Botão clear (direita) | Lucide X, 14px, `#9CA3AF`, visível quando `value !== ''` |

### 3.2 Input numérico (ex: meta diária)

| Propriedade | Valor |
|---|---|
| Largura | 72px |
| Altura | 28px |
| Border | `1.5px solid #E5E7EB` |
| Border focus | `#FF3D03` |
| Border-radius | 8px |
| Fonte | Open Sans 500, 12px |
| Texto alinhado | centro |
| Sufixo (label externo) | Open Sans 400, 11px, `#9CA3AF` (ex: "resoluções/dia") |

### 3.3 Date picker

- Componente `FiltroDatas` para range (início/fim).
- Componente `FiltroDataUnica` para data única.
- Trigger: botão com ícone Calendar, mesma altura (36px) e estilo dos seletores.

### 3.4 Select (FiltroSelecaoLonga / FiltroSelecaoCurta)

**Trigger:**

| Propriedade | Valor |
|---|---|
| Altura | 36px |
| Border | `1.5px solid #E5E7EB` |
| Border-radius | 8px |
| Ícone direita | ChevronDown, 14px |
| Fonte label | Open Sans 400, 13px, `#6B7280` |
| Fonte valor selecionado | Open Sans 400, 13px, `#1A1A1A` |
| Badge de contagem (+N) | Open Sans 600, 11px, `#FF3D03` |

**Painel dropdown (via Portal):**

| Propriedade | Valor |
|---|---|
| Max-height | 280px |
| Background | `#FFFFFF` |
| Border | `1px solid #E5E7EB` |
| Border-radius | 8px |
| Sombra | `0 4px 16px rgba(0,0,0,0.10), 0 1px 4px rgba(0,0,0,0.06)` |
| Item height | 36px |
| Item hover | `background: #F9FAFB` |
| Checkbox | Lucide Check, 14px, `#FF3D03` |
| Busca (FiltroSelecaoLonga) | input interno, 36px, ícone Search 14px |

**Rodapé sticky (quando há seleções):**

| Propriedade | Valor |
|---|---|
| Posição | `sticky`, bottom 0 |
| Layout | Contador esquerda ("N selecionados") + Botão "Limpar" direita |
| Botão Limpar | Open Sans 600, 12px, `#FF3D03` |
| Borda inputs | `#cbd5e1` após limpeza |

### 3.5 Toggle (Switch)

- Componente SwitchView: segmented control com borda `1.5px solid #E5E7EB`.
- Altura: 30px.
- Estado ativo: `background: #6B7280`, `color: #FFFFFF`.
- Estado inativo: `background: #FFFFFF`, `color: #6B7280`.
- Border-radius: 6px (container).

---

## 4. Chips e Badges

### 4.1 Chip de filtro rápido (período)

| Estado | Background | Cor | Border |
|---|---|---|---|
| Inativo | `#F5F5F5` | `#6B7280` | nenhuma |
| Ativo | `#FF3D03` | `#FFFFFF` | nenhuma |
| Hover | — | — | — |

| Propriedade | Valor |
|---|---|
| Padding | 4px 14px |
| Border-radius | 20px |
| Fonte | Open Sans 500, 12px |
| Transição | `background-color 150ms, color 150ms` |

### 4.2 Badge de status (StatusChip)

| Propriedade | Valor |
|---|---|
| Padding | 2px 8px |
| Border-radius | 4px |
| Fonte | Open Sans 600, 11px |
| Line-height | 1 |
| Cores | Tabela de severidade/status (seção 1.2) |

### 4.3 Badge numérico (BotaoMaisFiltros)

| Propriedade | Valor |
|---|---|
| Min-width | 20px |
| Height | 20px |
| Padding | 0 6px |
| Border-radius | 10px |
| Background | `#FFFFFF` |
| Cor texto | `#FF3D03` |
| Fonte | Open Sans 700, 12px |

### 4.4 Tag removível (Filter Summary Bar)

- Chip com ícone X (Lucide, 12px).
- Click no X remove o filtro específico.
- A barra só é visível quando existem filtros ativos.

### 4.5 Chip de seleção de período (pill) — Indicadores Produtividade

| Propriedade | Valor |
|---|---|
| Layout | Grid 2+1 (2 em cima, 1 embaixo) |
| Âncora | `marginTop: auto` (base do card) |
| Persistência | localStorage por card |

---

## 5. Cards

### 5.1 Card base

| Propriedade | Valor |
|---|---|
| Background | `#FFFFFF` |
| Border | `1px solid #E5E7EB` |
| Border-radius | 12px |
| Padding | 12px 16px |
| Hover (inativo) | `box-shadow: 0 2px 4px rgba(0,0,0,0.04), 0 4px 8px rgba(0,0,0,0.05)` |
| Transição | `border-color 150ms, box-shadow 200ms, background-color 150ms` |

### 5.2 Card de indicador (CardCategoria — Monitor de Cargas)

| Estado | Background | Border |
|---|---|---|
| Inativo | `#FFFFFF` | `1px solid #E5E7EB` |
| Ativo | `#FFFCFA` | `1px solid #FFAA8A` |

| Propriedade | Valor |
|---|---|
| Ícone container | 36×36px, border-radius 8px, bg por variante |
| Ícone tamanho | 16px |
| Label | Open Sans 500, 13px, `#6B7280` |
| Valor | Barlow 500, 28px, `#1A1A1A` |
| Percentual | Open Sans 400, 12px, `#9CA3AF` |
| Check (ativo) | Lucide Check, 18px, canto superior direito |

**Variantes de cor (ícone + bg):**

| Variante | Background | Cor do ícone |
|---|---|---|
| total | `#EFF6FF` | `#2563EB` |
| sucesso | `#F0FDF4` | `#16A34A` |
| critica | `#FEF2F2` | `#DC2626` |
| alta | `#FFF7ED` | `#EA580C` |
| media | `#F5F5F5` | `#6B7280` |
| emitida | `#F5F5F5` | `#6B7280` |
| em-transito | `#EFF6FF` | `#2563EB` |
| entregue | `#F0FDF4` | `#16A34A` |
| atrasada | `#FFFBEB` | `#F59E0B` |
| ocorrencia | `#FEF2F2` | `#DC2626` |
| cancelada | `#F9FAFB` | `#9CA3AF` |

### 5.3 Card de indicador (CardIndicadorAlerta — Alertas/Ocorrências)

| Estado | Background | Border |
|---|---|---|
| Inativo | `bgDefault` (prop) | `1px solid #E5E7EB` |
| Ativo | `bgAtivo` (prop) | `1.5px solid corSemantica` |
| Hover inativo | — | `box-shadow: 0 4px 12px rgba(0,0,0,0.08)`, `borderColor: #D1D5DB` |

- Check circle (18px) no canto superior direito quando ativo.

### 5.4 Card de alerta/ocorrência (CardEmpilhado)

| Propriedade | Valor |
|---|---|
| Layout | Vertical, empilhado |
| Borda lateral (accent) | 3px solid, cor da severidade |
| Campos exibidos | Código, Tipo, Severidade (chip), Status (chip), Abertura, Responsável |
| Hover | `box-shadow: 0 2px 8px rgba(0,0,0,0.08)` |
| Responsável ausente | ícone UserX, texto "Não atribuída", cor `#D5D8DE` |

### 5.5 Card de fila inteligente (CardListaInteligente)

| Propriedade | Valor |
|---|---|
| Borda lateral | 3px solid, cor da severidade (Crítica `#DC2626`, Alta `#F59E0B`, Média `#2563EB`, Baixa `#16A34A`) |
| Posição numérica | Badge circular na lateral |
| Layout | Idêntico ao CardEmpilhado, com posição de fila |

### 5.6 Card de viagem (CardTracking)

| Propriedade | Valor |
|---|---|
| Layout | Stacked (rótulo acima do valor) em todos os breakpoints |
| Container query | `@container (inline-size >= 280px)` → grid 2 colunas (1fr 1fr) |
| Cabeçalho | ID carga + chip de status (flex row, justify-between) |
| Datas | Formato `DD/MM/YY HH:mm` (ano 2 dígitos) |
| Motorista | Truncado com `title` nativo |
| Transportadora nula | "Não atribuída", cor `#D5D8DE` |
| Hover | `borderColor: #FF3D03` |
| Selecionado | `borderColor: #FF3D03`, `background: #FFFCFA` |

### 5.7 Card de produtividade — Estado da Operação (PainelEstadoOperacao)

| Propriedade | Valor |
|---|---|
| Layout | Grid horizontal de cards "torre" |
| Sem borda lateral colorida | — |
| Valores | Barlow 500, variável por métrica |
| Status geral | Badge com ícone Shield + cor semântica |
| Tooltip | Lucide Info, `aria-hidden="true"`, tooltip padrão |

### 5.8 Card de produtividade — Tendência Acionável (CardTendenciaAcionavel)

| Propriedade | Valor |
|---|---|
| Layout | Flex vertical, `flex: 1`, min-width 0 |
| Variante fluxo | `background: #FFFFFF`, `border: 1px solid #E5E7EB` |
| Variante alerta | `background: #FFFBF9`, `border: 1px solid #FFD4C2` |
| Grid | repeat(4, 1fr), gap 12px, altura uniforme (align-items: stretch) |
| Badge comparativo | Flutuante top-right, ícone trend + delta + valor histórico + label período |
| Seletores de período | Pills em grid 2+1, marginTop auto, persistência localStorage |

### 5.9 Card de analista (CardAnalista)

| Propriedade | Valor |
|---|---|
| Status badge combinado | Cap + SLA → Normal/Atenção/Crítico |
| Cores status | Normal `#16A34A`, Atenção `#F59E0B`, Crítico `#DC2626` |
| Trend pills | TrendingUp/Down + porcentagem |
| Capacidade | Barra de progresso com cores por faixa (≤60% verde, ≤85% âmbar, >85% vermelho) |
| Hover | cursor pointer, role="button", tabIndex 0 |

---

## 6. Filtros

### 6.1 BarraFiltros

| Propriedade | Valor |
|---|---|
| Layout | `flex items-center justify-between` |
| Padding | `px-6 py-4` |
| Gap | 8px entre filtros |
| Elementos | FiltroDatas, FiltroRegiao, FiltroTransportadora, FiltroSelecaoCurta (opcional), BotaoMaisFiltros (direita) |

### 6.2 FiltroSelecaoCurta

- Até 5 itens, sem campo de busca.
- Multi-select com chips Check.
- Painel via portal com posicionamento dinâmico (flip up/down).

### 6.3 FiltroSelecaoLonga

- Mais de 5 itens, com campo de busca interno.
- Lista com checkbox e scroll.
- Rodapé sticky: contador + botão "Limpar".
- Painel max-height: 280px.
- Largura mínima do painel: 280px.

### 6.4 FiltroRegiao

- Single-select.

### 6.5 FiltroTransportadora

- Multi-select com tags inline no trigger.

### 6.6 FiltroSLA

- Operador (≤, ≥, =) + input numérico.

### 6.7 FilterSummaryBar

- Chips removíveis (tag com X).
- Visível apenas quando há filtros ativos. Não exibe estado vazio.

### 6.8 BotaoMaisFiltros

| Propriedade | Valor |
|---|---|
| Altura | 36px |
| Background (sem filtros ativos) | `#606774` |
| Background (com filtros ativos) | `#FF3D03` |
| Border | `1.5px solid` (mesma cor do bg) |
| Ícone | Lucide Funnel, 14px, branco |
| Fonte | Open Sans 500, 14px, branco |
| Badge | Visível quando `activeCount > 0` (seção 4.3) |
| Hover | Escurece bg (sem filtros: `#4F5563`, com: `#E03500`) |
| Estado quando drawer ativo | Sem mudança visual |

### 6.9 DrawerMaisFiltros

| Propriedade | Valor |
|---|---|
| Largura | Dinâmica (responsiva) |
| Sombra | Padrão de drawer |
| Overlay | `rgba(0,0,0,0.40)` |
| Header | Título (Barlow) + botão X |
| Blocos de filtro | Título em uppercase, separador `border-top #F3F4F6` |
| Labels | Open Sans 500, 11px, `#9CA3AF` |
| Footer | "Limpar" (esquerda, BotaoGhost) + "Aplicar" (direita, BotaoPrimario) |
| Draft state | Seleções locais não aplicam até "Aplicar"; fechamento descarta |
| Seção filtros salvos | Integrada ao footer, expansível, persistência localStorage |

---

## 7. Tabela (TabelaModular)

### 7.1 Header

| Propriedade | Valor |
|---|---|
| Posição | Sticky (topo) |
| Fonte | Open Sans 600, texto uppercase |
| Ícones de sort | ChevronUp / ChevronDown |
| Ícone de filtro | Com badge de contagem |
| Background | `#FFFFFF` |
| Borda inferior | `1px solid #E5E7EB` |

### 7.2 Linhas

| Estado | Background |
|---|---|
| Default | `#FFFFFF` |
| Hover | `#F9FAFB` |
| Selecionada | `#FFFCFA` com borda accent |

| Propriedade | Valor |
|---|---|
| Padding | 8px por célula |
| Altura mínima | 40px |

### 7.3 Células especiais

- **Chip de status:** Badge colorido (seção 4.2).
- **Temperatura com alerta:** Ícone AlertTriangle + valor.
- **Datas:** Formato `DD/MM/YYYY HH:mm` ou `DD/MM/YY HH:mm`.
- **Distâncias:** Sufixo "km".

### 7.4 Comportamentos

- Drag de colunas (react-dnd): ícone GripVertical.
- Resize de colunas.
- Scroll horizontal com sticky columns.
- Persistência de configuração de colunas via localStorage (com `columnVersion` para invalidação).

### 7.5 Estados

| Estado | Comportamento |
|---|---|
| Loading | Skeleton rows com `animate-pulse` |
| Empty | Mensagem centralizada |
| Error | Mensagem de erro |
| Filtered-empty | "Nenhum resultado" com sugestão de limpar filtros |

### 7.6 Row dropdown

- Posicionamento no cursor (x, y da posição do clique).
- Guard de text selection (não abre se texto selecionado).
- 5 opções de ação.

### 7.7 Toolbar

| Propriedade | Valor |
|---|---|
| Layout | SwitchView (esquerda) + Contador dinâmico (centro) + Ações (direita) |
| Contador | "X de Y registros" |
| Ações | Colunas (Layers), Maximizar, Exportar (Download) |
| Botão maximizar | Maximize2 / Minimize2, z-index 100 |

---

## 8. Kanban (KanbanAcompanhamento)

### 8.1 ColunaKanban

| Propriedade | Valor |
|---|---|
| Largura | 320px (expandida) |
| Drag-over | Indicador visual de drop zone |
| Edição inline | Input com botão "Confirmar" (visível após 3 caracteres) |
| Scroll | Vertical interno por coluna |
| Coluna "Cargas" | Fixa, não editável, bg `#FAFAFA`, borda `1.5px solid #E5E7EB` |

### 8.2 CardCarga

| Propriedade | Valor |
|---|---|
| Border-radius | 12px |
| Hover | Sombra e indicador visual |
| Ellipsis menu | MoreHorizontal icon |

### 8.3 Botão "Nova coluna"

| Propriedade | Valor |
|---|---|
| Borda | `1.5px dashed #E5E7EB` |
| Texto | Vertical, "Nova coluna" |
| Expansão | Horizontal para 320px no clique |
| Scroll | Automático horizontal para garantir visibilidade |

### 8.4 PainelPersonalizarCard

- Posicionamento fixo à esquerda da viewport.
- Scrollbars horizontais sincronizadas topo/base.

### 8.5 Container

| Propriedade | Valor |
|---|---|
| Altura | `calc(100vh + 180px)` — mínimo 5 cards antes do scroll |
| Gap entre cabeçalho e colunas | 16px |
| Padding topo das colunas | 0px |
| Scroll vertical automático | **Desabilitado** |

---

## 9. Modais e Bottom Sheets

### 9.1 Bottom-sheet (BottomSheet.tsx)

| Propriedade | Valor |
|---|---|
| Posição | `fixed`, bottom 0, left 0, right 0 |
| Width | 100% |
| Max-height | 92vh |
| Border-radius | `16px 16px 0 0` |
| Background | `#FFFFFF` |
| Sombra | `0 -4px 24px rgba(0,0,0,0.12), 0 -1px 6px rgba(0,0,0,0.06)` |
| Scroll | `overflow-y: auto` |
| Padding conteúdo | 0 40px 32px 40px |
| Sem drag handle decorativo | — |

### 9.2 Animações

| Ação | Animação | Duração | Easing |
|---|---|---|---|
| Abertura | `translateY(100%) → translateY(0)` | 300ms | ease-out |
| Fechamento | `translateY(0) → translateY(100%)` | 200ms | ease-in |
| Overlay abertura | `opacity 0 → 1` | 200ms | ease-in-out |
| Overlay fechamento | `opacity 1 → 0` | 150ms | ease-in-out |

### 9.3 Overlay

| Propriedade | Valor |
|---|---|
| Background | `rgba(0,0,0,0.40)` |
| z-index | 9998 |
| Click-to-close | Sim |

### 9.4 Hierarquia de z-index

| Camada | z-index |
|---|---|
| Tabela maximizada | 100 |
| Filtros dropdown (portal) | 101 |
| Drawer lateral | 200 |
| Botão maximizar mapa | 1000 |
| Overlay de modal | 9998 |
| Modal / Bottom-sheet | 9999 |

### 9.5 Scroll lock

- Hook `useLockBodyScroll(locked: boolean)`.
- Aplica `document.body.style.overflow = 'hidden'` quando ativo.
- Limpa ao desmontar.

### 9.6 Header sticky

- Título + botão fechar (X).

### 9.7 Status strip

- Dois badges lado a lado (severidade + status).
- Background transparente.

### 9.8 Skeleton loading

| Propriedade | Valor |
|---|---|
| Estrutura | Mirrors do conteúdo real |
| Animação | `animate-pulse` |
| Delay | 600ms antes de mostrar |

---

## 10. Drawer

### 10.1 Shell

| Propriedade | Valor |
|---|---|
| Largura | Responsiva |
| Sombra | Profunda lateral |
| Overlay | `rgba(0,0,0,0.40)` |
| Animação abertura | Slide da direita |
| Animação fechamento | Slide para a direita |

### 10.2 Header

- Título (Barlow 600) + botão X (canto superior direito).

### 10.3 Blocos de filtro

- Título em uppercase (Open Sans 500, 11px, `#9CA3AF`).
- Separador: `border-top: 1px solid #F3F4F6`.
- Paridade visual entre drawer de Cargas e Alertas.

### 10.4 Footer

| Posição | Elemento |
|---|---|
| Esquerda | "Limpar" (BotaoGhost) |
| Direita | "Aplicar" (BotaoPrimario) |

### 10.5 Draft state

- Seleções são rascunhos locais.
- Não afetam a listagem até "Aplicar".
- Fechamento descarta alterações pendentes.

---

## 11. Tooltips

| Propriedade | Valor |
|---|---|
| Background | `#1A1A1A` |
| Cor texto | `#FFFFFF` |
| Border-radius | 6px |
| Padding | 6px 10px |
| Posicionamento | Acima do trigger por padrão, flip automático se overflow |
| Animação | `opacity 150ms ease-in-out` |
| Trigger | Ícone Lucide (Info, UserX etc.) com `aria-hidden="true"` |
| Fonte | Open Sans 400, 12px |

---

## 12. Gráficos (Recharts)

### 12.1 Paleta de séries

| Série | Cor | StrokeWidth | StrokeDasharray |
|---|---|---|---|
| Realizado | `#2563EB` | 2 | nenhum (sólido) |
| Projeção (principal) | `#FF3D03` | 2.5 | nenhum (sólido) |
| Projeção por fila | `#7C3AED` | 1.5 | `6 3` (tracejado) |
| Capacidade do time | `#DC2626` | 1.5 | `6 3` (tracejado) |
| Meta diária | `#16A34A` | 1.5 | `4 4` (tracejado) |
| Período anterior | `#9CA3AF` opacity 0.5 | — | — |
| Média histórica | `#F59E0B` | — | tracejado |

### 12.2 ReferenceLine "Hoje"

| Propriedade | Valor |
|---|---|
| Stroke | `#9CA3AF` |
| StrokeWidth | 1 |
| StrokeDasharray | `3 3` |
| Label value | "Hoje" |
| Label position | top |
| Label fonte | Open Sans 500, 11px |
| Label cor | `#6B7280` |

### 12.3 ReferenceArea — zonas de fundo

| Zona | Fill | Stroke |
|---|---|---|
| Histórica (antes de "Hoje") | `rgba(0,0,0,0.025)` | nenhum |
| Projeção (depois de "Hoje") | `rgba(255,255,255,0.0)` | nenhum |

### 12.4 Áreas semânticas

| Contexto | Fill |
|---|---|
| Acima do limite (risco) | `rgba(220,38,38, 0.07–0.12)` |
| Abaixo do limite (seguro) | `rgba(22,163,74, 0.06)` |

### 12.5 Grid

| Propriedade | Valor |
|---|---|
| Direção | Horizontal apenas (`vertical={false}`) |
| Stroke | `#F3F4F6` |
| StrokeDasharray | `3 3` |

### 12.6 Eixos

| Propriedade | Valor |
|---|---|
| Fonte | Open Sans 400, 11px |
| Cor | `#9CA3AF` |
| Eixo X: axisLine | `stroke: #E5E7EB` |
| Eixo X: tickLine | `false` |
| Eixo Y: axisLine | `false` |
| Eixo Y: tickLine | `false` |

### 12.7 Tooltip do gráfico

| Propriedade | Valor |
|---|---|
| Background | `#FFFFFF` |
| Border | `1px solid #E5E7EB` |
| Border-radius | 8px |
| Padding | 10px 14px |
| Sombra | `0 2px 8px rgba(0,0,0,0.08)` |
| Título (data) | Open Sans 600, 12px, `#1A1A1A` |
| Itens | Dot colorido (8×8px circle) + nome + valor |

### 12.8 Eventos no gráfico

| Propriedade | Valor |
|---|---|
| ReferenceLine do evento | strokeOpacity 0.4, strokeDasharray `2 2` |
| Label | Open Sans 500, 9px, cor do tipo |
| Ícone manual | Pencil 8px |
| Background do label | cor do tipo + opacidade 0x1F (sistema) ou 0x26 (manual) |

### 12.9 Heatmap

| Escala | Uso | Cores |
|---|---|---|
| Direta | SLA (verde = alto %) | Verde `#16A34A` → Âmbar `#F59E0B` → Vermelho `#DC2626` |
| Invertida | Atrasos (vermelho = alto %) | Vermelho `#DC2626` → Âmbar `#F59E0B` → Verde `#16A34A` |
| Interpolação | Linear entre as faixas |

### 12.10 Legend

| Propriedade | Valor |
|---|---|
| Posição | Bottom, left |
| Padding top | 16px |
| Fonte | Open Sans 400, 11px, `#6B7280` |
| Tipo ícone | Line, 16px |

---

## 13. Timeline

### 13.1 Timeline horizontal (Modal Monitoramento)

| Propriedade | Valor |
|---|---|
| Container | Container query, overflow-x auto |
| Dots conectados | Linha contínua entre dots |
| Etapas | 14 pontos (Início, Coleta, Entrega, Fim) |

### 13.2 Estados dos dots

| Estado | Cor | Efeito |
|---|---|---|
| Realizado | `#16A34A` (verde) | Sólido |
| Em Andamento | `#FF3D03` (laranja) | Pulse animação |
| Previsto | `#FFFFFF` borda `#9CA3AF` | — |
| ETA | `#FFFFFF` borda `#2563EB` | — |
| Atrasado | `#DC2626` (vermelho) | Sólido |

### 13.3 Type badge

| Propriedade | Valor |
|---|---|
| Min-width | 72px |
| Text-align | center |
| Cores | Semânticas por estado |

### 13.4 Step zones (alturas mínimas)

| Zona | Min-height |
|---|---|
| Label | 32px |
| Date | 16px |
| Badge | 20px |

---

## 14. Sistema de Abas

### 14.1 Tab bar

| Propriedade | Valor |
|---|---|
| Border-bottom | `1px solid #E5E7EB` |
| Padding | 0 24px |
| Sticky | Quando aplicável |

### 14.2 Tab item

| Estado | Cor texto | Border-bottom |
|---|---|---|
| Inativo | `#6B7280` | nenhum |
| Ativo | `#FF3D03` | `2px solid #FF3D03` |

| Propriedade | Valor |
|---|---|
| Fonte | Open Sans 600, 13px |

### 14.3 Tab panel

- Sempre aberto, sem colapso.

### 14.4 Keyboard

- Arrow Left/Right navega entre tabs.
- Enter ativa a tab focada.

---

## 15. Acessibilidade

### 15.1 Convenção aria-label

Formato: `[módulo]-[tipo]-[descritor]`

Exemplos:
- `monitor-cargas-barra-filtros`
- `alertas-card-indicador-critica`
- `tracking-botao-maximizar`
- `produtividade-card-analista-01`

### 15.2 Focus

| Propriedade | Valor |
|---|---|
| Outline | `2px solid #FF3D03` |
| Outline-offset | 2px |
| Aplicação | Universal em elementos interativos |

### 15.3 Ícones decorativos

- `aria-hidden="true"` em todos os ícones decorativos.
- Ícones de ação (botões) possuem aria-label no botão pai.

### 15.4 Contadores reativos

- `aria-live="polite"` em regiões com contagem dinâmica (resultados de busca, registros filtrados).

### 15.5 Dialogs

| Propriedade | Valor |
|---|---|
| Role | `dialog` |
| aria-modal | `true` |
| Focus trap | Sim (Tab cycle dentro do modal) |
| Esc | Fecha o dialog |
| Restauração de foco | Foco retorna ao elemento que ativou o modal |

### 15.6 Tabs

| Propriedade | Valor |
|---|---|
| Container | `role="tablist"` |
| Tab | `role="tab"`, `aria-selected` |
| Panel | `role="tabpanel"` |

---

> **Fim do documento.** Qualquer alteração visual deve ser refletida neste arquivo antes da implementação.
