# Gerador de Parcelas

Ferramenta única em HTML (sem instalação, sem backend) para gerar a relação de parcelas de um parcelamento, pronta para copiar e colar em planilhas ou no Nibo — e para emitir uma Ficha de Parcelamento em PDF.

**Acesse em:** https://gestaorondaalarmes-lgtm.github.io/parcelamento-simulacao/

## O que ela faz

A partir do valor total, número de parcelas, competência e vencimento inicial, gera (ao clicar em **Gerar**) uma tabela com:

| Referência | Valor da Parcela | Competência | Vencimento | Descrição |
|---|---|---|---|---|

- **Valor da parcela**: divisão exata em centavos (sem erro de arredondamento) — se sobrar centavo, ele é distribuído nas primeiras parcelas.
- **Competência**: fixa em todas as linhas (é uma parcela de uma compra, não uma recorrência mensal).
- **Vencimento**: avança um mês por parcela a partir da data inicial, ajustando automaticamente o dia em meses mais curtos (ex.: dia 31 → último dia de fevereiro) e virando o ano corretamente.
- **Referência**: `PARC. X/X`, com prefixo opcional de Nota Fiscal (ex.: `NFe 999 PARC. 1/12`).
- **Descrição**: `Fatura Mensal Ref. MM/AAAA`, com o número da parcela ao final quando habilitado (ex.: `Fatura Mensal Ref. 01/2026 - 01/12`).

## Campos do formulário

- **Valor total** — com máscara de moeda automática.
- **Nº de parcelas**
- **Competência** — data completa; define o mês fixo usado na tabela, na descrição e no período.
- **Vencimento inicial**
- **Nota Fiscal** (Sim/Não) — se Sim, abre Tipo (NFe / NFS / Outros) e o número da nota, que passam a compor a Referência.
- **Nº da parcela na descrição** (Sim/Não) — controla se a Descrição traz o `X/X` no final.
- **Fornecedor** e **CNPJ** *(opcionais)* — CNPJ com máscara automática no padrão brasileiro (`00.000.000/0000-00`). Aparecem apenas na Ficha em PDF, quando preenchidos.
- **Período** — calculado automaticamente a partir da Competência (1º ao último dia do mês, ex.: `Periodo: 01/12/2026 a 31/12/2026`). Clique no texto para copiar.
- **Botão Gerar** — dispara a geração da tabela.

## Importar Excel

Além do preenchimento manual, o botão **Importar Excel** (em Fatura / Duplicatas) lê a planilha padrão de parcelas (`.xlsx`) e já gera a tabela. O arquivo é lido no próprio navegador; nada é enviado para fora.

- Colunas usadas, localizadas pelo nome: **Parcela**, **Vencimento**, **Valor Original** (obrigatórias) e **Competência**. As demais são ignoradas.
- Cada parcela mantém o **valor e o vencimento exatos da planilha**; não há nova divisão nem recálculo de datas, mesmo ao clicar em **Gerar** de novo.
- A última linha, sem vencimento, é tratada como total: não vira parcela e serve para conferir a soma.
- Linha com valor ou data inválida bloqueia a importação e é indicada na mensagem.
- Alterar à mão o valor total, o nº de parcelas ou o vencimento inicial desfaz a importação e volta ao cálculo manual.

## Registro parcial

Abaixo da tabela principal, um seletor **"Considerar a partir da parcela"** monta uma segunda tabela somente com a parcela escolhida em diante (ex.: da 7ª à última), com o **total somado** dessas parcelas e botão para copiar esse valor.

## Copiar e colar

- Clique em qualquer célula (ou no ícone de cópia em Referência/Descrição) para copiar só aquele valor.
- Botão **Copiar tabela** copia todas as linhas em formato TSV (compatível com Excel/Nibo), com ou sem cabeçalho.

## Ficha de Parcelamento em PDF

Botão **Gerar PDF**, ao lado de Copiar tabela, abre uma **pré-visualização em tela cheia** da "Ficha de Parcelamento — Fornecedores" antes de qualquer impressão:

- Cabeçalho: `RONDA ALARMES CNPJ 07.501.719/0001-55`, título do documento e, se preenchidos, Fornecedor/CNPJ.
- Bloco de dados: Fatura Mensal (período), Competência e Valor Total.
- Seção **Fluxo de Pagamento** com a tabela completa de parcelas e um totalizador ao final.
- Layout A4, com paginação calculada dinamicamente: se a lista não couber em uma página, as seguintes repetem apenas o cabeçalho da tabela e trazem rodapé **Página X de Y**.
- Botão **Imprimir** na própria prévia aciona a impressão do navegador, já com o nome de arquivo sugerido no padrão `Parcelamento Fornecedor_Periodo 01/11/2025 a 30/11/2025_R$ 22.013,27` (use "Salvar como PDF" no destino de impressão).

## Publicação

Arquivo hospedado via GitHub Pages a partir da raiz do repositório (`main` / `root`). Como o Pages serve automaticamente o arquivo `index.html`, o deploy exige que o arquivo principal tenha exatamente esse nome, em minúsculas.
