# Changelog

[Português](#português) · [English](#english)

---

## Português

### v1.1.0

**Novidades**

- **Intervalo máximo de 90 dias** entre revisões (constante `MAXIVL`).
- **Spot-check semanal**: 12 palavras aleatórias, agendadas para daqui a semanas e que não foram revistas nos últimos 7 dias.
- **Aviso de regresso** após 7 ou mais dias sem estudar.
- **Trouble words**: lista das palavras esquecidas 4 ou mais vezes, com um campo para escreveres o teu truque de memória (hook).
- **Janelas de tempo por etapa** para a escuta e a fala: os minutos de escuta e as sessões de fala só contam para abrir a etapa seguinte dentro da janela de cada etapa, e o ecrã mostra quando expiram. As etapas já abertas nunca voltam a fechar.

  | Etapa a concluir | Escuta | Janela | Fala | Janela |
  | --- | --- | --- | --- | --- |
  | 1 (abre a 2) | 300 min | 4 semanas | 0 sessões | — |
  | 2 (abre a 3) | 700 min | 7 semanas | 3 sessões | 6 semanas |
  | 3 (abre a 4) | 1300 min | 12 semanas | 8 sessões | 10 semanas |
  | 4 (fim do curso) | 1800 min | 17 semanas | 14 sessões | 14 semanas |

- Texto da secção "How this course keeps you from forgetting" atualizado.

**Nota de migração**

O teu progresso existente é preservado e migra sozinho na primeira abertura (o estado passa de `v:2` para `v:3`; a chave de armazenamento `tetrad.russian.v1` não muda). Nessa primeira abertura:

- as cartas já agendadas para mais de 90 dias são encurtadas para 90 dias;
- os requisitos de escuta e de fala passam a contar só os minutos e as sessões recentes (dentro da janela de cada etapa). O total antigo deixa de contar para as etapas por abrir.

As cópias de segurança antigas (`v:2`) também são migradas quando as restauras.

### v1.0.0

Versão inicial: app standalone do Russian Tetrad.

---

## English

### v1.1.0

**What's new**

- **90-day maximum interval** between reviews (`MAXIVL` constant).
- **Weekly spot-check**: 12 random words scheduled weeks away and not reviewed in the last 7 days.
- **Comeback notice** after 7 or more days without studying.
- **Trouble words**: a list of words forgotten 4 or more times, with a field to write your own memory hook.
- **Per-stage time windows** for listening and speaking: listening minutes and speaking sessions only count toward opening the next stage within each stage's own window, and the screen shows when they expire. Stages you have already opened never close again.

  | Stage being completed | Listening | Window | Speaking | Window |
  | --- | --- | --- | --- | --- |
  | 1 (opens 2) | 300 min | 4 weeks | 0 sessions | — |
  | 2 (opens 3) | 700 min | 7 weeks | 3 sessions | 6 weeks |
  | 3 (opens 4) | 1300 min | 12 weeks | 8 sessions | 10 weeks |
  | 4 (end of course) | 1800 min | 17 weeks | 14 sessions | 14 weeks |

- Text of the "How this course keeps you from forgetting" section updated.

**Migration note**

Your existing progress is preserved and migrates automatically the first time you open the new version (the state goes from `v:2` to `v:3`; the storage key `tetrad.russian.v1` does not change). On that first open:

- cards already scheduled more than 90 days out are shortened to 90 days;
- the listening and speaking requirements now count only recent minutes and sessions (within each stage's window). The old all-time total no longer counts toward stages you have not opened yet.

Old (`v:2`) backups are migrated too when you restore them.

### v1.0.0

Initial release: standalone Russian Tetrad app.
