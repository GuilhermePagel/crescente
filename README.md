# Minhas Finanças

**Versão atual: Beta 0.8** · [Histórico de versões](#histórico-de-versões) · [Guia dos Atalhos do iPhone](ATALHOS.md)

Controle financeiro pessoal que roda no navegador do celular, feito para iPhone mas compatível com qualquer navegador moderno. É um único arquivo HTML, sem servidor, sem cadastro e sem anúncios.

> **Privacidade:** todos os seus dados ficam **somente no seu aparelho** (armazenamento local do navegador). Nada é enviado para servidor nenhum, nem para este repositório. Faturas, extratos e prints importados são lidos no próprio aparelho.

---

## Sumário

- [Funcionalidades](#funcionalidades)
- [Instalação no iPhone](#instalação-no-iphone)
- [Primeiros passos](#primeiros-passos)
- [Como usar cada tela](#como-usar-cada-tela)
- [Importar faturas e extratos](#importar-faturas-e-extratos)
- [Atalho do iPhone (Siri)](#atalho-do-iphone-siri)
- [Backup](#backup)
- [Limitações conhecidas](#limitações-conhecidas)
- [Arquivos do repositório](#arquivos-do-repositório)
- [Como publicar uma nova versão](#como-publicar-uma-nova-versão)
- [Histórico de versões](#histórico-de-versões)

---

## Funcionalidades

- **Resumo do mês:** quanto você gastou, quanto ainda pode gastar (no total e por dia) e cada categoria em relação ao teto definido.
- **Cartões, contas, investimentos e vales:** cadastre quantos quiser, com nome livre: cartão de crédito (vencimento, fechamento e limite), conta corrente (com saldo), investimento, carteira cripto (ex.: Binance), vale-alimentação/refeição (com crédito mensal) e dinheiro.
- **Onde está seu dinheiro:** quanto está no crédito, em contas, investido e nos vales, e o líquido estimado. Investimentos mostram um valor estimado pelo aplicado (sem rendimento nem cotação).
- **Lançamentos:** manual (gasto ou entrada, à vista ou parcelado), por arquivo CSV/OFX ou por leitura de prints.
- **Observação em cada lançamento:** registre o que foi de fato a compra quando a fatura mostra nomes genéricos ("AMAZON MARKETPLACE", "MERCADOLIVRE"…).
- **A receber:** controle de compras feitas no seu cartão para outras pessoas, parcela por parcela, com mensagem de cobrança pronta para copiar.
- **Metas:** valor alvo, prazo e quanto já foi guardado.
- **Plano:** projeção mês a mês do que entra, do que sai e de como fica a reserva.
- **Atalho do iPhone:** registre um gasto pela Siri ou automaticamente após um pagamento com Apple Pay.
- **Modo claro e escuro** automáticos, de acordo com o aparelho.

---

## Instalação no iPhone

1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar (□↑) → Adicionar à Tela de Início**. Você pode dar o nome que quiser ao ícone.
3. Se aparecer a opção **"Abrir como app web"**, **desative-a**. Assim o ícone e o Atalho do iPhone usam o mesmo armazenamento e os gastos lançados pelo Atalho aparecem no app.

No Android ou no computador, basta abrir o endereço no navegador (Chrome, Edge, Firefox).

> Os dados ficam no navegador em que você usa o app. Se trocar de navegador ou de aparelho, use o [backup](#backup) para levar os dados.

---

## Primeiros passos

1. Toque em **⚙︎ (Ajustes)** → **Cartões e contas** e cadastre cada um:

   | Tipo | Campo extra | Para que serve |
   |---|---|---|
   | Cartão | Dia de vencimento | Aparece no resumo do mês |
   | Conta | Saldo atual | É atualizado ao importar um OFX ou um print que mostre o saldo |
   | Vale (VA/VR) | Crédito por mês | Mostra quanto ainda está disponível no mês |
   | Dinheiro | — | — |

   Cada cartão ou conta recebe um **código** (ex.: `nubank`), usado no Atalho do iPhone.

2. Ainda em Ajustes, informe a **renda prevista** por mês, a **reserva livre** atual e os **tetos de gasto** das categorias que quiser acompanhar. Teto 0 = categoria não acompanhada.
3. Importe suas faturas ou comece a lançar os gastos.

Todas as alterações em Ajustes são salvas na hora.

---

## Como usar cada tela

### Mês
- Use **‹ ›** para navegar entre os meses.
- **Gasto no mês:** soma dos gastos, sem contar vale-alimentação, reembolsos ("Para outros") e pagamentos de fatura.
- **Livre para gastar:** soma dos tetos das categorias menos o que já foi gasto nelas. No mês atual mostra também o valor por dia até o fim do mês.
- **Cartões e contas:** gasto de cada cartão no mês, saldo das contas e disponível dos vales.
- **Lançamentos:** toque em **✎** para escrever ou alterar a observação, ou em **×** para apagar.

### Lançar
Três modos no topo da tela:
- **Manual:** escolha *Gasto* ou *Entrada*, informe valor, descrição, **observação** (opcional), categoria, cartão/conta, parcelas e data. Compras parceladas entram automaticamente no Plano.
- **Arquivo:** importa CSV ou OFX ([detalhes](#importar-faturas-e-extratos)).
- **Print:** lê prints da fatura ou do extrato ([detalhes](#importar-faturas-e-extratos)).

### A receber (seção dentro do Mês)
Toque em **A receber** na aba Mês para abrir ou fechar. Para compras feitas no seu cartão que outra pessoa vai te pagar:
- **+ Nova conta a receber** abre a tela de cadastro.
- Cadastre quem paga, o que foi, o valor total, o número de parcelas e o mês da primeira cobrança.
- Toque em uma parcela para marcá-la como **recebida** (fica verde).
- **Copiar mensagem de cobrança** monta o texto com tudo que está pendente até o mês atual, pronto para colar no WhatsApp.
- Dica: lance a compra original na categoria **"Para outros (reembolso)"**, assim ela não conta como gasto seu.

### Metas
Crie metas com valor e prazo. Use **+ Guardar** quando separar dinheiro para ela e **− Usar** quando gastar.

### Plano
Projeção dos próximos meses: renda prevista + valores a receber − compromissos (parcelas e lançamentos futuros). Toque em um mês para ver o detalhe e acompanhe a **reserva livre** no fim de cada mês.

### Ajustes (⚙︎)
Cartões e contas, valores base, tetos por categoria, backup, link para o Atalho e apagar todos os dados. A versão do app aparece no fim da tela.

---

## Importar faturas e extratos

### Arquivo CSV ou OFX
**Lançar → Arquivo** → escolha o cartão ou conta → escolha o arquivo.

- **CSV:** funciona com os formatos mais comuns de bancos brasileiros (ex.: Nubank, C6, Inter, Itaú), desde que tenham colunas de data, descrição e valor.
- **OFX:** formato bancário padrão. Em contas, o saldo do extrato também é importado.
- Alguns bancos enviam o CSV dentro de um `.zip` com senha: extraia o arquivo antes de importar.

### Prints (leitura de imagem)
**Lançar → Print** → escolha o cartão ou conta → selecione um ou mais prints.

- O texto é reconhecido **no próprio aparelho** com a biblioteca de código aberto [Tesseract.js](https://github.com/naptha/tesseract.js). A imagem não é enviada a ninguém.
- Na primeira vez o leitor baixa cerca de 15 MB (é preciso internet só nesse momento). Cada print leva alguns segundos.
- Prints que se sobrepõem não geram lançamentos repetidos.
- Em prints de **conta**, o app procura a palavra "Saldo" para atualizar o saldo. Valores com "−" viram saída e com "+" viram entrada.
- **Dica:** use prints da lista de lançamentos, sem zoom, um após o outro, rolando a tela.

### Tela de conferência
Antes de qualquer importação aparece a lista do que foi encontrado. Em cada item dá para corrigir descrição, **observação**, valor, data, categoria e gasto/entrada, ou desmarcar o que não quiser importar.

- Itens que **já existem** e **pagamentos de fatura** vêm desmarcados. Assim é seguro importar a mesma fatura de novo.
- Itens marcados com **"confira a data"** tiveram a data mal reconhecida no print.
- A categoria é sugerida pelo nome do estabelecimento, e corrigida por você quando precisar.

---

## Atalho do iPhone (Siri)

O app aceita um link que registra o gasto na hora, usado pelos Atalhos do iPhone:

```
https://SEU-ENDERECO/?add=1&v=VALOR&d=DESCRIÇÃO&c=CATEGORIA&p=CONTA&o=OBSERVAÇÃO
```

Com ele dá para lançar gastos pela Siri, por um botão na tela inicial, pelo widget, pelo Botão de Ação, ou **automaticamente ao pagar com o iPhone** (automação da Wallet, com lançamentos "a confirmar").

**Passo a passo completo, com todos os parâmetros e solução de problemas: [ATALHOS.md](ATALHOS.md).**

Os códigos de categorias, cartões, contas e investimentos aparecem no app em **Ajustes → Link para o Atalho do iPhone**.

---

## Backup

- **⚙︎ → Exportar backup** gera um arquivo `.json` com todos os seus dados. Salve no iCloud Drive, Google Drive ou similar **toda semana**.
- **⚙︎ → Importar backup** restaura um backup e **substitui** os dados atuais do aparelho.
- Os dados podem ser apagados pelo próprio navegador (limpeza de dados de sites, troca de aparelho, ou muitos dias sem abrir o app no Safari). O backup é a única forma de recuperá-los.

---

## Limitações conhecidas

- Os dados existem em **um navegador de um aparelho** por vez. Não há sincronização automática entre aparelhos.
- A leitura de prints pode errar nomes, datas ou valores: sempre revise na tela de conferência.
- Não há bloqueio por senha dentro do app. Use o código e o Face ID do próprio aparelho.
- Formatos de CSV muito diferentes do padrão (colunas sem data, descrição ou valor) podem não ser reconhecidos.

---

## Arquivos do repositório

| Arquivo | Para quê |
|---|---|
| `index.html` | O app completo (interface, lógica e estilos) |
| `icon-180.png` | Ícone da tela de início do iPhone |
| `favicon-32.png` | Ícone da aba do navegador |
| `README.md` | Este documento |
| `ATALHOS.md` | Passo a passo dos Atalhos do iPhone, para os usuários |

> **Nunca envie para o repositório** arquivos de backup (`.json`), faturas, extratos ou prints. O repositório é público, e o app foi feito para que nenhum dado pessoal precise estar nele.

---

## Como publicar uma nova versão

1. Faça as alterações no `index.html`.
2. Atualize a constante de versão no início do script do `index.html`:
   ```js
   const VERSAO = 'Beta 0.4';
   ```
3. Acrescente a nova versão no topo do [Histórico de versões](#histórico-de-versões) abaixo, com data e mudanças. Atualize também a linha "Versão atual" no início deste README. Enquanto a versão estiver sendo montada, mantenha "(em preparação)" no título e troque pela data no dia da publicação.
4. No GitHub, envie os arquivos alterados (**Add file → Upload files**) e use a versão como mensagem do commit, por exemplo: `Beta 0.4 – importação de PDF`.
5. *(opcional)* Em **Releases → Draft a new release**, crie uma tag `v0.4-beta` com o mesmo texto do histórico.
6. O GitHub Pages atualiza o site em 1 a 2 minutos. No iPhone, feche e reabra o app. **Os dados salvos no aparelho não são afetados.**

**Numeração:** `Beta 0.x` enquanto o app estiver em testes. Aumente o número a cada publicação (0.2 → 0.3). Correções pequenas podem usar um terceiro número (0.2.1). A versão 1.0 marca o primeiro uso considerado estável.

**Modelo de entrada no histórico:**
```markdown
### Beta 0.4 — AAAA-MM-DD
**Novo**
- …
**Melhorado**
- …
**Corrigido**
- …
```

---

## Histórico de versões

### Beta 0.8 — 2026-12-08
**Novo**
- **Restaurante e Delivery separados** em duas categorias. Compras de iFood, Rappi, aiqfome, 99Food e parecidos vão sozinhas para Delivery. O teto antigo ficou em Restaurante: defina o de Delivery em Ajustes.
- **Subcategorias** Almoço e Jantar (nas duas) e Lanche (só no Delivery). Aparecem ao lançar e ao editar. Nas compras da Wallet e nas lançadas no dia, o app sugere pela hora: até 15h almoço, das 15h às 18h lanche, depois jantar. No Atalho, use o parâmetro sc.
- **Resumo por subcategoria** ao abrir Restaurante ou Delivery no Mês, com quanto foi em cada uma. A exportação em CSV ganhou a coluna subcategoria.
- **Revisar lançamentos antigos**: em Restaurante, o botão Revisar lista o que parece delivery e move só o que você deixar marcado.

### Beta 0.7 — 2026-12-08
**Novo**
- **Bloqueio com PIN** (Ajustes → Bloqueio do app): o app pede um PIN de 4 a 6 números ao abrir e quando você volta a ele depois de um tempo (sempre, 1, 5 ou 15 minutos). Dá para ativar o Face ID ou o Touch ID. Enquanto o app está em segundo plano, o conteúdo fica escondido.
- **Backup com senha**: ao exportar ou copiar o backup, você pode pôr uma senha. O arquivo sai criptografado (AES-256) e só abre com ela. A importação pede a senha sozinha.
- **Lembrete de backup** mais visível: aparece no topo do Mês, fica vermelho quando está muito atrasado, e você escolhe o intervalo (3, 7, 14 ou 30 dias).
- **Patrimônio ao longo do tempo** (Carteira): gráfico do líquido estimado mês a mês. Os meses anteriores são estimados pelos lançamentos; daqui para a frente o app registra o valor de cada mês.
- **Modo demonstração** (Ajustes ou tela inicial vazia): abre o app com dados fictícios, sem tocar nos seus dados. Bom para conhecer as telas ou mostrar a alguém.
- **Desafios** (Metas): 52 semanas (pode somar numa meta), semana sem delivery (conferida pelos lançamentos) e gastar menos este mês em relação à média.

### Beta 0.6 — 2026-12-07
**Novo**
- **Pessoas e dependentes** (Ajustes → Pessoas): cadastre cônjuge, filhos ou pais, com limite ou mesada e, se quiser, o cartão ou a conta de cada um. Cada lançamento pode ser seu, da Casa ou de uma pessoa (campo “Para quem”). No Mês: filtro por pessoa e cartão “Por pessoa” com gasto × limite.
- **Lançamentos dos dependentes** o que for lançado no cartão vinculado a uma pessoa já vem atribuído a ela, também na importação de faturas. No Atalho, use o parâmetro pe; na Wallet, um 5º campo opcional com o nome da pessoa.
- **Orçamento do mês** renda − gastos fixos − parcelas − tetos do dia a dia = sobra planejada, com botão para guardar a sobra numa meta (pague-se primeiro).
- **Relatórios** no Mês: cada categoria × média dos 3 meses anteriores, onde mais gastou, gasto por cartão e por pessoa, e exportação em CSV (o mês ou tudo) para abrir no Excel ou Numbers.
- **Fechamento do mês** no primeiro acesso do mês, um resumo do mês anterior (quanto gastou, quanto sobrou, onde passou do teto) com até 3 dicas.

### Beta 0.5 — 2026-12-07
**Novo**
- **Dividir um lançamento** em partes, cada uma com valor, categoria e observação (✎ → Dividir em partes). Em compras parceladas, as próximas parcelas importadas já chegam divididas do mesmo jeito, e as parcelas previstas também.
- **Etiquetas de evento** (ex.: #natal, #praia) no lançamento manual, na edição e no Atalho (parâmetro e). No Mês, a seção Eventos soma tudo por etiqueta, com teto próprio.
- **Aviso de teto** ao lançar: avisa quando a categoria ou o evento passa de 80% do teto, contando o previsto.
- **Lembretes no calendário** (Ajustes): arquivo .ics com vencimento das faturas, gastos fixos pagos em conta, cobranças do A receber e prazos das metas.
- **Melhor dia de compra** de cada cartão, na Carteira.
- **Lançar mais rápido** autocompletar da descrição (preenche categoria e conta), botões para repetir lançamentos recentes e Desfazer depois de apagar ou descartar.
- **Atenção às cobranças** no Mês: avisa quando um gasto fixo vem com outro valor e quando aparece uma nova cobrança mensal.

### Beta 0.4 — 2026-12-07
**Novo**
- **Gastos fixos (todo mês)** em Ajustes: contas e assinaturas que se repetem, com botão **Sugerir pelos lançamentos** (encontra o que se repetiu nos últimos meses).
- **Previstos**: do mês atual em diante, gastos fixos e **parcelas a vencer** aparecem como previstos, mês a mês. Quando o lançamento real chega (fatura, extrato ou Wallet), ele substitui o previsto.
- **Categorias clicáveis** no Mês: toque para ver os lançamentos e os previstos de cada categoria.
- Gráfico **Gasto por mês** com 3 meses anteriores e 2 seguintes, mostrando o previsto (listrado) sobre o gasto real.
- **Caixa de entrada da Wallet**: a automação grava as compras em `Wallet.txt` (funciona com o app em tela cheia) e o botão **Buscar compras da Wallet** importa só as novas. Também aceita `?wallet=` (valor, estabelecimento e cartão, um por linha).

### Beta 0.3 — 2026-11-27
**Novo**
- **Onde está seu dinheiro**, no topo do Mês e da Carteira: total no crédito (faturas abertas e parcelas a vencer de todos os cartões), em contas correntes, investido, disponível nos vales e o líquido estimado.
- Aba **Carteira**: cartões de crédito separados de contas, investimentos e vales, com fatura aberta pelo dia de fechamento, limite disponível e parcelas a vencer.
- **Tudo no crédito**: lista completa de cada fatura aberta e das parcelas que ainda vão vencer, inclusive as que vieram de faturas importadas ("3/10" = faltam 7).
- Novos tipos de conta: **Investimento** e **Carteira cripto** (ex.: Binance), com valor **estimado** pelo que foi aplicado e resgatado (sem rendimento, juros nem cotação) e botões **Aplicar**, **Resgatar** e **Valor atual**.
- Movimentações de **aplicação** e **resgate**, que não contam como gasto, com indicação do investimento de destino (manual, edição, importação e parâmetro `i` do Atalho).
- **Saldo estimado das contas correntes**: saldo informado + entradas e saídas lançadas depois.
- **Automação da Wallet** (parâmetro `w=1`): compras por aproximação entram **"a confirmar"** e se confirmam sozinhas ao importar a fatura ou o extrato; tentativas repetidas em poucos minutos viram um lançamento só.
- Botão **"Banco com cartão e conta"** em Ajustes e novos campos por cartão: fechamento, limite e "nome na Wallet".
- **Gráfico dos últimos 6 meses**, **busca** nos lançamentos e **edição completa** de lançamento.
- **Backup por texto** (copiar e colar) e aviso quando o último backup tem mais de 7 dias.
- Tela **Ajuda e novidades** e o guia **[ATALHOS.md](ATALHOS.md)**.

**Melhorado**
- **A receber** virou uma seção recolhível dentro do **Mês**; o botão "Nova conta a receber" abre a tela de cadastro.
- **Identidade visual Master Djinn**: cores noite, ouro, fumaça e brasa; fontes Bungee e Montserrat; ícones de traço no lugar de emoji; tema claro em tons de areia; novo **ícone** do app (lua crescente) e favicon.
- Importação de contas e vales reconhece compra no débito, boleto, Pix enviado e recebido, crédito em conta, estorno, rendimento, aplicação, resgate e transferência entre contas próprias.
- O app **aprende a categoria** que você corrige e usa nos próximos lançamentos com a mesma descrição.
- Leitura de prints: pega o estabelecimento abaixo de títulos genéricos ("Compra"), entende "Hoje" e "Ontem", lê "Parcelas: N" dos apps de vale e corrige "R$" lido como "RS".
- Na conferência da importação dá para trocar a conta de destino; o app avisa quando o arquivo parece ser de outro tipo (cartão × conta).
- Caixas de confirmação próprias do app, no lugar das janelas do navegador.

### Beta 0.2 — 2026-11-26
**Novo**
- Cadastro livre de **cartões, contas e vales**, com nome, tipo, dia de vencimento (cartão), saldo (conta) e crédito mensal (vale). Resumo de cada um na tela do mês.
- **Importação de faturas e extratos** em CSV (formatos comuns de bancos brasileiros) e OFX, com tela de conferência, detecção de lançamentos repetidos e de pagamentos de fatura.
- **Leitura de prints** da fatura ou do extrato, feita no próprio aparelho, com detecção de parcelas, saldo e datas duvidosas.
- **Campo de observação** em cada lançamento (manual, importação, edição pelo ✎ e Atalho, parâmetro `o`).
- Lançamentos do tipo **entrada** (salário, Pix recebido etc.) e novas categorias: Transporte, Transferência/pagamento de fatura e Renda/entradas.
- Categorização automática pelo nome do estabelecimento.
- Novo **ícone** do app (lua crescente) e favicon.
- Versão do app exibida em Ajustes.

**Melhorado**
- Tela inicial com orientação "Comece por aqui" para quem abre o app pela primeira vez.
- Alterações em Ajustes salvas na hora, sem botão de salvar.
- Backups da versão 0.1 são convertidos automaticamente ao importar.

**Privacidade**
- Nenhum dado pessoal no código publicado: valores padrão zerados e exemplos genéricos.

### Beta 0.1 — 2026-11-26
**Primeira versão**
- Telas Mês, Lançar, A receber, Metas, Plano e Ajustes.
- Tetos por categoria, "livre para gastar" e saldo do vale-alimentação.
- Contas a receber por parcela com mensagem de cobrança.
- Metas com valor guardado e prazo.
- Projeção mensal com reserva livre.
- Registro de gastos pelo Atalho do iPhone via link.
- Backup e restauração em arquivo `.json`.
