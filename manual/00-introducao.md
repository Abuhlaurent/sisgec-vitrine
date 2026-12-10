# Introdução

O **SISGEC — Sistema de Gestão e Controle** reúne num só lugar o que as seções de uma OM costumam controlar em planilhas soltas: viaturas, missões, combustível, efetivo, escala de serviço, TAF e TAT, notas fiscais, multas de trânsito e deslocamentos. Cada módulo deste manual é um capítulo, com o passo a passo e as telas.

> [!NOTE]
> Ao final deste capítulo, o usuário saberá:
>
> - como entrar no sistema, com a senha e o código do celular;
> - como cadastrar o celular e trocar a senha no primeiro acesso;
> - o que a tela inicial mostra;
> - por que cada pessoa vê um menu diferente;
> - onde ficam os avisos e as preferências da conta.

> [!NOTE]
> **DADOS DESTE MANUAL**
>
> Todas as telas foram feitas numa cópia de demonstração, com **OMs, militares e viaturas fictícios** (Brigada Modelo, B Log Mdl, 1º BI Mdl). Nenhum dado real aparece aqui.

## 1. Entrar no sistema

![Tela de acesso](img/00-introducao/01-login.png)

1. Abra o endereço do SISGEC no navegador da rede da OM.
2. Informe o **e-mail** ou o **CPF** e a **senha**, e clique em **Continuar**.
3. Quem ativou o segundo fator digita, em seguida, o **código de seis dígitos** do aplicativo autenticador e clica em **Entrar**. Quem não ativou já entra.

### Verificação em duas etapas (opcional)

O segundo fator é **opcional**: cada um decide se usa. Ativado, a senha sozinha não abre o sistema. O código muda a cada 30 segundos e só o seu celular o gera, então quem descobrir a sua senha continua sem entrar.

![Segundo fator em Configurações](img/00-introducao/03-segundo-fator.png)

Para ativar, vá em **Configurações → Segundo fator (2FA)** e clique em **Ativar**:

1. Digite a sua senha atual.
2. Instale no celular um aplicativo autenticador gratuito: **Google Authenticator**, **Microsoft Authenticator** ou outro equivalente.
3. No aplicativo, escolha adicionar conta e **leia o QR** que aparece na tela. Se a câmera não ler, digite a chave mostrada logo abaixo do QR.
4. Digite o código de seis dígitos que o aplicativo passa a mostrar e clique em **Confirmar**.
5. O sistema mostra **dez códigos de recuperação**. Anote ou imprima e guarde longe do celular: cada um serve **uma vez** e abre a conta se o celular quebrar ou for perdido. Eles não aparecem de novo.

Para deixar de usar, o mesmo lugar tem o botão **Desligar**, que também pede a senha atual.

> [!TIP]
> **SEM O CELULAR**
>
> Na tela do código, digite um dos **códigos de recuperação** no lugar dos seis dígitos. O sistema entra e **desliga** o segundo fator, porque o celular perdido não pode continuar valendo. Com o celular novo, ative de novo em Configurações. Sem o celular e sem os códigos, peça ao administrador da OM para **zerar o segundo fator** (capítulo Usuários).

No **primeiro acesso**, o sistema exige trocar a senha antes de abrir qualquer tela: a senha inicial foi definida por outra pessoa. A nova senha precisa ter no mínimo 10 caracteres, com uma letra maiúscula, um número e um caractere especial.

> [!WARNING]
> **ATENÇÃO**
>
> A sessão dura **60 minutos**. Depois disso o sistema pede a senha de novo (e o código, para quem ativou). Errar a senha ou o código 5 vezes seguidas bloqueia novas tentativas por 5 minutos.
>
> Se o código for sempre recusado, confira se a **data e a hora do celular** estão no automático: o código depende do relógio.

## 2. A tela inicial (Visão Geral)

![Visão Geral](img/00-introducao/02-visao-geral.png)

A **Visão Geral** é o resumo da OM, atualizado a cada acesso:

| Bloco | O que mostra |
|---|---|
| Disponibilidade | Percentual de viaturas operacionais e disponíveis |
| Em manutenção | Viaturas imobilizadas |
| Consumo | Litros abastecidos nos últimos 30 dias |
| Custo estimado | Consumo multiplicado pelo preço médio das notas fiscais |
| Consumo de combustível | Gráfico por período (1 dia a 2 anos) |
| Situação da frota | Operacional, em manutenção e inativa |
| Saldo dos postos | Quanto cada posto tem em relação à capacidade |

## 3. O menu muda conforme o perfil

Cada usuário tem um **perfil** (S4, Sargento do Posto, Sargenteante, Auditor e outros). O perfil define quais módulos aparecem no menu e o que se pode fazer em cada um: só consultar ou também cadastrar e alterar.

O Administrador do Sistema ajusta essas permissões na **matriz de permissões**, em Configurações.

| Menu do Administrador | Menu de quem só pede combustível |
|---|---|
| Todos os módulos | Visão Geral, Organizações, Missões, Movimentações, Abastecimento, Cotas, Notas Fiscais e Relatórios |

> [!NOTE]
> **TUDO FICA REGISTRADO**
>
> O Administrador pode fazer todas as etapas, inclusive pedir, autorizar e abastecer o mesmo combustível. Cada passo fica na **Auditoria** com o nome de quem o deu.

## 4. Avisos e preferências

- **Sino** (canto superior direito): avisos dirigidos à sua OM e ao seu perfil, como "nova solicitação de abastecimento" ou "cota recebida".
- **Configurações** (rodapé do menu): aparência (tema claro ou escuro) e troca de senha. A aparência vale para a conta, em qualquer computador.
- **Sair**: botão ao lado do seu nome, no rodapé do menu.
- **Manual** (rodapé do menu): este manual, com busca. O botão **?** no alto de cada tela abre direto o capítulo dela.

> [!WARNING]
> **TEXTO COM < E >**
>
> Por segurança, os campos de texto **não aceitam tags HTML**, como `<b>` ou `<script>`. O sistema recusa a gravação com a mensagem "Texto com caracteres não permitidos". Um sinal de menor solto, como "distância < 5 km", é aceito normalmente.

## 5. Os capítulos deste manual

| Cap. | Módulo | Cap. | Módulo |
|---|---|---|---|
| 01 | Usuários | 09 | Posto |
| 02 | Viaturas (com documentos e pneus) | 10 | Escala de Serviço |
| 03 | Organizações | 11 | TAF e TAT |
| 04 | Missões | 12 | Notas Fiscais |
| 05 | Movimentações de Viaturas (com vistoria) | 13 | Relatórios (com consumo e desvio) |
| 06 | Mapa da Força (com validade da CNH) | 14 | QSGR |
| 07 | Abastecimento (com odômetro) | 15 | Disciplina |
| 08 | Cotas | 16 | Multas |
