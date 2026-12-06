# Minhas Finanças — como colocar no iPhone

São 3 etapas: (1) publicar o app, (2) abrir no iPhone e carregar seus dados, (3) criar o Atalho.

> **Importante:** no GitHub vão **somente** `index.html`, `icon-180.png`, `favicon-32.png`, `README.md` e `ATALHOS.md`. Esses arquivos não têm nenhum dado seu.
> Este guia (`COMO-INSTALAR.md`) é só para você e **não** vai para o GitHub, porque cita seus cartões e contas.
> **Nunca publique** `dados-iniciais.json` nem `transacoes.csv`: eles têm seus lançamentos e valores.

---

## 1. Publicar o app (GitHub Pages, gratuito, ~10 min)

1. Crie uma conta em github.com. O nome de usuário aparece no endereço do site, então prefira um apelido neutro.
2. Clique em **New repository** → nome: `financas` → **Public** → **Create repository**.
3. Clique em **uploading an existing file** e envie **somente** `index.html`, `icon-180.png`, `favicon-32.png`, `README.md` e `ATALHOS.md` → na mensagem do commit escreva `Beta 0.2` → **Commit changes**.
4. Vá em **Settings → Pages** → *Branch*: `main` e `/ (root)` → **Save**.
5. Em 1–2 minutos aparece o endereço, algo como `https://SEU-USUARIO.github.io/financas/`

Para atualizar o app depois, siga a seção **"Como publicar uma nova versão"** do `README.md`: atualize a versão no `index.html`, registre as mudanças no histórico e envie os arquivos. Seus dados no iPhone não são afetados.

## 2. Abrir no iPhone e carregar seus dados

1. Passe o `dados-iniciais.json` para o iPhone (iCloud Drive, OneDrive ou AirDrop) e salve no app **Arquivos**.
2. Abra o endereço do app no **Safari** → **⚙︎ → Importar backup** → escolha o `dados-iniciais.json`.
   Ele já vem com seus cartões e contas cadastrados (C6, Nubank, Vale-alimentação, Banrisul, Banco do Brasil e Dinheiro), os lançamentos, os reembolsos, as metas e o plano.
3. Para colocar na tela de início: **Compartilhar (□↑) → Adicionar à Tela de Início**.
   - Se aparecer **"Abrir como app web"**, **desative**. Assim o ícone e o Atalho usam o mesmo armazenamento.

Os dados ficam **só no seu iPhone**. Uma vez por semana use **⚙︎ → Exportar backup** e salve no iCloud Drive.

## Cadastrar cartões e contas (para quem começa do zero)

Em **⚙︎ → Cartões e contas**, informe o nome e o tipo de cada um:

| Tipo | Campo extra | Para quê |
|---|---|---|
| Cartão | dia de vencimento | aparece no resumo do mês |
| Conta | saldo atual | é atualizado sozinho ao importar um OFX ou um print com "Saldo" |
| Vale (VA/VR) | crédito por mês | mostra quanto ainda tem disponível no mês |
| Dinheiro | — | — |

Cada cartão ou conta ganha um **código** (ex.: `nubank`), que é o que se usa no Atalho.

## Importar faturas e extratos (aba Lançar)

**Arquivo CSV ou OFX**: Lançar → **Arquivo** → escolha o cartão ou conta → escolha o arquivo.
- Funciona com o CSV do Nubank, do C6 e da maioria dos bancos (colunas de data, descrição e valor), e com OFX.
- O C6 manda o CSV dentro de um `.zip` com senha: extraia o arquivo antes (no computador ou num app de arquivos do iPhone).
- Antes de importar aparece uma **tela de conferência**: dá para corrigir descrição, valor, data, categoria e gasto/entrada de cada item.
- Lançamentos que já existem e pagamentos de fatura vêm **desmarcados**. Assim você pode importar a mesma fatura de novo sem duplicar nada.

**Prints**: Lançar → **Print** → escolha o cartão ou conta → selecione um ou vários prints.
- O texto é reconhecido **no próprio iPhone**. A imagem não é enviada a ninguém.
- Na primeira vez o leitor baixa cerca de 15 MB (precisa de internet só nessa hora). Cada print leva alguns segundos.
- Prints que se sobrepõem não geram lançamentos repetidos.
- Itens com **"confira a data"** tiveram a data mal lida: confira antes de importar.
- Em prints de **conta**, o app procura o "Saldo" para atualizar o saldo da conta. Valores com "−" viram saída e com "+" viram entrada.
- **Dica:** prefira prints da lista de lançamentos sem zoom, um após o outro, rolando a tela.

## Observação: o que foi de fato cada compra

A fatura costuma mostrar o mesmo nome para compras diferentes ("AMAZON MARKETPLACE", "MERCADOLIVRE"…). Use a **Observação** para registrar o que foi comprado:
- **Ao lançar manualmente**: campo *Observação (opcional)*.
- **Ao importar CSV, OFX ou prints**: cada item da tela de conferência tem um campo de observação.
- **Depois**: toque no **✎** ao lado de qualquer lançamento para escrever, alterar ou apagar a observação.

Quando há observação, ela vira o título do lançamento e o nome da fatura aparece embaixo, em letra menor. Em compras parceladas, as parcelas no Plano também usam a observação.

## 3. Atalho "Registrar gasto" (funciona com a Siri)

No app **Atalhos** → **+** → adicione estas ações, nesta ordem:

1. **Pedir Entrada** → tipo *Número* → `Quanto?`
2. **Pedir Entrada** → tipo *Texto* → `Com o quê?`
3. **Codificar URL** → entrada: o texto do passo 2
4. **Lista**: `restaurante` · `mercado` · `combustivel` · `saude` · `lazer` · `compras` · `transporte` · `assinaturas` · `presentes` · `carro` · `pet` · `terceiros` · `outros`
5. **Escolher da Lista** → `Categoria?`
6. **Lista** com os códigos dos seus cartões e contas (veja em ⚙︎), ex.: `c6` · `nubank` · `va` · `debito` · `dinheiro`
7. **Escolher da Lista** → `Pago com?`
8. **URL**: `https://SEU-USUARIO.github.io/financas/?add=1&v=[Número]&d=[URL Codificada]&c=[Categoria]&p=[Conta]`
9. **Abrir URLs**

Dê o nome **Registrar gasto** e diga *"E aí Siri, registrar gasto"*.
Parâmetros extras opcionais: `&o=OBSERVAÇÃO` (o que foi de fato; use **Codificar URL** nela também), `&n=3` (parcelado em 3x) e `&t=entrada` (registra como entrada).

Para o Atalho perguntar a observação, inclua depois do passo 3: **Pedir Entrada** (texto, `O que foi? (opcional)`) → **Codificar URL**, e acrescente `&o=[URL Codificada 2]` no fim da URL do passo 8.

**Automação com Apple Pay (uma só para todos os cartões):** veja a seção 3 do `ATALHOS.md` (Texto de 3 linhas → Codificar URL → `ENDEREÇO?wallet=` → Abrir URLs).

## O que cada tela faz

- **Mês**: gasto do mês, quanto ainda pode gastar (total e por dia), resumo de cada cartão, conta e vale, e cada categoria em relação ao teto. Vale-alimentação, reembolsos e pagamentos de fatura não contam como gasto.
- **A receber**: quanto cada pessoa te deve, parcela por parcela, e o botão **Copiar mensagem de cobrança** para o WhatsApp.
- **Lançar**: manual (gasto ou entrada, à vista ou parcelado), arquivo CSV/OFX ou prints.
- **Metas**: valor alvo, quanto já foi guardado e prazo.
- **Plano**: projeção mês a mês do que entra, do que sai e da reserva livre.
- **⚙︎ Ajustes**: cartões e contas, renda prevista, reserva, tetos por categoria, backup e o link para o Atalho.
