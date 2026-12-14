# Bíblia em um ano

Plano de leitura da Bíblia inteira em 365 dias, na ordem cronológica dos eventos, em português. O app abre direto no navegador, sem instalar nada e sem servidor.

## O que tem

- **Painel** com a leitura do dia, botão de marcar como lido, sequência de dias, progresso por era e por livro e calendário do ano.
- **Texto bíblico dentro do app**, em duas traduções que você troca no cartão "Texto do dia": Bíblia Livre e Bíblia Portuguesa Mundial.
- **Contexto de cada fase**: 50 fases em 10 eras, com resumo, contexto histórico, o que observar e uma pergunta para pensar.
- **Como as tradições leem**: em algumas fases, resumos das leituras presbiteriana, batista, católica e judaica, cada um com a fonte. São resumos escritos por IA a partir de documentos de cada tradição. Não substituem a palavra de um pastor, padre ou rabino. Confira as fontes.
- **Notas por dia, favoritos, sublinhados, compartilhar versículo e lembrete** em arquivo de calendário (.ics).
- **Nota do dia** na tela: contexto, pontos a observar e uma pergunta para cada um dos 365 dias, escritos pelo Claude (não são comentário de um autor).
- **Backup em arquivo** (Ajustes) com aviso no Painel a cada 7 dias lidos; restaura de arquivo ou de código em texto.
- **NVI e NTLH** por link para o Bible Gateway, já no trecho do dia, e atalhos para ferramentas gratuitas de estudo do hebraico e do grego (Bible Hub, Blue Letter Bible, STEP Bible, Sefaria).
- O progresso, as notas e os favoritos ficam salvos **no navegador de quem usa**. Nada é enviado para este repositório.

## Como usar

Os textos são carregados por `fetch`, então o app precisa ser servido por HTTP. Abrir o `index.html` com duplo clique não carrega o texto bíblico.

- **Online:** https://antoniobrunoleaoz-gif.github.io/biblia-365/
- **GitHub Pages:** em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`.
- **Local:** na pasta do projeto, rode `python3 -m http.server` e abra `http://localhost:8000`.

## Estrutura

```
index.html        o app inteiro (HTML, CSS, JS e os dados do plano)
t/bl/             Bíblia Livre, um arquivo JSON por livro (0 = Gênesis ... 65 = Apocalipse)
t/bpm/            Bíblia Portuguesa Mundial, no mesmo formato
```

Cada arquivo é uma lista de capítulos, e cada capítulo é uma lista de `[número do versículo, texto]`.

## Licenças

| O quê | Licença |
|---|---|
| Código e conteúdo editorial do app (plano, contexto das fases, resumos das tradições) | MIT (arquivo `LICENSE`) |
| Bíblia Livre (`t/bl/`) | Creative Commons Atribuição 4.0 Brasil. © Diego Santos, Mario Sérgio e Marco Teles. Texto obtido em [eBible.org](https://ebible.org/porbr2018/). |
| Bíblia Portuguesa Mundial (`t/bpm/`) | Domínio público, segundo o eBible.org. Ainda em revisão. Texto obtido em [eBible.org](https://ebible.org). |

A licença MIT vale só para o código e o conteúdo editorial. Os textos bíblicos mantêm as licenças acima. Veja `NOTICE.md` para os créditos completos.

A NVI e a NTLH têm direitos autorais (Biblica e Sociedade Bíblica do Brasil) e **não estão** neste repositório. O app só abre links para elas.

## Limitações conhecidas dos textos

- Bíblia Livre: o versículo Atos 28:29 vem vazio no arquivo de origem e foi omitido.
- Bíblia Portuguesa Mundial: cinco versículos vêm em branco e foram omitidos (Lc 17:36, At 8:37, At 15:34, At 24:7 e Rm 16:25). A numeração de alguns capítulos difere da Bíblia Livre; o final de Romanos aparece em Romanos 14.
- As notas de rodapé das duas traduções não foram incluídas.
