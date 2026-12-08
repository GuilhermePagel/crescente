# Atalhos do iPhone para o Minhas Finanças

Guia passo a passo para lançar gastos **sem abrir o app**: pela Siri, por um botão na tela inicial ou automaticamente quando você paga com o iPhone (Apple Pay).

> Funciona em iPhones com **iOS 17 ou mais recente**. Os nomes das ações estão como aparecem no iPhone em português. Em outras versões do iOS eles podem mudar um pouco.

---

## Sumário

1. [Antes de começar](#1-antes-de-começar)
2. [Atalho 1: Lançar gasto](#2-atalho-1-lançar-gasto)
3. [Atalho 2: Lançar sozinho ao pagar com o iPhone (Wallet)](#3-atalho-2-lançar-sozinho-ao-pagar-com-o-iphone-wallet)
4. [Atalho 3: Aplicar ou resgatar investimento (opcional)](#4-atalho-3-aplicar-ou-resgatar-investimento-opcional)
5. [Formas rápidas de usar os atalhos](#5-formas-rápidas-de-usar-os-atalhos)
6. [Referência: parâmetros do link](#6-referência-parâmetros-do-link)
7. [Problemas comuns](#7-problemas-comuns)

---

## 1. Antes de começar

**1.1. Instale o app na tela de início**
1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar** (quadrado com seta para cima) → **Adicionar à Tela de Início**.
3. Escolha o modo:
   - **"Abrir como app web" ativado**: o app abre em tela cheia. Os dados do ícone ficam separados do Safari, então os atalhos que **abrem um link** (Atalhos 1 e 3 e a Forma B da Wallet) não chegam ao ícone. Use a **Forma A** (caixa de entrada) da automação da Wallet.
   - **Desativado**: o app abre com as barras do Safari, e todos os atalhos por link funcionam.

**1.2. Anote o endereço do app**
É o endereço que você abriu no Safari, por exemplo:
```
https://SEU-USUARIO.github.io/financas/
```
Neste guia ele aparece como **ENDEREÇO**.

**1.3. Anote os códigos das suas contas**
No app, toque em **Ajustes** → seção **Link para o Atalho do iPhone**. Lá aparecem:
- os **códigos das categorias** (ex.: `restaurante`, `mercado`, `combustivel`);
- os **códigos de cada cartão e conta** (ex.: `nubankcredito`, `c6`, `va`).

Você vai usar esses códigos nos atalhos.

---

## 2. Atalho 1: Lançar gasto

Pergunta o valor, a descrição, a categoria e o cartão, e salva o gasto no app.

**Montando o atalho**
1. Abra o app **Atalhos** → toque em **+** (canto superior direito).
2. Toque no nome no topo e renomeie para **Lançar gasto**.
3. Adicione as ações abaixo, **nesta ordem** (use a busca "Buscar ações"):

| # | Ação | Como configurar |
|---|---|---|
| 1 | **Pedir Entrada** | Tipo: **Número** · Pergunta: `Valor` |
| 2 | **Pedir Entrada** | Tipo: **Texto** · Pergunta: `Descrição` |
| 3 | **Codificar URL** | Entrada: a **Entrada Fornecida** do passo 2 |
| 4 | **Escolher do Menu** | Pergunta: `Categoria`. Crie uma opção para cada categoria que você usa e escreva o **código** como nome (ex.: `restaurante`, `delivery`, `mercado`, `combustivel`, `saude`, `lazer`, `compras`, `outros`) |
| 5 | **Escolher do Menu** | Pergunta: `Cartão ou conta`. Uma opção para cada **código** de cartão/conta (ex.: `nubankcredito`, `c6`, `va`) |
| 6 | **URL** | Veja o texto abaixo |
| 7 | **Abrir URLs** | Entrada: o **URL** do passo 6 |

**Texto da ação URL (passo 6)**
```
ENDEREÇO?add=1&v=[Valor]&d=[URL Codificada]&c=[Categoria]&p=[Cartão]
```
Troque cada parte entre colchetes por uma **variável**: toque e segure no lugar → **Inserir Variável** (ou use a barra de variáveis acima do teclado):
- `[Valor]` → **Entrada Fornecida** (do passo 1)
- `[URL Codificada]` → **Texto Codificado em URL** (do passo 3)
- `[Categoria]` → **Item do Menu** escolhido no passo 4
- `[Cartão]` → **Item do Menu** escolhido no passo 5

> **Dica sobre o "Escolher do Menu":** ele cria um bloco para cada opção. O jeito mais simples é usar a ação **Escolher da Lista** no lugar: adicione antes uma ação **Lista** com os códigos e, depois, **Escolher da Lista**. Aí a variável fica sendo **Item Escolhido**.

**Opcional: observação**
Para anotar o que foi de fato a compra (ex.: "fone de ouvido"), adicione depois do passo 3:
- **Pedir Entrada** (Texto) `O que foi? (opcional)` → **Codificar URL**

E acrescente ao fim da URL: `&o=[URL Codificada]` (a do último Codificar URL).

**Testando**
Toque em **▶** no editor. O Safari abre o app e aparece a mensagem **"Salvo: R$ …"**.

---

## 3. Atalho 2: Lançar sozinho ao pagar com o iPhone (Wallet)

Toda vez que você paga por aproximação com o iPhone, o gasto entra no app **"a confirmar"**.

**Montando a automação**
1. App **Atalhos** → aba **Automação** → **+** (ou **Nova Automação**).
2. Escolha **Transação**.
3. Marque **todos os cartões**. Uma automação só serve para todos: o app descobre qual cartão foi usado.
4. Escolha **Executar Imediatamente** e desative **Notificar ao Executar**, se quiser.
5. Toque em **Seguinte** → **Novo Atalho em Branco**.

Há duas formas de montar o atalho. Escolha conforme o modo em que você instalou o app (item 1.1).

**Forma A: caixa de entrada (funciona com "Abrir como app web" ativado)** — recomendada se você usa o app em tela cheia.
A automação não abre nada: ela só grava a compra numa linha do arquivo `Wallet.txt` no iCloud Drive. Depois, no app, você toca em **Buscar compras da Wallet** e escolhe esse arquivo.

| # | Ação | Como configurar |
|---|---|---|
| 1 | **Data Atual** | — (depois, toque na variável e escolha o formato **ISO 8601**) |
| 2 | **Texto** | Uma linha só, com `|` entre as partes: **Data Atual** `|` **Valor** `|` **Comerciante** `|` **Cartão ou Passe** (as três últimas vêm de **Entrada do Atalho**) |
| 3 | **Adicionar ao Arquivo de Texto** (busque por "Arquivo de Texto") | Entrada: o **Texto** · Arquivo: `Wallet.txt` na pasta **Atalhos** do iCloud Drive · **Criar Nova Linha**: ativado |

**Dependentes:** se uma pessoa da família tem iPhone e cartão próprio, ela pode montar a mesma automação no aparelho dela, gravando num `Wallet.txt` de uma **pasta compartilhada do iCloud Drive**, e acrescentar um 5º campo com o nome dela: `… | Cartão ou Passe | Ana`. O nome precisa ser o mesmo cadastrado em **Ajustes → Pessoas**. Se o cartão dela já estiver vinculado à pessoa, nem precisa do 5º campo.

No app: aba **Mês** (ou **Lançar → Arquivo**) → **Buscar compras da Wallet** → iCloud Drive → **Atalhos** → `Wallet.txt`. Só as compras novas entram; pode deixar o arquivo crescer, ou apagá-lo de vez em quando.

**Forma B: abrir o app na hora (só com "Abrir como app web" desativado)**

| # | Ação | Como configurar |
|---|---|---|
| 1 | **Texto** | 3 linhas, uma variável por linha (toque em **Entrada do Atalho** e escolha o detalhe): **Valor** ↵ **Comerciante** ↵ **Cartão ou Passe** |
| 2 | **Codificar URL** | Entrada: o **Texto** do passo 1 |
| 3 | **URL** | `ENDEREÇO?wallet=` e, logo depois, a variável **Texto Codificado em URL** |
| 4 | **Abrir URLs** | Entrada: o **URL** do passo 3 |

**Como o app acha o cartão:** ele compara o nome que a Wallet manda (ex.: "Nubank Ultravioleta", "C6 Carbon") com os nomes dos seus cartões. Se algum cair no cartão errado, preencha em **Ajustes** o campo **Nome na Wallet** desse cartão exatamente como aparece na Wallet.

**Como funcionam os lançamentos "a confirmar"**
- A automação roda quando você aproxima o iPhone, **antes** de o banco aprovar. Por isso o gasto entra como **a confirmar**.
- Eles aparecem no topo da aba **Mês**, com **✓** (confirmar) e **×** (descartar).
- Se o pagamento for **recusado** e você tentar de novo com o mesmo valor em até 10 minutos, o app mantém **um lançamento só**.
- Quando você **importa a fatura ou o extrato**, cada lançamento que bater (mesmo valor e cartão, até 3 dias de diferença) é confirmado automaticamente, sem duplicar.
- Se passar de 5 dias sem aparecer na fatura, o app avisa: provavelmente foi recusado ou estornado.

> Na primeira vez, o iPhone pode pedir permissão para o atalho gravar o arquivo (Forma A) ou abrir o Safari (Forma B). Toque em **Permitir**.

---

## 4. Atalho 3: Aplicar ou resgatar investimento (opcional)

Para registrar uma aplicação ou um resgate em um investimento ou carteira cripto (ex.: Binance).

Monte como o **Atalho 1**, trocando a URL por:
```
ENDEREÇO?add=1&t=investimento&v=[Valor]&d=Aplicação&p=[Conta de origem]&i=[Investimento]
```
- `t=investimento` para **aplicação** ou `t=resgate` para **resgate**.
- `p` = código da **conta corrente** de onde o dinheiro saiu (ou para onde voltou).
- `i` = código do **investimento ou carteira cripto** (aparece em **Ajustes**).

> O app soma aplicações e subtrai resgates para mostrar o **valor estimado** do investimento. Rendimento, juros e cotação não entram.

---

## 5. Formas rápidas de usar os atalhos

| Forma | Como ativar |
|---|---|
| **Siri** | Diga o nome do atalho: *"E aí Siri, lançar gasto"* |
| **Tela de início** | No app Atalhos, toque e segure o atalho → **Compartilhar** → **Adicionar à Tela de Início** |
| **Widget** | Toque e segure a tela de início → **Editar** → **Adicionar Widget** → **Atalhos** |
| **Botão de Ação** (iPhone 15 Pro ou mais novo) | **Ajustes** → **Botão de Ação** → **Atalho** → escolha **Lançar gasto** |
| **Toque traseiro** | **Ajustes** → **Acessibilidade** → **Toque** → **Toque Traseiro** → **Toque Duplo** → **Lançar gasto** |

---

## 6. Referência: parâmetros do link

```
ENDEREÇO?add=1&v=VALOR&d=DESCRIÇÃO&c=CATEGORIA&p=CONTA&o=OBSERVAÇÃO
```

| Parâmetro | Obrigatório | O que é | Exemplo |
|---|---|---|---|
| `add=1` | sim | Indica que é um lançamento | `add=1` |
| `v` | sim | Valor (aceita `32,50`, `32.50` ou `R$ 32,50`) | `v=32,50` |
| `d` | não | Descrição | `d=Almoço` |
| `c` | não | Código da categoria. Sem ele, o app escolhe pela descrição | `c=restaurante` |
| `sc` | não | Subcategoria de `restaurante` ou `delivery`: `almoco`, `jantar` ou `lanche` (só delivery). Sem ele, o app sugere pela hora | `sc=almoco` |
| `p` | não | Código ou nome do cartão/conta | `p=nubankcredito` |
| `o` | não | Observação: o que foi de fato | `o=Almoço%20com%20a%20equipe` |
| `t` | não | `gasto` (padrão), `entrada`, `investimento` ou `resgate` | `t=entrada` |
| `i` | não | Código do investimento (com `t=investimento` ou `t=resgate`) | `i=binance` |
| `n` | não | Número de parcelas | `n=3` |
| `e` | não | Etiqueta de evento (várias separadas por vírgula) | `e=natal` |
| `pe` | não | Para quem é o gasto: nome de uma pessoa cadastrada em Ajustes → Pessoas, ou `casa` | `pe=ana` |
| `dt` | não | Data no formato AAAA-MM-DD (padrão: hoje) | `dt=2026-12-05` |
| `w=1` | não | Veio da automação da Wallet (entra "a confirmar") | `w=1` |

**Formato da automação da Wallet** (alternativa a `add=1`): `ENDEREÇO?wallet=TEXTO`, onde TEXTO é o valor, o estabelecimento e o cartão, um por linha, passados por **Codificar URL**. Exemplo: `?wallet=32%2C50%0AMERCADO%0ANubank`.

**Exemplo completo** (teste colando no Safari):
```
ENDEREÇO?add=1&v=32,50&d=Almoco&c=restaurante&p=nubankcredito
```

---

## 7. Problemas comuns

| Problema | Solução |
|---|---|
| O gasto não aparece no ícone da tela de início | Reinstale o ícone com **"Abrir como app web" desativado** (item 1.1) |
| Aparece "Informe um valor" | O parâmetro `v` está vazio. Confira a variável **Valor** na URL |
| Descrição com espaços ou acentos sai cortada | Faltou a ação **Codificar URL** antes de usar a descrição na URL |
| O gasto caiu no cartão errado | Confira o código em `p` (Ajustes do app) ou o **Nome na Wallet** do cartão |
| A automação da Wallet não roda | Confira se escolheu **Executar Imediatamente** e se o cartão está marcado na automação |
| O app abriu, mas a tela ficou em branco | Feche a aba do Safari e tente de novo; confira se o **ENDEREÇO** termina com `/` |
| Os dados sumiram | O Safari pode apagar dados de sites após muitos dias sem uso. Restaure o último **backup** em Ajustes |

---

Os atalhos só abrem o endereço do próprio app. Nenhum dado é enviado para outro lugar: tudo fica salvo no seu iPhone.
