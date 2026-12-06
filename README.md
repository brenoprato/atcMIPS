# ATC-MIPS — Controle de Tráfego Aéreo / Radar de Aproximação de Pista

## 1. Apresentação

- **Produto:** **ATC-MIPS** (*Air Traffic Control* — Controle de Tráfego Aéreo / Radar de Aproximação de Pista)
- **Disciplina:** Arquitetura e Organização de Computadores (ICT-UNIFESP — Profa. Denise Stringhini)
- **Integrantes:**
  - **Breno Porto Pinheiro do Prado | 185196**
  - **José Rubens Freitas Pinheiro | 185232**
  - **Guilherme Bento Ramos | 185226**
  - **Felipe Pereira Silva | 188204**
  - **Luís Fernando Giaquinto Zólio | 185241**

**Objetivo:** Simular um setor de controle de aproximação aérea por turnos em **Terminal ASCII**, desenvolvido em **Assembly MIPS32** para o simulador **MARS**. O usuário atua como controlador de voo responsável por pousar **4 aeronaves** (`VO-101` a `VO-404`) em uma pista única (`1000 ft`, `00 NM`) em até **20 turnos**, sem colisões, invasão da pista sem autorização ou pane seca.

**Principais funcionalidades:**
- Radar 2D ASCII atualizado a cada turno (`4000..1000 ft` × `00..07 NM`) + tabela alinhada de status da frota.
- Controle de voo por aeronave: descida de altitude (`-1000 ft`), espera em órbita (`ORBITA`), autorização de pouso em pista única (`AUTORIZADO`) e arremetida tática (`Dist <= 4 NM`).
- Consumo contínuo de combustível, detecção de pane seca, violação do limite `00 NM`, alerta de proximidade (`[TCAS!]`) e colisão aérea (`[XX]`).
- Leitura segura de entradas via `syscall 8` (sem travamentos de `syscall 5`) e encerramento limpo via `syscall 10`.

---

## 2. Como Executar

- **Arquivo principal:** [src/atc_mips.asm](src/atc_mips.asm)
- **Versão do MARS:** MARS 4.5 ou superior (validado em **MARS 4.6U** com Java).
- **Configurações obrigatórias do MARS:**
  - **Settings → Memory Configuration:** `Default` (segmento `.data` em `0x10010000`).
  - **Delayed Branching:** desativado (padrão do MARS).
  - **Ferramentas externas:** nenhuma (toda a interação ocorre no painel **Run I/O**).

### Passos para iniciar
1. Abra o **MARS** e vá em **File → Open**, selecionando `src/atc_mips.asm`.
2. Confirme **Settings → Memory Configuration → Default**.
3. Pressione **F3** (*Assemble*) e **F5** (*Run*).
4. Interaja digitando as opções no painel **Run I/O** (pressione **Enter** após cada entrada).

### Instruções de interação e regras
- **Legenda do radar:** `[k ]` Voo `k` em aproximação (`APROX`) | `[k@]` Em órbita (`ORBITA`) | `[k*]` Pouso autorizado (`AUTORIZADO`) | `[==]` Pista (`1000ft, 00NM`) | `[kX]`/`[XX]` Acidente individual ou colisão aérea.
- **Menu principal do turno:** `1..4` seleciona voo ativo | `5` avança todos os voos | `0` encerra o programa.
- **Comandos do voo selecionado:**
  - `1` — **Descer (`-1000 ft`):** reduz altitude até o piso de `1000 ft` (sai de `ORBITA` para `APROX`).
  - `2` — **Órbita:** congela ou retoma a aproximação (`DIST`), liberando a pista caso estivesse reservada.
  - `3` — **Autorizar Pouso:** exige `Alt == 1000 ft`, `Dist <= 3 NM` e `Pista == 0` (livre).
  - `4` — **Arremeter:** exige `Dist <= 4 NM`; sobe `+1000 ft` (teto `4000 ft`), libera a pista e reposiciona o voo em `06 NM` após o turno.
  - `0` — **Voltar** ao menu principal (sem gastar turno).
- **Regras do turno:** cada voo ativo consome `-1` de combustível e avança `-1 NM` (exceto em `ORBITA`). Cruzar `00 NM` sem `AUTORIZADO` + `1000 ft`, zerar combustível no ar ou ocupar a mesma célula que outro voo causa **ACIDENTE**. Dois voos na mesma altitude com `|ΔDist| == 1` disparam **`[TCAS!]`**.

---

## 3. Organização do Código

Todo o código está em [src/atc_mips.asm](src/atc_mips.asm) (**661 linhas totais**). Pelo critério do enunciado (1 instrução por linha em `.text`, contando pseudoinstruções como 1 e excluindo linhas vazias, comentários, rótulos isolados, diretivas e `.data`), o programa possui **434 linhas úteis de instruções MIPS** (mínimo exigido: `100`).

### Estruturas de dados (`.data` a partir de `0x10010000`)

| Rótulo | Tamanho | Estrutura | Descrição |
| :--- | :---: | :--- | :--- |
| `fleet_matrix` | `80 B` | `4 × 5` words (`20 B/voo`) | Matriz contígua: `+0: ID`, `+4: ALT`, `+8: DIST`, `+12: FUEL`, `+16: STATE (0..4)`. |
| `state_names` / `end_messages` | `36 B` | `5` + `4` ponteiros (`.word`) | Lookup tables de strings para nomes de estado na tabela e mensagens finais. |
| Variáveis globais | `16 B` | `4` words | `turn_number` (`1..20`), `landed_count` (`0..4`), `runway_owner` (`0..4`), `game_over` (`0..4`). |
| `input_buffer` | `64 B` | Buffer ASCII (`.space 64`) | Armazena a linha lida por `syscall 8` em `read_validated_integer`. |
| `state_symbols` | `5 B` | Vetor de bytes (`.byte`) | Símbolos `' '`, `'@'`, `'*'`, `' '`, `'X'` desenhados no radar conforme `STATE`. |

### Principais procedimentos e uso da pilha (`$sp`)

| Procedimento | Linhas | Instr. úteis | Parâmetros / Retorno | Pilha (`$sp`) e Responsabilidade |
| :--- | :---: | :---: | :--- | :--- |
| `main` | 83–109 | `21` | — | Orquestra o laço de turnos (`radar → comando → simulação`), imprime mensagem final e encerra (`syscall 10`). |
| `get_aircraft_address` | 116–122 | `6` | `$a0=idx` → `$v0=addr` | Folha (sem pilha); calcula `fleet_matrix + idx * 20` usando `(idx << 4) + (idx << 2)`. |
| `read_validated_integer` | 130–174 | `36` | `$a0=min, $a1=max` → `$v0, $v1` | Preserva `$s0..$s1` (`8 B`); lê via `syscall 8`, valida dígitos `'0'..'9'` e faixa `[min, max]`. |
| `print_radar_and_table` | 181–360 | `150` | — | Preserva `$ra, $s0..$s4` (`24 B`); imprime cabeçalho, radar 2D ASCII e tabela alinhada dos 4 voos. |
| `read_and_execute_command` | 368–498 | `103` | `$v0=1` (turno) ou `0` (sair) | Preserva `$ra, $s0..$s1` (`12 B`); valida e executa comandos, atualizando `fleet_matrix`, `runway_owner` e `game_over`. |
| `update_simulation_turn` | 505–661 | `118` | — | Preserva `$ra, $s0..$s3` (`20 B`); aplica combustível, movimento, pouso/acidente, pares `TCAS!`/colisão e fim de jogo. |

### Localização dos requisitos técnicos no código
- **Matriz e vetores em memória:** `fleet_matrix` (`L13–L17`), lookup tables (`L20–L21`, `L29`) e acesso em `get_aircraft_address` (`L116–L122`).
- **Decisões e repetições reais:** laço principal (`L88–L95`), parser léxico (`L145–L158`), 3 laços aninhados do radar 2D (`L215–L289`), atualização da frota (`L515–L577`) e verificação par-a-par `0 <= i < j < 4` (`L580–L632`).
- **Procedimentos, convenções e pilha (`$sp`):** 6 procedimentos usando `$a0..$a1`, `$v0..$v1`, `$s0..$s4` e `$ra` preservados/restaurados simetricamente na pilha.
- **Entradas inválidas e encerramento:** validação via `syscall 8` (`L130–L174`), bloqueios sem perda de turno (`L374–L485`) e encerramento com `syscall 10` (`L108–L109`).

---

## 4. Testes

Todos os casos abaixo são determinísticos e reproduzíveis no MARS GUI (`F3` → `F5`, digitando no **Run I/O**; pressione `F3` e `F5` novamente entre testes).

### Caso 1 — Funcionamento Normal (Vitória com 4/4 Pousos)
- **Entradas / Ações (por turno):**
  - T1: `1` → `3` *(autoriza `VO-101`)* | T2: `2` → `1` *(desce `VO-202`; `VO-101` pousa)* | T3: `2` → `3` *(autoriza `VO-202`)*
  - T4: `3` → `1` *(desce `VO-303`; `VO-202` pousa)* | T5: `3` → `1` | T6: `3` → `3` *(autoriza `VO-303`; pousa no fim do turno)*
  - T7–T9: `4` → `1` em cada turno *(desce `VO-404` de `4000` para `1000 ft`, saindo de `ORBITA`)* | T10: `4` → `3` *(autoriza `VO-404`)*
  - T11: `5` | T12: `5` *(`VO-404` chega em `00NM` e pousa)*
- **Resultado esperado:** Os 4 voos pousam em sequência sem colisões nem pane seca, encerrando com vitória no Turno 12.
- **Resultado observado:** Todos exibem `[POUSO] Voo pousou com seguranca!`, o painel final mostra `TURNO 12/20 | Pousos: 4/4 | Pista(0=livre): 0`, combustíveis restantes `03`, `02`, `03` e `01`, e encerra com `=== VITORIA: Todos os 4 voos pousaram! ===`.

### Caso 2 — Entrada Inválida, Comandos Negados e Saída Limpa
- **Entradas / Ações (no Turno 1):**
  1. `Enter` vazio → `abc` → `9`
  2. `3` → `3` *(pouso com `VO-303` em `3000 ft, 06NM`)* → `4` *(arremeter em `06NM`)* → `0` *(voltar)*
  3. `1` → `1` *(descer `VO-101` já em `1000 ft`)* → `0` *(voltar)* → `0` *(sair)*
- **Resultado esperado:** Entradas inválidas rejeitadas sem travar o MARS, regras bloqueadas sem avançar o turno e encerramento limpo.
- **Resultado observado:** `""`, `"abc"` e `"9"` imprimiram `Entrada invalida!`; os comandos bloqueados imprimiram `Pouso negado...`, `Arremetida negada...` e `Negado: ja esta em 1000 ft.` mantendo o Turno `1/20`; `0` encerrou com `=== FIM: Encerrado pelo controlador. ===`.

### Caso 3 — Situações Limite
- **3A — Limite `00 NM` sem autorização:** T1: `5`, T2: `5`.
  - *Esperado / Observado:* `VO-101` cruza `00 NM` em `APROX`, imprime `[ACIDENTE] Limite 00 NM sem autorizacao! VO-101`, marca `[1X]` em `(1000ft, 00NM)` e encerra por acidente.
- **3B — Pane seca (`Comb == 0`):** T1: `1` → `2` | T2: `2` → `2` | T3–T5: `5`.
  - *Esperado / Observado:* No Turno 5, `VO-101` em órbita zera combustível (`00`), imprime `[ACIDENTE] Pane seca! VO-101`, marca `[1X]` em `(1000ft, 02NM)` e encerra por acidente.
- **3C — Alerta `TCAS!` e Colisão Aérea:** T1: `2` → `1` | T2: `1` → `2` | T3: `5`.
  - *Esperado / Observado:* Fim do T2 imprime `[TCAS!] Proximidade perigosa na mesma altitude!` (`VO-101` em `01NM` e `VO-202` em `02NM` a `1000 ft`); fim do T3 imprime `[ACIDENTE] Colisao aerea na mesma celula!`, marca `[XX]` em `(1000ft, 01NM)` e encerra por acidente.
- **3D — Arremetida e conferência na memória:** T1: `1` → `4`, depois `0` (sair).
  - *Esperado / Observado:* Tabela mostra `VO-101 | 2000 | 06NM | 04 | APROX` e o **Data Segment (`0x10010000..0x10010010`)** confirma `00000065` (`101`), `000007d0` (`2000`), `00000006` (`6`), `00000004` (`4`) e `00000000` (`APROX`).

---

## 5. Vídeo

- **Link da demonstração (até 2 minutos):** https://www.loom.com/share/06adcae2679e4fb09ee926d169f88abc

---

## 6. Participação dos Integrantes

| Integrante | Contribuição no desenvolvimento |
| :--- | :--- |
| **Breno Porto** | Concepção da arquitetura do ATC-MIPS, modelagem da `fleet_matrix`, implementação e refatoração do código em Assembly MIPS32, validação no MARS e organização do repositório. |
| **José Rubens** | Apoio na definição das regras de aproximação/pouso, revisão de procedimentos MIPS, validação dos cenários de teste no MARS e revisão da documentação. |
| **Guilherme Bento** | Apoio na lógica de controle de comandos, testes de entradas inválidas e situações limite (`00 NM`, pane seca e `TCAS!`) e revisão do código comentado. |
| **Felipe Pereira** | Apoio na formatação da interface ASCII (radar e tabela), revisão de convenções de registradores/pilha e validação final dos casos de teste. |
| **Luís Fernando** | Apoio na revisão das regras de arremetida e atualização de turnos, testes funcionais no MARS e revisão da documentação final. |

---

## 7. Uso de IA e Outras Fontes

- **Ferramentas e fontes utilizadas:** Assistente de IA generativa (para estudo e apoio no desenvolvimento) e documentação oficial de syscalls e convenções MIPS do simulador **MARS 4.5+**.
- **Finalidade:** Aprendizado prático de syscalls do MARS (`1`, `4`, `8`, `10`, `11`) e uso da pilha (`$sp`/`$ra`), apoio na implementação de algumas lógicas (leitura segura via `syscall 8`, separação par-a-par `TCAS!`/colisão e simplificação enxuta do código), formatação dos outputs ASCII (radar e alinhamento de colunas) e apoio na organização da documentação.
- **Adaptações e verificação realizada:**
  1. *Correção do radar final em acidentes:* nos testes iniciais, voos com `STATE >= 3` eram ocultados no radar, escondendo `[1X]`/`[XX]` após acidentes. Alterou-se `L234–L235` para ignorar apenas `STATE == 3` (`POUSOU`) e adicionou-se `'X'` em `state_symbols[4]`, revalidando os Casos 3A, 3B e 3C.
  2. *Alinhamento da tabela:* adicionou-se preenchimento de espaços para `ALT == 0`, formato `0XNM` para `DIST` e zero à esquerda para `FUEL < 10` (`L317–L345`), conferindo o output no MARS.
  3. *Rastreamento manual × memória no MARS (Caso 3D):* calculou-se manualmente `get_aircraft_address(0) = 0x10010000`, `command_go_around` (`ALT: 1000 → 2000 = 0x7d0`, `DIST = 7`) e `update_simulation_turn` (`DIST: 7 → 6`, `FUEL: 5 → 4`), conferindo os 20 words da `fleet_matrix` (`0x10010000..0x1001004C`) no **Data Segment** do MARS com 100% de correspondência.

---

## 8. Limitações Conhecidas

- Simulação discreta em fase única com 4 aeronaves fixas sobre grade de `4` altitudes (`1000..4000 ft`) × `8` distâncias (`00..07 NM`), sem modo aleatório ou múltiplas pistas.
- Em execuções automatizadas via redirecionamento (`stdin`) no MARS CLI, atingir `EOF` enquanto o programa aguarda `syscall 8` gera `NullPointerException` interna em `SystemIO.readString()` do MARS; na execução normal pelo painel **Run I/O** (ou encerrando com `0`) o comportamento é totalmente estável.
