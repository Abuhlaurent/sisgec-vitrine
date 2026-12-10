# Multas

As autuações de trânsito das viaturas da OM, a **indicação do condutor** e a baixa do boleto. Multa é o custo de frota que mais se perde por **prazo**, não por valor — e por isso este módulo gira em torno de dois relógios.

> [!NOTE]
> Ao final deste capítulo, o usuário saberá:
>
> - lançar uma notificação e anexar o PDF;
> - indicar o condutor ao órgão autuador, com a sugestão do sistema;
> - dar a multa por paga, com valor e comprovante;
> - ler os quatro números do resumo e os alertas de prazo.

## 1. Os dois prazos

Uma multa tem dois relógios correndo, e o caro vence primeiro:

| Prazo | O que é |
|---|---|
| Indicação do condutor | A OM, proprietária da viatura, tem prazo para apontar quem dirigia (CTB art. 257, §7º) |
| Boleto | Pago até o vencimento, com desistência do recurso, cai **20%** (CTB art. 284) |

> [!WARNING]
> **PERDER O PRAZO DA INDICAÇÃO NÃO É ATRASO: É OUTRA MULTA**
>
> Perdido o prazo de indicar, a infração fica com a OM **e** vem uma segunda multa, do §8º, no valor da original multiplicado pelo número de infrações iguais. Por isso o sistema classifica os dois prazos em separado: um painel que mostrasse só o boleto esconderia justamente o prazo que custa mais caro.

## 2. O resumo e os alertas

No alto da tela, quatro números:

![Lista de multas](img/16-multas/01-lista.png)

| Cartão | O que mostra |
|---|---|
| Multas em aberto | Quantas estão abertas ou em recurso |
| Valor em aberto | Quanto isso soma |
| Boletos vencidos | Boletos com prazo já perdido |
| Indicação vencendo ou perdida | Prazos de indicação a até 7 dias ou já perdidos |

Cada linha da lista traz um sinal de prazo, sempre o **pior** dos dois. Passe o mouse sobre ele para ver as duas pendências.

| Alerta | O que quer dizer |
|---|---|
| Prazo perdido | A data já passou |
| Vence em até 7 dias | Dá para pagar sem correria |
| Sem prazo cadastrado | Ninguém informou o vencimento |
| No prazo · Condutor indicado · Resolvida · Não se aplica | Nada a fazer por prazo |

> [!NOTE]
> **O AVISO AQUI É DE 7 DIAS, E NÃO DE 30**
>
> O boleto inteiro costuma viver 30 dias: avisar com 30 seria avisar sempre, desde o primeiro dia — e alerta que está sempre ligado não é alerta. Sete dias é o que dá para o pagamento correr na S4 sem correria.

> [!WARNING]
> **"SEM PRAZO CADASTRADO" NÃO É MULTA EM DIA**
>
> Multa aberta sem vencimento informado tem classe própria. É a notificação lançada às pressas, só com o número do auto e o valor — justamente a que ninguém conferiu.

A **situação** da multa é o que alguém decidiu: Aberta, Em recurso, Paga ou Cancelada. "Vencida" não é decisão, é data: o sistema a calcula a cada leitura, e não a grava.

## 3. Lançar uma notificação

1. Clique em **Lançar notificação**.
2. Escolha a **viatura** (obrigatório). Só aparecem as viaturas da sua OM.
3. Informe o **AIT** — número do auto de infração (obrigatório).
4. Informe a **data e hora da infração** (obrigatória). O horário importa: é ele que diz quem dirigia.
5. Preencha **órgão autuador** (DETRAN, PRF, CET...), **enquadramento** no CTB (ex.: 218, I) e a **gravidade**:

![Lançar notificação](img/16-multas/02-lancar.png)

| Gravidade | Pontos (CTB art. 259) |
|---|---|
| Leve | 3 |
| Média | 4 |
| Grave | 5 |
| Gravíssima | 7 |

6. Informe o **valor**, o **vencimento do boleto** e o **prazo para indicar o condutor**.
7. Preencha **local**, **descrição** e **observação**, se houver.
8. Anexe a **notificação em PDF**.
9. Clique em **Lançar**.

O sistema recusa o AIT que já foi lançado na OM (maiúsculas e minúsculas não contam: "sp-123" e "SP-123" são o mesmo auto) e o anexo que não é um PDF de verdade.

> [!TIP]
> **O CONDUTOR NÃO É PEDIDO AQUI**
>
> Quando a notificação chega, quase nunca se sabe quem dirigia. Lance a multa assim mesmo: deixá-la fora do sistema até descobrir é perder o prazo de vista.

## 4. Indicar o condutor

O sistema **sugere** quem dirigia e diz de onde tirou o palpite, para quem indica conferir em vez de confiar:

![Indicar o condutor](img/16-multas/03-indicar.png)

| Origem da sugestão | O que significa |
|---|---|
| Motorista escalado na missão, viatura saiu em ... | A viatura estava em viagem (Capítulo 5) na hora da infração, e a missão (Capítulo 4) tem motorista escalado para ela |
| Motorista escalado na missão (sem saída registrada no horário — confira) | Não há viagem registrada naquela hora, mas a viatura estava numa missão daquele dia |
| Viatura fora desde ..., sem motorista registrado na missão | O sistema sabe que a viatura estava na rua, mas não quem a dirigia |
| Mais de um motorista escalado no dia | Duas missões no mesmo dia com motoristas diferentes: confira as missões |
| Sem viagem nem missão da viatura registradas no dia | Não há de onde tirar |

1. Na linha da multa, clique no ícone de **indicar o condutor**.
2. Clique em **Quem dirigia?** e confira a sugestão.
3. Escolha o **condutor (militar)** (obrigatório) e clique em **Indicar**.

> [!WARNING]
> **O SISTEMA SUGERE, QUEM DECIDE É VOCÊ**
>
> Indicar transfere os pontos para a CNH do militar escolhido. A sugestão só preenche o campo; a indicação fica na **Auditoria** com o nome de quem a fez e a hora.

> [!TIP]
> **A SAÍDA REGISTRADA PAGA ESTA CONTA**
>
> A sugestão é boa quando a saída e a chegada da viatura são registradas (Capítulo 5) e a missão tem motorista escalado. Viatura que sai sem registro chega aqui sem sugestão — e aí a indicação depende da memória de alguém, dentro de um prazo que, perdido, gera outra multa.

## 5. Dar por paga

1. Na linha da multa, clique no ícone de **dar por paga**.
2. Informe o **valor pago** e a **data do pagamento**. A janela mostra o valor cheio e o valor com o desconto de 20%.
3. Anexe o **comprovante em PDF**.
4. Clique em **Dar por pago**.

![Dar por paga](img/16-multas/04-pagar.png)

O valor pago é informado, e não calculado: é ele que registra se o desconto foi aproveitado ou se houve juros.

> [!WARNING]
> **PAGAR NÃO INDICA O CONDUTOR**
>
> Se o condutor ainda não foi indicado, a janela avisa. Pagar não transfere ponto nenhum: sem indicação, eles ficam com a OM.

## 6. Corrigir e excluir

| Ícone | Ação |
|---|---|
| Pessoa com visto | Indicar o condutor |
| Carteira | Dar por paga |
| Lápis | Corrigir o que foi digitado, inclusive a situação (aberta, em recurso, cancelada) e o PDF |
| Lixeira | Excluir — só para lançamento feito por engano |

Multa que o órgão **cancelou** não se exclui: marque-a como **Cancelada** no lápis. É o registro que prova que a OM tratou o caso se o mesmo AIT reaparecer. Multa **paga** também não se exclui: é o lançamento de uma despesa.

Na lista, a busca procura por AIT, órgão, enquadramento, descrição e local. O seletor ao lado mostra **em aberto e em recurso**, **todas** ou uma situação. Os anexos — notificação e comprovante — abrem pela própria linha.

## 7. Quem acessa

| Permissão | Perfis com acesso de fábrica |
|---|---|
| Multas — consultar | S4/Fisc Adm, Aux S4/Fisc Adm OM, Ges Frota, Cmt do Gda, Cmt Cia OM e Auditor |
| Multas — lançar, indicar condutor e baixar | S4/Fisc Adm, Aux S4/Fisc Adm OM e Ges Frota |

O Administrador do Sistema ajusta na matriz de permissões, em Configurações.

## 8. Resumo

> [!TIP]
> - São **dois prazos**: o do boleto e o da **indicação**, que é o caro.
> - Perder a indicação traz **outra multa**, não juros.
> - O aviso é de **7 dias**, de propósito.
> - **Sem prazo cadastrado** é classe própria, não "em dia".
> - A sugestão de condutor vem da **viagem** e da **missão**: quem registra a saída indica com prova.
