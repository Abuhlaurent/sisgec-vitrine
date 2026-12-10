# Viaturas

O cadastro da frota: cada viatura com placa EB, modelo, combustível, a categoria de habilitação que exige do motorista e a sua situação. É daqui que Missões, Movimentações e Abastecimento tiram as viaturas que oferecem.

> [!NOTE]
> Ao final deste capítulo, o usuário saberá:
>
> - consultar a frota e filtrar por situação e por OM;
> - cadastrar uma viatura, uma a uma ou por planilha;
> - mudar a situação de uma viatura (operacional, em manutenção, inativa);
> - por que a categoria de habilitação precisa estar preenchida;
> - acompanhar o vencimento do licenciamento, do seguro e da inspeção;
> - controlar os pneus: montagem, medição de sulco, rodízio e recapagem.

## 1. A lista de viaturas

![Lista de viaturas](img/02-viaturas/01-lista.png)

A busca procura por placa, nomenclatura, modelo, chassi, número de patrimônio e RENAVAM. Ao lado, dois filtros:

- **Situação:** todas, operacional, em manutenção ou inativa;
- **OM:** aparece só para quem enxerga mais de uma OM, como o Administrador do Sistema.

Acima da tabela ficam o total e a contagem por situação. Esses números são da frota inteira, não só da página exibida. A coluna **Cat** é a categoria de habilitação que a viatura exige do motorista. Cada coluna com setas pode ser ordenada.

| Ícone | Ação |
|---|---|
| Lápis | Editar a viatura |
| Lixeira | Excluir a viatura |

Quem só tem permissão de consultar não vê os botões **Nova Viatura**, **Importar Planilha** e a coluna **Ações**.

## 2. Situação e disponibilidade

São dois campos diferentes, mas amarrados:

| Situação (status) | Disponibilidade |
|---|---|
| Operacional | Disponível ou Indisponível, à escolha |
| Em manutenção | Sempre Indisponível |
| Inativa | Sempre Indisponível |

**Só a viatura Operacional pode estar Disponível.** Ao escolher "Em manutenção" ou "Inativa", o campo de disponibilidade trava em "Indisponível" e a tela explica o motivo.

![Viatura em manutenção](img/02-viaturas/03-editar-em-manutencao.png)

## 3. Cadastrar uma viatura

1. Clique em **Nova Viatura**.
2. **OM Responsável:** o Administrador escolhe a OM. Para os demais, a viatura nasce na própria OM.
3. Preencha **EB/Placa** e **Nomenclatura** (obrigatórios), e o **Modelo**.
4. Escolha a **Categoria da Habilitação** que o motorista precisa ter (A a E). "Não definida" deixa o campo em branco, mas a viatura fica sem receber motorista em Missões até ser preenchida.
5. Informe chassi, número de patrimônio e quilometragem, se tiver.
6. Escolha o **Combustível**: OD S10, OD S500 ou Gasolina.
7. Defina **Status** e **Disponibilidade**.
8. Em **Documentos da viatura**, preencha só o que ela tem (ver a seção 4) e clique em **Cadastrar**.

![Nova viatura](img/02-viaturas/02-nova-viatura.png)

> [!WARNING]
> **CATEGORIA DE HABILITAÇÃO**
>
> Missões usa essa categoria para conferir se o motorista escalado é habilitado para a viatura. Viatura sem categoria não recebe motorista, e a tela de Missões avisa quantas estão nessa situação.

> [!NOTE]
> **COMBUSTÍVEL**
>
> O combustível cadastrado é o que o Abastecimento preenche sozinho no pedido. Viatura com combustível fora das três opções não consegue pedir abastecimento.

## 4. Documentos da viatura

O cadastro guarda a validade de três documentos: o **licenciamento (CRLV)**, o **seguro** e a **inspeção** (por exemplo, CIV/CIPP do caminhão-tanque ou o tacógrafo), além do **RENAVAM** e do número da **apólice**. Todos são opcionais.

![Documentos da viatura](img/02-viaturas/05-documentos.png)

> [!NOTE]
> **EM BRANCO É "NÃO SE APLICA"**
>
> A viatura de placa EB é licenciada pela própria Força e normalmente não tem seguro. Por isso o documento em branco não vira pendência: o alerta só olha as validades preenchidas. O RENAVAM, quando preenchido, é único por OM.

A coluna **Documentos** mostra a pendência mais grave da viatura; passando o mouse, aparecem as três validades. Acima da tabela, a legenda conta a frota inteira em quatro situações, e o seletor ao lado filtra por elas:

| Situação | Quando |
|---|---|
| Documento vencido | Alguma validade já passou |
| Vence em até 30 dias | Alguma vence nos próximos 30 dias (vencer hoje ainda conta aqui) |
| Sem documento cadastrado | Nenhuma das três validades preenchida |
| Em dia | Todas as preenchidas estão dentro da validade |

O alerta avisa e não bloqueia: documento vencido não muda a disponibilidade da viatura. Quem decide é o Cmt.

## 5. Pneus

A aba **Pneus**, no alto da tela, controla a rodagem da frota. Usa a mesma permissão de Viaturas: quem só consulta vê, quem edita cadastra e movimenta.

![Pneus da frota](img/02-viaturas/06-pneus-frota.png)

- **Por viatura**: a lista mostra, para cada viatura, quantas posições de rodagem têm pneu e a pior situação entre eles. Clique numa viatura para ver o desenho por eixo, com cada posição e o pneu montado nela. Posição sem pneu aparece vazia, de propósito.
- **Todos os pneus**: o estoque inteiro, com filtro por estado (montado, em estoque, na recapagem, descarregado) e por situação.

![Rodagem de uma viatura, por eixo](img/02-viaturas/07-pneus-viatura.png)

O trabalho segue esta ordem:

1. **Cadastrar pneu**: número de fogo (único na OM), medida, marca, limite de vida útil em km e valor pago. O pneu nasce **em estoque**.
2. Escolha o **arranjo de rodagem** da viatura (leve, 4x4, toco, 6x6, truck, reboque). Sem escolha vale o padrão de 4 pneus e 1 estepe.
3. **Montar aqui**, numa posição vazia, informando o **odômetro**. É dessa leitura que sai o km do pneu; leitura maior que a do cadastro atualiza a quilometragem da viatura (menor não recua).
4. **Medir sulco** de tempos em tempos. A medição ganha da estimativa de km.
5. **Rodízio**: troca as posições sem zerar o km dos pneus. O aviso de atraso vem a cada 10.000 km.
6. **Remover**, escolhendo o destino: estoque, recapagem ou sucata. Ao voltar da recapagem, registre a **volta da recapagem**: o pneu ganha uma vida nova e a contagem de km recomeça.

| Situação | Quando |
|---|---|
| Trocar | Sulco abaixo de 1,6 mm (mínimo legal) ou limite de km estourado sem medição |
| Sem referência | Nem sulco medido nem limite cadastrado, ou rodagem com posição vazia |
| Atenção | Sulco até 3,0 mm, 80% do limite de km, ou limite passado com sulco bom |
| Em dia | Medido ou estimado com folga |

O **R$/km** aparece quando há valor pago e km rodado: é a comparação entre marcas e entre pneu novo e recapado. Nada aqui bloqueia a viatura: o controle avisa, quem decide é o Cmt.

## 6. Importar por planilha

![Importar viaturas](img/02-viaturas/04-importar-planilha.png)

Para cadastrar a frota de uma vez:

1. Clique em **Importar Planilha**.
2. Escolha o arquivo **.csv**, **.xlsx** ou **.xls**. A primeira linha precisa ter os cabeçalhos.
3. Clique em **Importar**. O sistema mostra quantas linhas entraram e o erro de cada uma que ficou de fora.

| Coluna | Obrigatória |
|---|---|
| Placa EB | Sim |
| Nomenclatura | Sim |
| Modelo, Categoria, Categoria HAB, Status, Combustível | Não |

A planilha pode trazer também **Sigla OM**, **Chassi**, **Patrimônio** e **Quilometragem**. Sem a sigla, a viatura vai para a OM de quem importa. Uma linha é recusada quando:

- a placa já existe naquela OM (a placa é única por OM);
- a sigla da OM não existe;
- quem importa não tem permissão sobre aquela OM;
- o status não é um dos três válidos.

## 7. Excluir

A lixeira pede confirmação. O sistema recusa excluir a viatura que já tem registros ligados a ela (missões, movimentações, abastecimentos). Nesse caso, mude o status para **Inativa**: ela sai do emprego e o histórico fica.

## 8. Resumo

> [!TIP]
> - **Só a Operacional fica Disponível**: em manutenção e inativa travam como indisponíveis.
> - Preencha a **categoria de habilitação**, ou a viatura não recebe motorista em Missões.
> - O **combustível** do cadastro é o que o pedido de abastecimento usa.
> - Planilha: **Placa EB** e **Nomenclatura** bastam, e a placa é única por OM.
> - Viatura com histórico não se exclui: **inative**.
> - **Documentos**: preencha só o que a viatura tem; a viatura sem nenhuma validade aparece como **sem documento cadastrado**, nunca como em dia.
> - **Pneus**: o km do pneu sai do **odômetro** informado na montagem; pneu sem sulco e sem limite é **sem referência**, nunca em dia.
