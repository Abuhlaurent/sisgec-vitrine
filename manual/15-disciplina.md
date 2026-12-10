# Disciplina

O módulo acompanha a disciplina dos cabos e soldados de cada Companhia, do **Fato Observado (FO)** até a **nota no BI**, seguindo o Regulamento Disciplinar do Exército (RDE, Decreto nº 4.346/2002).

O sistema não pune ninguém. Ele guarda os fatos, lembra os prazos, confere se a punição está dentro do RDE e redige a nota no padrão da 4ª parte (Justiça e Disciplina) do BI do batalhão. Quem decide é o Cmt Cia, e o que vale é o que o BI publicar.

> [!NOTE]
> Ao final deste capítulo, o usuário saberá:
>
> - lançar FO positivo e negativo, faltas e atrasos;
> - decidir um FO (advertência verbal, arquivar ou abrir FATD);
> - conduzir uma FATD do ciente à publicação;
> - ler o quadro da Cia e a ficha disciplinar do militar.

## 1. Quem usa

| Quem | Perfil | O que faz |
|---|---|---|
| Sargenteante | Sargenteante | Lança FO, faltas e atrasos. Abre a FATD quando o Cmt Cia mandar, registra o ciente, a defesa e o BI que publicou. |
| Comandante de Companhia | Cmt Cia | Decide o FO e a FATD. Pode prorrogar prazos e lançar punições de antes do sistema. |

Cada um vê **só a própria Cia**. A Cia é informada pelo Administrador no cadastro do usuário, no campo **Disciplina: Cia que acompanha**. Nenhum outro perfil, nem o Auditor, vê o módulo.

> [!WARNING]
> Toda abertura de ficha fica registrada na Auditoria (quem abriu, de quem e quando). Disciplina é dado pessoal: não imprima nem envie fichas além do necessário.

## 2. O ciclo

1. O **Sargenteante** lança o FO negativo. O Cmt Cia recebe o aviso no sino.
2. O **Cmt Cia** decide em até **8 dias úteis** (art. 12, § 6º):
   - **Advertência verbal**: vai só para a ficha, não para o BI (art. 25);
   - **Arquivar**: não houve transgressão (diga por quê);
   - **Abrir FATD**: o Sargenteante recebe o aviso para abrir.
3. O **Sargenteante** confere o **número do processo** e imprime o formulário (Anexo V), entrega ao militar e registra a data do **ciente**. A partir do dia seguinte correm **3 dias úteis** para a defesa.
4. O **Sargenteante** registra a defesa: apresentada (com um resumo), renúncia, ou inércia (só depois do prazo, com duas testemunhas).
5. O **Cmt Cia** escreve a conclusão e decide: causa de justificação (art. 18) ou punição, com o enquadramento no Anexo I (busque pelo número ou por uma palavra, como "atrasado"), atenuantes, agravantes e classificação. Para impedimento, detenção e prisão, informa o **local** (já vem preenchido com as dependências da OM) e a data **a contar de**.
6. O sistema redige a **nota para o BI**. O Sargenteante a copia, leva à S1 e, quando o BI sair, registra o número e a data. A punição entra na ficha.

### Número do processo

A FATD é numerada **por Cia, no ano**: "Processo Nr 069/Cia Mnt". O sistema sugere o próximo número da Cia; ao abrir a FATD, o Sargenteante pode corrigir para seguir o livro de processos. Número repetido na mesma Cia é recusado.

### A nota

Sai como a Cia publica: título "Nota de Punição - Pelo Cmt SU" (ou "Pelo Cmt OM"), o texto com o enquadramento, a classificação, o comportamento, o processo e o "Em consequência". Se a data "a contar de" ficar em branco, a nota sai com ____ para preencher.

### Dia da liberdade

O dia do início conta como o **1º dia**, mesmo que o BI saia à tarde e o militar fique só para o pernoite (frações de dia contam como dia inteiro, como no Código Penal Militar). **10 dias a contar de 18 terminam no dia 27**, e a nota diz: "Deverá ser posto em liberdade após a Parada Diária, do dia 27". Esse mesmo dia 27 é o último dia de cumprimento, de onde conta o prazo do comportamento (art. 63).

> [!TIP]
> Os prazos contam só dias úteis. Os feriados vêm dos **dias vermelhos** da Escala de Serviço: mantenha-os em dia.

## 3. O que o sistema confere

- A punição tem de caber na classificação (art. 37): leve vai de advertência até 10 dias de impedimento; média, de repreensão até detenção; grave, prisão.
- Só com atenuantes, a punição não chega ao teto da faixa (art. 37, II).
- O Cmt Cia aplica a cabo e soldado até **20 dias de detenção** (Anexo III). Prisão é só do Cmt OM (art. 38). Acima disso, a FATD vai **ao Cmt OM**, e o Cmt Cia registra no sistema a decisão que voltar.
- A advertência decidida na FATD também não vai a BI.

## 4. Pendências

A aba **Pendências** mostra o que espera alguém: os FO sem decisão, com o prazo, e as FATD em andamento, com a etapa. O prazo fica amarelo perto do fim e vermelho quando vence.

## 5. Quadro da Cia

Uma linha por cabo e soldado, com os números do ano: FO positivos e negativos, faltas, atrasos, dispensas publicadas em BI (com os dias), punições, e o que está em aberto. Clique no militar para abrir a ficha.

O **comportamento** (art. 51) é calculado pelas punições registradas. Ele orienta, mas o que vale é a classificação publicada em BI. Para o cálculo sair certo:

- lance na ficha as **punições de antes do sistema** (botão **Punição anterior**);
- para quem veio de outra OM já classificado, informe o **comportamento de partida**.

Como o sistema conta (art. 51 e art. 63):

| Para | Quando |
|---|---|
| **Mau** | mais de 2 prisões em 1 ano, ou prisão acima de 20 dias |
| **Insuficiente** | 2 prisões em 1 ano, ou mais de 2 em 2 anos |
| Mau → Insuficiente | 2 anos sem punição |
| Insuficiente → Bom | 1 ano sem punição |
| Bom → Ótimo | 5 anos com no máximo 1 detenção |
| Ótimo → Excepcional | 9 anos sem punição, só contando o tempo em bom ou ótimo |

- Equivalência: 1 prisão = 2 detenções; 1 detenção = 2 repreensões.
- Advertência e impedimento não contam (§ 5º).
- O prazo conta da data do BI na repreensão, e do **último dia de cumprimento** na detenção e na prisão.

## 6. Carômetro

A aba **Carômetro** mostra a foto 3x4 de cada cabo e soldado da Cia, em ordem de número. Clique no militar para:

- **incluir** ou **trocar** a foto (JPG, PNG ou WEBP; pode ser foto de celular);
- **retirar** a foto;
- abrir a **ficha disciplinar**.

O sistema recorta a foto no centro, no formato 3x4, e apaga os dados do celular gravados nela (como o local onde foi tirada). Marque **Só quem está sem foto** para ver quem falta. Quem inclui e troca foto é o Sargenteante e o Cmt Cia.

## 7. Ficha disciplinar

A ficha reúne a foto 3x4, os FO, as FATD, as punições e as dispensas do militar. Clique na foto para incluir ou trocar. O botão **Ficha (Anexo VI)** imprime, com a foto no canto, a ficha disciplinar individual no modelo do RDE. A advertência some da contagem depois de um ano e o impedimento depois de dois (art. 59, §§ 7º e 8º).

> [!NOTE]
> O formulário da FATD é impresso pelo próprio sistema, com o relato do FO. O ciente e a defesa do militar continuam no papel, assinados; no sistema ficam as datas e um resumo.
