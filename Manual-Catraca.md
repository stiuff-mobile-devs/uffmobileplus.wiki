**A catraca nunca para.** Quando consegue, ela cobra a refeição na hora pelo sistema do RU. Quando não consegue (sem internet ou com o sistema fora do ar), ela **anota a refeição no próprio celular** e envia depois, sozinha, assim que for possível.

---

## Quem participa

| Quem | O que é | Para que serve |
|---|---|---|
| **Carteirinha** | O QR code no app do aluno | Pode ser o **QR de pagamento**, que serve para cobrar, ou o **QR de identificação**, que só identifica a pessoa |
| **SCTM** | O sistema do RU que cobra as refeições | Confere o saldo, debita e devolve o nome e o valor |
| **Nuvem (Firebase)** | Um banco de dados na internet | Recebe as refeições que foram anotadas no celular |
| **Conta IdUFF do operador** | O login da UFF | Permite falar com o **SCTM** |
| **Conta Google @id.uff.br do operador** | O e-mail institucional | Permite enviar as refeições anotadas para a **nuvem** |

> O operador precisa das **duas contas** conectadas para a catraca funcionar 100%. A tela de informações (botão **?** no topo) mostra se as duas estão ativas e permite conectar ou desconectar cada uma.

---

## As palavras que aparecem na tela

**Selo no topo das telas**
- 🟢 **SCTM ativo**: o sistema do RU está respondendo.
- 🟠 **Contingência**: o sistema do RU não está respondendo. As refeições estão sendo anotadas no celular.

**Situação de cada refeição na lista "Últimas 24h"**
- 🟢 **Debitada**: cobrada no SCTM na hora. Está tudo certo.
- 🟠 **Pendente**: anotada no celular, esperando para ser enviada à nuvem.
- 🔵 **Registrada**: já enviada à nuvem. Está tudo certo.

**Tela de resultado, logo depois de ler a carteirinha**
- 🟢 **LIBERADO**: debitada no SCTM, com o nome e o valor.
- 🟠 **LIBERADO (PENDENTE)**: a pessoa pode entrar; a refeição foi anotada no celular.
- 🔴 **RECUSADO**: o SCTM recusou e mostra o motivo (por exemplo, saldo insuficiente ou código vencido).
- 🔴 **JÁ REGISTRADO**: essa pessoa já passou neste turno (veja "Duplicidade").
- 🔴 **QR CODE INVÁLIDO**: o código lido não é uma carteirinha da UFF.

---

## Cenário 1: com internet e com o SCTM funcionando

É o funcionamento normal.

1. O operador lê o **QR de pagamento**.
2. O app pergunta ao SCTM se pode cobrar.
3. O SCTM responde:
   - **Aprovado** → a tela fica **verde (LIBERADO)**, com o nome e o valor debitado. Na lista, a refeição aparece como **Debitada**.
   - **Recusado** (sem saldo, código vencido etc.) → a tela fica **vermelha (RECUSADO)**, com o motivo dado pelo SCTM. **Nada é anotado** e a pessoa não deve entrar.

**Atenção a dois casos que sempre viram Pendente, mesmo com tudo funcionando:**
- **QR de identificação.** Ele não serve para cobrar, então a refeição é anotada no celular e enviada à nuvem.
- **Liberação manual por CPF**, usada quando o QR não pode ser lido. O CPF é conferido na hora (se for inválido, o botão nem libera), e a refeição é anotada no celular e enviada à nuvem.

Como há internet, essas refeições pendentes viram **Registradas** em pouco tempo.

---

## Cenário 2: com internet, mas o SCTM fora do ar ou muito lento

1. O operador lê o QR de pagamento.
2. O app espera o SCTM por até **8 segundos**.
3. Se o SCTM não responder, ou responder com erro do próprio sistema, a catraca entra em **Contingência**:
   - a tela fica **laranja (LIBERADO (PENDENTE))** e a pessoa entra;
   - a refeição é **anotada no celular**;
   - como há internet, ela é **enviada à nuvem quase na hora** e vira **Registrada**.

Outras coisas que acontecem nesse cenário:
- **Lista de restaurantes:** se o SCTM não entregar a lista, o app usa **a última lista que recebeu e guardou**. Se nunca recebeu nenhuma, usa uma lista padrão. Aparece um aviso explicando isso.
- **Avisos de demora:** se o SCTM demorar para mostrar as refeições debitadas, aparece um aviso "O SCTM demorou para responder", com a sugestão de tocar em atualizar.

> **Importante:** a contingência só acontece quando o SCTM **não consegue responder**. Se o SCTM responde e **recusa**, a refeição é recusada de verdade e **não** vai para a contingência.

---

## Cenário 3: sem internet

1. O selo fica **Contingência**.
2. Toda leitura válida vira **LIBERADO (PENDENTE)**: a pessoa entra e a refeição fica **anotada no celular**.
3. As refeições ficam guardadas com segurança no aparelho, mesmo se o app for fechado.
4. **Quando a internet voltar**, com a catraca aberta, o app envia tudo sozinho, e as refeições passam de **Pendente** para **Registrada**.

**O que o operador deve fazer**
- ✅ Assim que tiver internet, abrir a catraca (ou tocar em **Sincronizar**).
- ❌ **Não** limpar os dados do app.
- ❌ **Não** desinstalar o app enquanto houver refeições pendentes, porque elas estão só naquele celular.

Ao sair da catraca com refeições pendentes, aparece um aviso lembrando disso. O aviso tranquiliza ("elas estão salvas e não serão perdidas") e oferece o botão **Sincronizar agora**.

---

## Sincronização: como "Pendente" vira "Registrada"

O celular tenta enviar as refeições pendentes para a nuvem nestes momentos:
- **assim que a internet volta**;
- **a cada 5 minutos** enquanto a catraca está aberta;
- **ao abrir ou atualizar** a lista de refeições;
- **quando o operador toca em "Sincronizar"**.

Como o envio funciona, sem termos técnicos:
- Vai **em lotes** (até 400 refeições por vez), para não sobrecarregar.
- **Nunca envia duas vezes ao mesmo tempo**: se um envio já está em andamento, os outros esperam por ele.
- Antes de gravar, confere o que **já está na nuvem**, para não apagar nada que o sistema do RU já tenha processado lá.
- Se der errado (sem internet, por exemplo), nada se perde. As refeições continuam pendentes e o app tenta de novo depois.

**Conta Google errada**
- Só os e-mails da **lista de operadores** podem enviar para a nuvem. Essa lista é a mesma do grupo de controladores de acesso.
- Se o operador estiver com outro e-mail Google, o envio é bloqueado e aparece o aviso "Sua conta Google não pode registrar refeições", pedindo para entrar com a conta @id.uff.br de operador.
- As refeições continuam salvas no celular até isso ser resolvido.
- Para não incomodar, o aviso aparece **sempre** quando o operador toca em Sincronizar, e **uma vez só** nos envios automáticos.

**Onde acompanhar:** na tela de validar pagamento aparece "Tudo registrado" ou "N pendentes de registro", com o botão **Sincronizar**. A tela de informações também mostra quantas refeições faltam e a hora do último envio.

---

## Limpeza de 24 horas

O celular guarda as refeições por **24 horas**. É isso que aparece na lista **"Últimas 24h"**.
- Depois de 24 horas, as refeições **já registradas na nuvem** são apagadas do celular, porque já estão seguras lá.
- As que ainda estão **pendentes** são **enviadas antes** e só saem do celular se o envio der certo. Se não der, ficam guardadas até conseguir.

👉 **Nenhuma refeição é apagada sem antes estar na nuvem.**

---

## Duplicidade: a mesma pessoa passar duas vezes

**Quando o app bloqueia** (tela vermelha **JÁ REGISTRADO**)
- quando a mesma carteirinha (ou o mesmo CPF) já passou **no mesmo dia e no mesmo turno**;
- turnos: **almoço** das 10h00 às 14h59 e **jantar** das 16h00 às 19h59.

**O que essa checagem não pega** (limites conhecidos)
- **Fora dos horários** de almoço e jantar não há checagem.
- Ela só olha as refeições **anotadas neste celular**. Não enxerga outros celulares.
- **QR e CPF da mesma pessoa** contam como pessoas diferentes.
- As refeições **debitadas no SCTM** são controladas pelo próprio SCTM, não por essa checagem.

---

## Quem pode usar a catraca

- Só quem está no **grupo de controladores de acesso** da UFF, seja pelo login IdUFF ou pelo login Google.
- Há um **atalho na tela de login** do app. Ele funciona **mesmo sem internet**, usando os dados que ficaram salvos no celular, para o operador poder trabalhar em contingência.

---

## Tela de informações (botão "?")

- **Vinculações:**
  - mostra se o IdUFF e o Google estão ativos e os e-mails;
  - avisa se o Google não for @id.uff.br;
  - **tocar** numa vinculação conecta ou desconecta. Atenção: o IdUFF sai da catraca para fazer o login.
- **Conexões:** internet, SCTM, SACI, UMM e a nuvem, com quantas refeições estão pendentes.
- **Ajuda:** o manual, ainda em construção.
- **Versão:** a versão do app e a versão da catraca.

---

## Resumo em uma tabela

| Situação | Carteirinha | Resultado na tela | Onde a refeição fica | Na lista |
|---|---|---|---|---|
| Internet + SCTM ok | QR de pagamento, aprovado | 🟢 LIBERADO | No SCTM | Debitada |
| Internet + SCTM ok | QR de pagamento, recusado | 🔴 RECUSADO (com motivo) | Em lugar nenhum | Não aparece |
| Internet + SCTM ok | QR de identificação | 🟠 LIBERADO (PENDENTE) | Celular → nuvem logo em seguida | Pendente → Registrada |
| Qualquer situação | CPF manual | 🟠 LIBERADO (PENDENTE) | Celular → nuvem quando houver internet | Pendente → Registrada |
| Internet, SCTM fora do ar | Qualquer QR válido | 🟠 LIBERADO (PENDENTE) | Celular → nuvem logo em seguida | Pendente → Registrada |
| Sem internet | Qualquer QR válido | 🟠 LIBERADO (PENDENTE) | Celular, até a internet voltar | Pendente |
| Qualquer situação | Mesma pessoa no mesmo turno (contingência) | 🔴 JÁ REGISTRADO | Não anota de novo | Não duplica |
| Qualquer situação | Código que não é carteirinha | 🔴 QR CODE INVÁLIDO | Em lugar nenhum | Não aparece |

---

## Limites conhecidos (decididos pela equipe)

- **Na contingência a carteirinha não é conferida.** Sem o SCTM, o app aceita qualquer carteirinha da UFF e a conferência acontece depois, pelo sistema que processa as refeições da nuvem. É uma escolha para a fila nunca parar.
- **A hora usada é a do celular.** Se o relógio do aparelho estiver errado, a hora da refeição e a checagem de turno também ficam.
- **As pendentes só são enviadas com a catraca aberta.** Se o operador fechar a catraca, elas esperam a próxima abertura com internet.

A lista completa de pendências técnicas está em `catraca_pendencias.md`.

---

## Perguntas frequentes

**Perdi a internet no meio do almoço. Perdi as refeições?**
Não. Elas ficaram anotadas no celular como **Pendente** e vão para a nuvem quando a internet voltar e a catraca estiver aberta.

**Por que apareceu RECUSADO se a pessoa mostrou a carteirinha?**
Porque o SCTM respondeu que não pode cobrar. O motivo aparece na tela, por exemplo saldo insuficiente ou código vencido. Peça para a pessoa resolver no app (recarga, gerar o código de novo) ou siga a orientação da coordenação.

**O que significa "Pendente"? Está errado?**
Não está errado. A pessoa foi liberada e a refeição está guardada no celular, esperando para ir à nuvem. Quando for enviada, vira **Registrada**.

**Posso desinstalar o app ou limpar os dados?**
Só se não houver refeições pendentes. Veja na tela de validar pagamento se aparece "Tudo registrado". Se houver pendentes, sincronize antes, com internet.

**Troquei de celular e o antigo tinha pendentes. E agora?**
As pendentes estão **só no celular antigo**. Abra a catraca nele com internet e toque em **Sincronizar** até aparecer "Tudo registrado".

**Apareceu "Sua conta Google não pode registrar refeições". O que faço?**
Na tela de informações (botão **?**), toque no Google e entre com a sua conta **@id.uff.br de operador**. As refeições pendentes continuam guardadas e serão enviadas depois disso.
