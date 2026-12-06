# Russian Tetrad · Тетра́дь

[Português](#português) · [English](#english)

![Russian Tetrad](docs/screenshot.png)

---

## Português

### O que é

**Russian Tetrad** é um curso de russo do zero até ao nível A2, num único ficheiro HTML que funciona no browser, sem instalação e sem conta.

- **28 unidades em 4 etapas**, cada uma com uma lição para ler e cartões para aprender.
- **Repetição espaçada (FSRS)**: os cartões voltam no momento certo para não os esqueceres.
- **Checkpoints** no fim de cada etapa, que desbloqueiam a seguinte.
- **Registo de tempo de escuta**, para acompanhares quanto russo ouves (podcasts, vídeos, séries). Os minutos de escuta e as sessões de fala só contam para abrir a etapa seguinte dentro de uma janela de tempo própria de cada etapa (de 4 a 17 semanas), e o ecrã mostra quando expiram. As etapas já abertas nunca voltam a fechar.
- **Intervalo máximo de 90 dias** entre revisões, para que nenhuma palavra desapareça durante meses.
- **Spot-check semanal**: 12 palavras aleatórias agendadas para daqui a semanas, para apanhar o que já esqueceste.
- **Aviso de regresso** quando voltas depois de 7 ou mais dias sem estudar.
- **Palavras difíceis (Trouble words)**: as palavras esquecidas 4 ou mais vezes ficam numa lista onde podes escrever o teu truque de memória.

Se já usavas a app, o teu progresso é preservado e migra sozinho na primeira abertura da nova versão. Vê o [CHANGELOG](CHANGELOG.md).
- **Biblioteca de recursos** com podcasts, canais, dicionários e sites de prática.
- Áudio em russo através da voz de síntese do teu sistema (se tiveres uma voz russa instalada).

A interface da app está em inglês.

### Como descarregar e abrir

**Opção 1 — usar online:** abre a versão publicada no GitHub Pages do repositório (o link aparece na secção *About* do repositório, se o GitHub Pages estiver ativo).

**Opção 2 — usar no teu computador:**

1. No GitHub, clica em **Code → Download ZIP** (ou descarrega só o ficheiro `index.html`).
2. Descompacta o ZIP numa pasta à tua escolha.
3. Faz duplo clique em `index.html`. Abre no teu browser habitual (Chrome, Edge, Firefox ou Safari).

Não é preciso servidor, instalação nem ligação à internet (sem internet só deixas de ver as fontes personalizadas e os links externos).

Dica: deixa o ficheiro sempre na mesma pasta e abre-o sempre com o mesmo browser (vê abaixo porquê).

### Onde fica guardado o progresso

O progresso é guardado **só no teu computador**, no armazenamento local (`localStorage`) do browser, com a chave `tetrad.russian.v1`. Nada é enviado para a internet.

Isto significa que o progresso está ligado:

- **ao browser** — o progresso do Chrome não aparece no Firefox;
- **ao endereço da página** — a versão online e o ficheiro local têm progressos separados, e mover o `index.html` para outra pasta pode fazer com que o browser o trate como uma página nova;
- **a este computador** — não é sincronizado entre dispositivos.

O indicador no canto superior diz **"Saved on this computer"** quando está tudo bem. Se o browser bloquear o armazenamento (janela privada, dados de sites desativados ou disco cheio), aparece um aviso a dizer que o progresso não vai ser guardado.

### Cópias de segurança

Em **Settings → Your progress**:

- **Download backup** descarrega um ficheiro `tetrad-backup-AAAA-MM-DD.json` com todo o teu progresso.
- **Restore from file** pede-te um ficheiro de cópia de segurança e substitui o progresso atual pelo dessa cópia.

Usa as cópias para não perderes o progresso, para passar de um browser ou computador para outro, ou para mudar entre a versão online e a local. As cópias exportadas da versão antiga do claude.ai também podem ser restauradas: guarda o texto copiado num ficheiro `.json` e usa **Restore from file**.

### Limitações conhecidas

- Se limpares os dados de navegação do browser (cookies e dados de sites), o progresso é apagado. Faz cópias de segurança com regularidade.
- Em janelas privadas/anónimas o progresso perde-se quando fechas a janela.
- Não há sincronização entre dispositivos; usa as cópias de segurança para passar o progresso.
- O áudio depende das vozes de síntese instaladas no sistema operativo. Sem uma voz russa, a app funciona mas sem som.
- As fontes (Golos Text, PT Serif, PT Mono) vêm do Google Fonts; sem internet são usadas fontes do sistema.
- Alguns browsers tratam ficheiros abertos com `file://` de forma mais restrita. Se o progresso não ficar guardado, experimenta outro browser ou usa a versão online.

### Licença

[MIT](LICENSE) © 2026 Renato Teixeira. Podes usar, copiar, modificar e distribuir livremente, incluindo para fins comerciais, desde que mantenhas o aviso de copyright e o texto da licença.

---

## English

### What it is

**Russian Tetrad** is a Russian course from zero to A2, in a single HTML file that runs in your browser, with no installation and no account.

- **28 units in 4 stages**, each with a lesson to read and cards to learn.
- **Spaced repetition (FSRS)**: cards come back right before you would forget them.
- **Checkpoints** at the end of each stage that unlock the next one.
- **Listening log** to track how much Russian you hear (podcasts, videos, shows). Listening minutes and speaking sessions only count toward opening the next stage within a time window specific to each stage (4 to 17 weeks), and the screen shows when they expire. Stages you have already opened never close again.
- **90-day maximum interval** between reviews, so no word disappears for months.
- **Weekly spot-check**: 12 random words scheduled weeks away, to catch what you have already forgotten.
- **Comeback notice** when you return after 7 or more days without studying.
- **Trouble words**: words forgotten 4 or more times go into a list where you can write your own memory hook.

If you were already using the app, your progress is preserved and migrates automatically the first time you open the new version. See the [CHANGELOG](CHANGELOG.md).
- **Resource library** with podcasts, channels, dictionaries and practice sites.
- Russian audio through your system's text-to-speech (if a Russian voice is installed).

### Download and open

**Option 1 — use it online:** open the repository's GitHub Pages site (the link is in the repository's *About* section when GitHub Pages is enabled).

**Option 2 — use it on your computer:**

1. On GitHub, click **Code → Download ZIP** (or download just `index.html`).
2. Unzip it into any folder.
3. Double-click `index.html`. It opens in your usual browser (Chrome, Edge, Firefox or Safari).

No server, installation or internet connection is needed (offline you only lose the custom fonts and the external links).

Tip: keep the file in the same folder and always open it with the same browser (see below).

### Where your progress is saved

Progress is saved **only on your computer**, in the browser's local storage (`localStorage`) under the key `tetrad.russian.v1`. Nothing is sent over the internet.

That means your progress is tied to:

- **the browser** — progress in Chrome does not show up in Firefox;
- **the page address** — the online version and the local file keep separate progress, and moving `index.html` to another folder may make the browser treat it as a new page;
- **this computer** — it is not synced across devices.

The indicator at the top says **"Saved on this computer"** when everything is fine. If the browser blocks storage (private window, site data disabled, or disk full), a warning tells you that progress will not be saved.

### Backups

In **Settings → Your progress**:

- **Download backup** saves a `tetrad-backup-YYYY-MM-DD.json` file with all your progress.
- **Restore from file** asks for a backup file and replaces your current progress with it.

Use backups to avoid losing progress, to move between browsers or computers, or to switch between the online and local versions. Backups exported from the older claude.ai version can be restored too: save the copied text as a `.json` file and use **Restore from file**.

### Known limitations

- Clearing your browser data (cookies and site data) deletes your progress. Back up regularly.
- In private/incognito windows, progress is lost when the window closes.
- No sync across devices; use backups to move your progress.
- Audio depends on the text-to-speech voices installed on your operating system. Without a Russian voice the app works, but silently.
- Fonts (Golos Text, PT Serif, PT Mono) load from Google Fonts; offline, system fonts are used instead.
- Some browsers are stricter with pages opened from `file://`. If progress isn't saved, try another browser or use the online version.

### License

[MIT](LICENSE) © 2026 Renato Teixeira. You may use, copy, modify and distribute it freely, including for commercial purposes, as long as you keep the copyright notice and the license text.
