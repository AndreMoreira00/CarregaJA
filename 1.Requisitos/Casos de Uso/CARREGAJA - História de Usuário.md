# História de Usuário

**CARREGAJA — Sistema de Controle e Rateio de Recarga de Veículos Elétricos em Condomínio**

Versão 4.6

## Dados usados nos testes de aceitação

| Elemento | Valor |
|---|---|
| Vaga G-01 | carregador de 11,0 kW |
| Vaga G-02 | carregador de 7,4 kW |
| Veículo do apto 42 | Nissan Leaf — 40 kWh, potência máxima 6,6 kW |
| Veículo do apto 17 | BYD Dolphin — 60 kWh, potência máxima 11,0 kW |
| Tarifa de energia | R$ 0,92 / kWh |
| Duração máxima de sessão | 6 horas (RE-11 do Visão) |

```
potência efetiva  = min(potência do carregador, potência máxima do veículo)
energia a repor   = capacidade da bateria × (100% − nível informado)
tempo estimado    = energia a repor ÷ potência efetiva
energia estimada  = min(potência efetiva × duração, energia a repor)
valor da sessão   = energia estimada × tarifa vigente no início
```

---

## HU-01 — Autenticar Usuário

| | |
|---|---|
| **Caso de uso** | UC01 — Autenticar Usuário |
| **Número da história** | HU-01 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Morador · Síndico |

**Descrição da história**

Como **morador**, eu quero **entrar no sistema com minhas credenciais**, de modo que **o que eu
consumir seja registrado no meu apartamento**.

**Testes de aceitação**

*Pré-condição:* o morador está cadastrado e ativo (HU-09).

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Acesso com credenciais válidas | E-mail e senha corretos do apto 42 | Acesso concedido, perfil Morador, apartamento 42 |
| 02 | Acesso com senha incorreta | E-mail correto, senha errada | Recusado, com mensagem genérica que não indica o campo errado |
| 03 | Acesso de morador desativado | Credenciais de morador desativado em HU-09 | Recusado, com orientação a procurar o síndico |
| 04 | Usuário com os dois perfis | Credenciais da síndica, que também é moradora | Acesso concedido com os perfis Morador e Síndico |
| 05 | Primeiro acesso com senha provisória | Credenciais recém-criadas pelo síndico | Acesso só à troca de senha; qualquer outra função é negada |
| 06 | Troca de senha válida | Senha atual correta e nova senha de 8 a 72 caracteres | Senha trocada e acesso liberado |
| 07 | Senha atual incorreta na troca | Senha atual errada | Recusado; a senha não muda |
| 08 | Troca de senha encerra os acessos já abertos | Morador entra em dois aparelhos e troca a senha em um deles | O outro aparelho perde o acesso; o login com a senha nova funciona |

**Tem protótipo?** Não.

**Situação da implementação (28/11/2026)**

Login por e-mail e senha na `carregaja-api`, que devolve um token assinado (JWT); as telas (`autenticarusuario/login.html` e `trocar-senha.html`, servidas pela própria API) guardam o token na sessão do navegador. Os testes 05 a 07 foram acrescentados na versão 4.3: a história de cadastro (HU-09) pede credenciais criadas pelo síndico, e sem a troca ele conheceria a senha de todos os moradores (RN-11). O primeiro usuário é o síndico, que vem da configuração; os demais são cadastrados por ele (UC09).

O teste 08 foi acrescentado na versão 4.6. O ciclo 1 do Roteiro de Teste (UC01, cenário 08) mostrou que o token antigo continuava valendo por até 12 h depois da troca de senha (issue #81). O usuário passou a guardar a hora da troca, e o token emitido antes dela é recusado (PR #44 do código). No ciclo 2, o cenário ficou conforme o esperado.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `AutenticacaoServiceTest.credenciaisValidasGeramTokenDoUsuario`, `AutenticacaoControllerTest.acessoValidoDevolveTokenPerfilEApartamento` |
| 02 | Atendido | `AutenticacaoServiceTest.senhaIncorretaEEmailDesconhecidoTemAMesmaRecusa` |
| 03 | Atendido | `AutenticacaoServiceTest.moradorDesativadoERecusadoComOrientacao` |
| 04 | Atendido | `AutenticacaoControllerTest.usuarioComOsDoisPerfisDevolveOsDois`, `PrimeiroSindicoServiceTest.comApartamentoTemOsDoisPerfis` |
| 05 | Atendido | `AutenticacaoControllerTest.senhaProvisoriaSoPermiteATroca` |
| 06 | Atendido | `AutenticacaoServiceTest.trocarSenhaGravaANovaELiberaOAcesso` |
| 07 | Atendido | `AutenticacaoServiceTest.senhaAtualIncorretaNaoTroca` |
| 08 | Atendido: quem nunca trocou a senha segue com o token válido | `AutenticacaoServiceTest.trocarSenhaInvalidaOTokenAntigoEOLoginNovoVale`, `quemNuncaTrocouASenhaTemOTokenValido`, `AutenticacaoControllerTest.tokenEmitidoAntesDaTrocaDeSenhaDevolve401`, `tokenEmitidoDepoisDaTrocaDeSenhaVale`; Roteiro de Teste, UC01 cenário 08, ciclo 2 |

---

## HU-02 — Consultar Painel de Vagas

| | |
|---|---|
| **Caso de uso** | UC02 — Consultar Painel de Vagas |
| **Número da história** | HU-02 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Morador · Síndico |

**Descrição da história**

Como **morador**, eu quero **ver quais vagas estão livres e a previsão de liberação das
ocupadas**, de modo que **eu decida se desço agora ou mais tarde, em vez de descer à toa**.

**Testes de aceitação**

*Pré-condição:* usuário autenticado (HU-01); existem vagas cadastradas (HU-07).

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Vaga sem sessão | G-02 sem registros | Estado **Livre** |
| 02 | Vaga com sessão dentro do previsto | G-01, início 14h00, previsão 18h22, consulta às 16h00 | Estado **Ocupada**, previsão 18h22 |
| 03 | Sessão além da previsão, dentro das 6 h | G-01, previsão 18h22, consulta às 19h00 | Estado **Concluída, ainda ocupada** |
| 04 | Sessão além da duração máxima | G-01, início 14h00, consulta às 20h00 | Estado **Excedida**; a sessão permanece aberta |
| 05 | Morador não vê identificação alheia | Morador do apto 42 consulta G-01, ocupada pelo apto 17 | Estado e previsão exibidos; apartamento e nome ausentes |
| 06 | Síndico vê a identificação | Síndica consulta a mesma vaga | Estado, previsão, apartamento 17 e nome exibidos |
| 07 | Nenhuma vaga livre | G-01 e G-02 ocupadas, previsões 19h30 e 21h00 | Informa ausência de vaga e destaca a liberação mais próxima: 19h30 |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC02 foi implementado na API (`GET /painel`), com a tela `consultarpainelvagas/painel.html`. O estado da vaga não é gravado: deriva da sessão aberta e do horário da consulta, pela mesma regra da sessão (RN-05). Só quem tem o perfil de síndico recebe o apartamento e o nome de quem ocupa a vaga (RF-03). A vaga desativada e sem sessão fica fora do painel, porque não aceita recarga. Sem vaga livre, a liberação mais próxima considera só as vagas ainda dentro do previsto. Os testes 03 e 04 dependem do relógio e foram conferidos nos testes de unidade; os demais também foram conferidos com a API no ar e o MySQL, pelas requisições da coleção do Postman.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `PainelVagasServiceTest.vagaSemSessaoFicaLivre` |
| 02 | Atendido | `PainelVagasServiceTest.sessaoDentroDoPrevistoFicaOcupadaComAPrevisao`, `PainelVagasControllerTest.devolveALivreEAOcupadaComAPrevisao` |
| 03 | Atendido | `PainelVagasServiceTest.sessaoAlemDaPrevisaoFicaConcluidaAindaOcupada` |
| 04 | Atendido: a consulta sinaliza a sessão e não a encerra | `PainelVagasServiceTest.sessaoAlemDaDuracaoMaximaFicaExcedidaEContinuaAberta` |
| 05 | Atendido: o apartamento e o nome nem vão na resposta do morador | `PainelVagasControllerTest.moradorNaoRecebeAIdentificacaoDeQuemOcupa` |
| 06 | Atendido | `PainelVagasControllerTest.sindicoRecebeOApartamentoEONome` |
| 07 | Atendido | `PainelVagasServiceTest.semVagaLivreDestacaALiberacaoMaisProxima`, `PainelVagasControllerTest.semVagaLivreDevolveAMensagemEALiberacaoMaisProxima` |

---

## HU-03 — Manter Sessão de Recarga

| | |
|---|---|
| **Caso de uso** | UC03 — Manter Sessão de Recarga |
| **Número da história** | HU-03 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Morador |

**Descrição da história**

Como **morador**, eu quero **registrar o início da recarga ao plugar o veículo e o encerramento ao
retirá-lo**, de modo que **o consumo seja lançado no meu apartamento e os vizinhos saibam quando a
vaga será liberada**.

> **Esta história une as antigas HU-03 (Iniciar), HU-04 (Calcular Previsão de Conclusão) e HU-05
> (Encerrar).** A previsão deixou de ser caso de uso próprio e passou a ser calculada no início da
> sessão; os testes de aceitação das três foram preservados: 01 a 07 tratam do início,
> 08 a 12 da previsão e 13 a 17 do encerramento.

**Testes de aceitação**

*Pré-condição:* morador autenticado, com veículo cadastrado (HU-05); nos testes de encerramento,
com sessão em andamento.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Início em vaga livre | G-02 livre, Leaf, bateria 30 %, às 18h10 | Sessão aberta; potência efetiva 6,6 kW; previsão 22h25; vaga passa a Ocupada |
| 02 | Início em vaga já ocupada | G-01 com sessão em andamento | Recusado, exibindo a previsão de liberação; recusa contabilizada para HU-12 |
| 03 | Corrida pela vaga | Dois moradores registram início na G-02 quase ao mesmo tempo | O primeiro abre a sessão; o segundo é recusado |
| 04 | Vaga desativada | G-02 desativada em HU-07 | Recusado |
| 05 | Morador sem veículo cadastrado | Morador recém-cadastrado tenta iniciar | Interrompido, com encaminhamento ao cadastro de veículo |
| 06 | Morador já com sessão aberta | Morador com sessão na G-02 tenta iniciar na G-01 | Recusado |
| 07 | Marcação da duração máxima | Sessão iniciada às 18h10, consulta às 00h10 | Sessão marcada **Excedida** e ainda aberta |
| 08 | Veículo limita a potência | Leaf (6,6 kW) na G-02 (7,4 kW), bateria 30 % | Potência efetiva 6,6 kW; 28,0 kWh a repor; 4h15 |
| 09 | Carregador limita a potência | Dolphin (11 kW) na G-02 (7,4 kW), bateria 20 % | Potência efetiva 7,4 kW; 48,0 kWh a repor; 6h29 |
| 10 | Potências iguais | Dolphin (11 kW) na G-01 (11 kW), bateria 20 % | Potência efetiva 11,0 kW; 48,0 kWh a repor; 4h22 |
| 11 | Carregador maior não acelera veículo lento | Leaf na G-01 (11 kW) comparado ao Leaf na G-02 (7,4 kW) | Mesmo tempo nos dois casos: 4h15 |
| 12 | Bateria cheia | Leaf, bateria 100 % | 0 kWh a repor; informa que não há recarga a fazer |
| 13 | Encerramento com teto de energia acionado | Início 18h10, fim 22h40, 6,6 kW, 28,0 kWh a repor | 28,0 kWh e R$ 25,76; vaga liberada |
| 14 | Encerramento antes de completar a carga | Início 18h10, fim 20h10, 6,6 kW, 28,0 kWh a repor | 13,2 kWh e R$ 12,14 |
| 15 | Valor apresentado ao morador na hora | Qualquer encerramento | Duração, energia e valor exibidos na própria tela |
| 16 | Sem sessão aberta | Morador sem sessão aciona o encerramento | Informado que não há sessão a encerrar |
| 17 | Tarifa alterada durante a sessão | Início com R$ 0,92; tarifa passa a R$ 1,05 às 20h | Apurado a R$ 0,92, a vigente no início |

**Tem protótipo?** Não.

**Situação da implementação (28/11/2026)**

O UC03 foi implementado na API, com a tela `mantersessaorecarga/recarga.html`: `POST /sessoes` inicia, `GET /sessoes/minha` mostra a sessão aberta e
`POST /sessoes/minha/encerrar` encerra, apurando a energia pelo UC04. A potência efetiva, a energia a repor, a previsão e a
tarifa ficam gravadas no início, então trocar o veículo ou a tarifa depois não muda a sessão (RN-04). A vaga não guarda estado:
volta a aparecer livre assim que a sessão é encerrada. As corridas (teste 03 no início, e o morador e o síndico encerrando a
mesma sessão) só aparecem com o banco: foram conferidas com a API no ar e o MySQL, em 10 e 20 rodadas, sempre com um único
vencedor. Essa conferência achou um defeito que os testes de unidade não mostravam: o morador e o síndico encerrando ao mesmo
tempo apuravam a sessão duas vezes. A sessão passou a ser lida já com a trava.

No teste 05, a API já recusava a recarga sem veículo, mas o ciclo 1 do Roteiro de Teste (UC03, cenário 05) mostrou que a
tela só exibia a recusa, sem levar ao cadastro (issue #84). A tela passou a oferecer o link para o cadastro do veículo (PR #46
do código), e o cenário ficou conforme o esperado no ciclo 2.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `SessaoRecargaServiceTest.inicioEmVagaLivreAbreASessaoComAPrevisao`, `SessaoRecargaControllerTest.inicioValidoDevolve201ComAPrevisao`, `PainelVagasServiceTest.sessaoDentroDoPrevistoFicaOcupadaComAPrevisao` |
| 02 | Atendido: a recusa fica gravada para o UC12 | `SessaoRecargaServiceTest.vagaOcupadaERecusadaComAPrevisaoEARecusaFicaRegistrada`, `SessaoRecargaControllerTest.vagaOcupadaDevolve409ComAMensagem` |
| 03 | Atendido | Conferido com o MySQL: dois moradores iniciando na G-02 ao mesmo tempo, 10 rodadas, sempre um 201 e um 409 |
| 04 | Atendido | `SessaoRecargaServiceTest.vagaDesativadaERecusadaSemContarComoDemanda` |
| 05 | Atendido: a tela oferece o link para o cadastro do veículo | `SessaoRecargaServiceTest.moradorSemVeiculoEEncaminhadoAoCadastro`; Roteiro de Teste, UC03 cenário 05, ciclo 2 |
| 06 | Atendido | `SessaoRecargaServiceTest.moradorComSessaoAbertaERecusado` |
| 07 | Atendido: a sessão continua aberta | `SessaoRecargaServiceTest.sessaoAbertaAlemDaDuracaoMaximaApareceExcedida`, `ApuracaoEnergiaServiceTest.aoAtingirADuracaoMaximaFicaExcedidaEAberta` |
| 08 | Atendido | `ApuracaoEnergiaServiceTest.veiculoLimitaAPotencia` |
| 09 | Atendido | `ApuracaoEnergiaServiceTest.carregadorLimitaAPotencia` |
| 10 | Atendido | `ApuracaoEnergiaServiceTest.potenciasIguais` |
| 11 | Atendido | `ApuracaoEnergiaServiceTest.carregadorMaiorNaoAceleraVeiculoLento` |
| 12 | Atendido | `SessaoRecargaServiceTest.bateriaCheiaInformaQueNaoHaRecargaAFazer`, `ApuracaoEnergiaServiceTest.bateriaCheiaNaoTemEnergiaARepor` |
| 13 | Atendido | `EncerramentoSessaoServiceTest.encerramentoComTetoDeEnergiaAcionado`; com o MySQL, 28,0 kWh, R$ 25,76 e a vaga livre no painel |
| 14 | Atendido | `EncerramentoSessaoServiceTest.encerramentoAntesDeCompletarACarga` |
| 15 | Atendido: a resposta do encerramento traz a duração, a energia e o valor, e `recarga.html` os mostra na hora | `EncerramentoSessaoServiceTest.encerramentoDevolveDuracaoEnergiaEValor`, `SessaoRecargaControllerTest.moradorEncerraASuaEVeDuracaoEnergiaEValor` |
| 16 | Atendido | `EncerramentoSessaoServiceTest.semSessaoAbertaInformaQueNaoHaOQueEncerrar`, `SessaoRecargaControllerTest.encerrarSemSessaoAbertaDevolve404ComAMensagem` |
| 17 | Atendido: a tarifa vigente nem é consultada no encerramento | `EncerramentoSessaoServiceTest.tarifaAlteradaDuranteASessaoNaoMudaOValor`, `ApuracaoEnergiaServiceTest.apuraPelaTarifaGravadaNoInicio` |

---

## HU-04 — Apurar Energia da Sessão

| | |
|---|---|
| **Caso de uso** | UC04 — Apurar Energia da Sessão |
| **Número da história** | HU-04 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | — (executado por inclusão a partir de HU-03, HU-10 e HU-11) |

**Descrição da história**

Como **síndico**, eu quero **que a energia de cada sessão seja apurada por uma regra fixa e
auditável**, de modo que **o valor lançado na cota do condômino possa ser explicado e
contestado**.

**Testes de aceitação**

*Pré-condição:* sessão encerrada, com potência efetiva e energia a repor registradas no início.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Teto de energia não acionado | 6,6 kW, 2,00 h, 28,0 kWh a repor | 13,2 kWh; R$ 12,14 |
| 02 | Teto de energia acionado | 6,6 kW, 4,50 h, 28,0 kWh a repor | 28,0 kWh — não 29,7 kWh; R$ 25,76 |
| 03 | Teto acionado em sessão órfã longa | 11,0 kW, 7,00 h, 48,0 kWh a repor | 48,0 kWh — não 77,0 kWh; R$ 44,16 |
| 04 | Tarifa vigente no início | Início em 08/09 a R$ 0,92; tarifa muda em 09/09; encerra em 09/09 | Apurado a R$ 0,92 |
| 05 | Duração nula | Início e encerramento no mesmo minuto | 0,0 kWh; R$ 0,00 |

**Tem protótipo?** Não se aplica — não possui interface própria.

**Situação da implementação (17/11/2026)**

O UC04 não tem rota própria: é o `ApuracaoEnergiaService`, chamado no encerramento pelo morador (UC03) e pelo síndico (UC10), e
as regras RN-01 a RN-05 ficam nele, sem banco nem tela, testadas isoladamente (RI-08). A apuração usa só o que a sessão gravou
no início e conta minutos inteiros.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `ApuracaoEnergiaServiceTest.tetoDeEnergiaNaoAcionado` |
| 02 | Atendido | `ApuracaoEnergiaServiceTest.tetoDeEnergiaAcionado` |
| 03 | Atendido | `ApuracaoEnergiaServiceTest.tetoAcionadoEmSessaoOrfaLonga`; com o MySQL, no encerramento administrativo |
| 04 | Atendido | `ApuracaoEnergiaServiceTest.apuraPelaTarifaGravadaNoInicio` |
| 05 | Atendido | `ApuracaoEnergiaServiceTest.duracaoNulaNoMesmoMinuto` |

---

## HU-05 — Manter Veículo

| | |
|---|---|
| **Caso de uso** | UC05 — Manter Veículo |
| **Número da história** | HU-05 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Morador |

**Descrição da história**

Como **morador**, eu quero **cadastrar meu veículo uma única vez**, de modo que **eu não precise
declarar as características a cada recarga e as previsões saiam corretas**.

**Testes de aceitação**

*Pré-condição:* morador autenticado.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Cadastro válido | Nissan Leaf, 40 kWh, 6,6 kW | Veículo registrado e vinculado ao apartamento |
| 02 | Capacidade não positiva | Modelo qualquer, 0 kWh, 7 kW | Recusado |
| 03 | Potência não positiva | Modelo qualquer, 40 kWh, −2 kW | Recusado |
| 04 | Reuso sem redigitação | Iniciar sessão após o cadastro | O sistema pede apenas a vaga e o nível de bateria |
| 05 | Troca de veículo não altera o passado | Alterar para 60 kWh após sessões já apuradas | As sessões anteriores mantêm os valores originais |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC05 foi implementado para testar a arquitetura e, com o UC01, passou a ser do morador: cada um cadastra, consulta e altera só o próprio veículo; o síndico consulta todos, para conferi-los (RI-01). Não há exclusão (RF-10). A tela é `manterveiculo/veiculo.html`.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido: o veículo fica com o morador do token, e o morador com o apartamento | `VeiculoServiceTest.criarGravaOsDadosInformadosELigaAoMorador` |
| 02 | Atendido | `VeiculoControllerTest.capacidadeZeroDevolve400` |
| 03 | Atendido | `VeiculoControllerTest.potenciaNegativaDevolve400` |
| 04 | Atendido: o início da sessão pede só a vaga e o nível da bateria | `SessaoRecargaServiceTest.inicioEmVagaLivreAbreASessaoComAPrevisao` |
| 05 | Atendido: a apuração usa só o que a sessão gravou no início | `ApuracaoEnergiaServiceTest.trocarOVeiculoDepoisNaoMudaAApuracao` |

---

## HU-06 — Consultar Consumo do Mês

| | |
|---|---|
| **Caso de uso** | UC06 — Consultar Consumo do Mês |
| **Número da história** | HU-06 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Morador |

**Descrição da história**

Como **morador**, eu quero **acompanhar meu consumo acumulado no mês**, de modo que **eu saiba
quanto será lançado na minha cota antes de recebê-la**.

**Testes de aceitação**

*Pré-condição:* morador autenticado.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Consumo do período corrente | Apto 42, setembro, sessões de 28,0 + 24,5 + 23,5 kWh | Total de 76,0 kWh e R$ 69,92 |
| 02 | Período sem sessões | Apto 17, agosto | Informa ausência de consumo registrado |
| 03 | Sessão encerrada pelo síndico é sinalizada | Apto 17, setembro, sessão encerrada em HU-10 | Linha marcada como encerramento administrativo |
| 04 | Morador não vê consumo alheio | Morador do apto 42 consulta | Apenas as sessões do apartamento 42 |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC06 foi implementado na API (`GET /consumos/meu`), com a tela `consultarconsumo/consumo.html`. O apartamento é o do morador logado, e o total soma o valor gravado em cada sessão (RN-04), com o mesmo cálculo do UC11. Os casos foram conferidos nos testes de unidade.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `ConsumoServiceTest.consumoDoMesTrazSessoesETotal` |
| 02 | Atendido | `ConsumoServiceTest.mesSemSessoesInformaAusencia` |
| 03 | Atendido: a linha vem com a situação da sessão; o encerramento pelo síndico depende do UC10 | `ConsumoServiceTest.sessaoEncerradaPeloSindicoVemMarcada` |
| 04 | Atendido: o apartamento sai do token, não da requisição | `ConsumoServiceTest.consultaUsaOApartamentoDoMoradorLogado` |

---

## HU-07 — Manter Vagas com Carregador

| | |
|---|---|
| **Caso de uso** | UC07 — Manter Vagas com Carregador |
| **Número da história** | HU-07 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **cadastrar as vagas com carregador e a potência de cada uma**, de
modo que **o sistema calcule previsões corretas e o painel reflita a garagem real**.

**Testes de aceitação**

*Pré-condição:* síndico autenticado.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Cadastro válido | G-01, 11,0 kW | Vaga registrada e visível no painel |
| 02 | Código duplicado | G-01 novamente | Recusado |
| 03 | Potência não positiva | G-03, 0 kW | Recusado |
| 04 | Desativação preserva histórico | Desativar G-02, que tem sessões apuradas | Vaga não aceita novas sessões; histórico mantido |
| 05 | Remoção com sessão em andamento | Remover G-02 ocupada | Recusado, com oferta de desativar |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC07 foi implementado na API (rotas em `/vagas`), com a tela `mantervagas/vagas.html`: o síndico cadastra, altera, desativa, reativa e remove vagas, e o código é único sem diferenciar maiúsculas. A recusa de nova sessão na vaga desativada (teste 04) e a de remoção da vaga com sessões (teste 05) dependem da sessão de recarga (UC03): foram conferidas sobre o código que já tem a sessão, o mesmo do UC02. Os testes também foram conferidos com a API no ar e o MySQL, pelas requisições da coleção do Postman.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido: a vaga nasce ativa e aparece livre no painel | `VagaServiceTest.cadastroValidoNasceAtivo`, `VagaControllerTest.cadastroValidoDevolve201`, `PainelVagasServiceTest.vagaSemSessaoFicaLivre` |
| 02 | Atendido: `g-01` é a mesma vaga que `G-01` | `VagaServiceTest.codigoDuplicadoERecusadoMesmoEmMinusculas`, `VagaControllerTest.codigoDuplicadoDevolve409` |
| 03 | Atendido | `VagaControllerTest.potenciaZeroDevolve400` |
| 04 | Atendido: a vaga continua gravada, recusa nova sessão e sai do painel enquanto está sem sessão | `VagaServiceTest.desativarMantemAVagaGravada`, `SessaoRecargaServiceTest.vagaDesativadaERecusadaSemContarComoDemanda`, `PainelVagasServiceTest.vagaDesativadaSemSessaoFicaForaDoPainel` |
| 05 | Atendido: a recusa orienta a desativar a vaga | `VagaServiceTest.vagaComSessoesNaoERemovidaEAMensagemOfereceDesativar` |

---

## HU-08 — Definir Tarifa de Energia

| | |
|---|---|
| **Caso de uso** | UC08 — Definir Tarifa de Energia |
| **Número da história** | HU-08 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **definir o valor por quilowatt-hora aplicado no rateio**, de modo
que **o que é cobrado dos moradores acompanhe a conta de luz da área comum**.

**Testes de aceitação**

*Pré-condição:* síndico autenticado.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Definição válida | R$ 0,92 cadastrada em 01/09 às 08h | Tarifa registrada com a data e hora do cadastro, e vigente a partir dela |
| 02 | Valor não positivo | R$ 0,00 | Recusado |
| 03 | Vigência até a próxima tarifa | R$ 1,05 cadastrada em 15/09 às 14h | A de R$ 0,92 vale até 15/09 14h e a de R$ 1,05 dali em diante; ambas permanecem consultáveis |
| 04 | Sessão iniciada antes do reajuste | Sessão iniciada em 15/09 às 13h, reajuste às 14h | Continua apurada a R$ 0,92 |
| 05 | Reajuste no meio do mês | Sessão iniciada em 15/09 às 15h | Apurada a R$ 1,05 |
| 06 | Cadastro com o mês anterior já fechado | R$ 1,10 cadastrada em 02/10, com setembro fechado | Registrada e vigente a partir do cadastro; setembro não é recalculado |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC08 foi implementado na API, com a tela `definirtarifa/tarifa.html`: o síndico cadastra a tarifa em `POST /tarifas` e consulta as anteriores em
`GET /tarifas`, e qualquer usuário vê a vigente em `GET /tarifas/vigente`. O síndico informa só o valor: a vigência começa na
data e hora do cadastro, gravada com o responsável, e vai até a próxima (RN-10). A tarifa anterior não é alterada. A sessão
fixa a tarifa do início (RN-04), e o fechamento grava o valor de cada apartamento, então uma tarifa nova não muda o que já foi
apurado. Os testes 04 a 06, que dependiam da sessão e do fechamento, foram conferidos também com a API no ar e o MySQL.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `TarifaServiceTest.aVigenciaComecaNoMomentoDoCadastroComOResponsavel`, `TarifaControllerTest.definicaoValidaDevolve201ComAVigencia` |
| 02 | Atendido | `TarifaControllerTest.valorZeroDevolve400` |
| 03 | Atendido | `TarifaServiceTest.vigenteEAUltimaCadastradaAteOMomento`, `TarifaControllerTest.sindicoConsultaAsTarifasEMoradorAVigente` |
| 04 | Atendido | `ApuracaoEnergiaServiceTest.apuraPelaTarifaGravadaNoInicio`; com o MySQL, sessão iniciada antes do reajuste para R$ 1,05 apurada a R$ 0,92 |
| 05 | Atendido | Com o MySQL, sessão iniciada depois do reajuste fixa R$ 1,05 e é apurada a ela |
| 06 | Atendido | Com o MySQL, mês fechado com R$ 83,78; a R$ 1,10 cadastrada depois, o fechamento consultado de novo segue com R$ 83,78 |

---

## HU-09 — Manter Moradores

| | |
|---|---|
| **Caso de uso** | UC09 — Manter Moradores |
| **Número da história** | HU-09 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **cadastrar os moradores e vinculá-los aos seus apartamentos**, de
modo que **o consumo seja atribuído à unidade correta no rateio**.

**Testes de aceitação**

*Pré-condição:* síndico autenticado.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Cadastro válido | Nome, e-mail e apartamento 42 | Morador ativo, com credenciais criadas |
| 02 | E-mail duplicado | E-mail já cadastrado | Recusado |
| 03 | Dois moradores no mesmo apartamento | Segundo morador no apartamento 42 | Aceito; o consumo dos dois soma no apartamento |
| 04 | Desativação revoga o acesso | Desativar morador do apto 17 | Acesso negado em HU-01; histórico mantido |
| 05 | Remoção com sessões no período aberto | Remover morador com sessões em setembro não fechado | Recusado, com oferta de desativar |
| 06 | Troca de apartamento de morador com sessões | Mudar para o 23 o morador do apto 17, que tem sessões | Recusado, com orientação a desativar e fazer um cadastro novo; as sessões continuam no 17 (RN-13) |

**Tem protótipo?** Não.

**Situação da implementação (23/11/2026)**

O UC09 foi implementado na API (rotas em `/usuarios`), com a tela `mantermoradores/moradores.html`: o síndico cadastra, altera, desativa, reativa e remove
moradores. O apartamento é criado quando informado pela primeira vez. Morador é quem tem apartamento; o preposto da
administradora é síndico sem apartamento. O morador nasce com senha provisória, que troca no primeiro acesso (RN-11), e o
condomínio não pode ficar sem síndico ativo (RN-12). Desativar vale na hora, mesmo para quem já tinha token, porque o usuário é
lido do banco a cada requisição. Os testes foram conferidos também com a API no ar e o MySQL.

O teste 06 foi acrescentado na versão 4.5 (issue #72): o consumo, o rateio e o histórico seguem o apartamento atual do
morador, e trocar o apartamento de quem já tem sessões levava as sessões passadas junto. Quem tem sessões ou tentativas de
vaga registradas mantém o apartamento; os outros dados continuam podendo ser alterados.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido: a senha não volta na resposta | `UsuarioServiceTest.cadastroValidoCriaMoradorAtivoComSenhaProvisoria`, `UsuarioControllerTest.cadastroValidoDevolve201SemExporASenha` |
| 02 | Atendido | `UsuarioServiceTest.emailDuplicadoERecusado` |
| 03 | Atendido: o consumo do UC06 e o rateio do UC11 somam pelo apartamento | `UsuarioServiceTest.doisMoradoresNoMesmoApartamentoCompartilhamOApartamento`; com o MySQL, os dois ficam no mesmo apartamento |
| 04 | Atendido: o cadastro e as sessões continuam | `UsuarioServiceTest.desativarMantemOCadastro`, `AutenticacaoControllerTest.tokenDeUsuarioDesativadoDevolve401`; com o MySQL, o token deixa de valer e o login é recusado |
| 05 | Atendido | `UsuarioServiceTest.moradorComSessoesNaoERemovido`; com o MySQL, a recusa oferece desativar |
| 06 | Atendido: a retirada do apartamento também é recusada | `UsuarioServiceTest.moradorComSessoesNaoTrocaDeApartamento`, `moradorComSessoesNaoFicaSemApartamento`, `moradorComTentativaDeVagaNaoTrocaDeApartamento`, `moradorComSessoesAlteraOsOutrosDadosNoMesmoApartamento`; com o MySQL e na tela, a recusa aparece e a sessão aberta segue no 17 |

---

## HU-10 — Encerrar Sessão Órfã

| | |
|---|---|
| **Caso de uso** | UC10 — Encerrar Sessão Órfã |
| **Número da história** | HU-10 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **encerrar administrativamente uma sessão cujo veículo já foi
retirado**, de modo que **a vaga seja liberada e o consumo do morador seja apurado**.

> **O sistema não distingue sessão órfã de sessão excedida**, porque não detecta a presença do
> veículo (RE-05 do Visão). A verificação física é ato humano, e é pré-condição desta história.

**Testes de aceitação**

*Pré-condição:* existe sessão em andamento além da previsão de conclusão, e o síndico **confirmou
fisicamente** que o veículo já não está na vaga.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Encerramento administrativo | Sessão de 14h00 a 21h00, 11,0 kW, 48,0 kWh a repor | 48,0 kWh e R$ 44,16; vaga liberada |
| 02 | Registro do responsável | Após o caso 01 | Sessão marcada como administrativa, com o síndico e o horário |
| 03 | Teto impede apuração desproporcional | Mesmos dados do caso 01 | 48,0 kWh — não os 77,0 kWh da energia bruta |
| 04 | Visibilidade ao morador | Morador consulta HU-06 | Linha sinalizada como encerramento administrativo |
| 05 | Morador não acessa a função | Morador tenta encerrar sessão de terceiro | Função indisponível ao perfil Morador |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC10 foi implementado na API, com a tela `encerrarsessaoorfa/sessoes.html`: o síndico vê as sessões abertas, das mais antigas para as mais novas, com o
apartamento, o morador e o estado de cada uma, em `GET /sessoes/abertas`, e encerra a órfã em
`POST /sessoes/{id}/encerrar-administrativamente`. A sessão fica marcada como administrativa e guarda o síndico; o horário é o
fim dela (RF-15). A pré-condição virou regra: a API recusa o encerramento administrativo antes da previsão de conclusão, quando
a recarga ainda pode estar acontecendo, e aí só o morador encerra (RN-07). O sistema não sabe se o veículo saiu da vaga (RE-05),
então a confirmação na garagem continua sendo do síndico. Os testes foram conferidos também com a API no ar e o MySQL.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `EncerramentoSessaoServiceTest.encerramentoAdministrativoApuraComOTeto`; com o MySQL, sessão recuada 7 h: 48,0 kWh e R$ 44,16 |
| 02 | Atendido | `EncerramentoSessaoServiceTest.encerramentoAdministrativoRegistraOSindicoEOHorario`, `SessaoRecargaControllerTest.sindicoEncerraAOrfaEFicaRegistrado`; no MySQL, o síndico e o fim gravados na sessão |
| 03 | Atendido | `EncerramentoSessaoServiceTest.encerramentoAdministrativoApuraComOTeto` |
| 04 | Atendido | `ConsumoServiceTest.sessaoEncerradaPeloSindicoVemMarcada`; com o MySQL, a linha aparece em `GET /consumos/meu` |
| 05 | Atendido: o morador também não vê a lista das sessões abertas | `SessaoRecargaControllerTest.moradorNaoEncerraSessaoDeTerceiroNemVeAsAbertas` |

---

## HU-11 — Fechar Mês e Gerar Rateio

| | |
|---|---|
| **Caso de uso** | UC11 — Fechar Mês e Gerar Rateio |
| **Número da história** | HU-11 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **consolidar o consumo do mês por apartamento**, de modo que **eu
possa repassar à administradora os valores a lançar em cada cota condominial**.

**Testes de aceitação**

*Pré-condição:* síndico autenticado; existem sessões encerradas no período.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Fechamento válido | Setembro, com 5 sessões encerradas | Total de 157,0 kWh e R$ 144,44 |
| 02 | Agrupamento por apartamento | Duas sessões do apto 17, de 48,0 e 33,0 kWh | Linha única com 81,0 kWh e R$ 74,52 |
| 03 | Sessão em aberto impede o fechamento | Uma sessão do período ainda aberta | Fechamento recusado; a sessão é listada como pendência |
| 04 | Período fechado não aceita alteração | Registrar sessão em setembro após o fechamento | Recusado |
| 05 | Exportação do resultado | Após o caso 01 | Resultado exportável para repasse à administradora |
| 06 | Total geral para conferência | Após o caso 01 | 157,0 kWh apresentado como total do condomínio |
| 07 | Dois fechamentos ao mesmo tempo | Dois pedidos de fechamento de setembro no mesmo instante | Um é aceito e o outro recusado ("Este mês já foi fechado."); fica um só fechamento |

**Tem protótipo?** Não.

**Situação da implementação (28/11/2026)**

O UC11 foi implementado na API (`POST /fechamentos` e `GET /fechamentos/{id}`), com a tela `fecharmes/fechamento.html`, que mostra o rateio por apartamento e exporta o CSV. O fechamento grava o `FechamentoMensal` e um `ItemRateio` por apartamento, e registra o síndico e o horário. Os casos foram conferidos nos testes de unidade e, com a API no ar e o MySQL, pelas requisições da coleção do Postman.

O teste 07 foi acrescentado na versão 4.6. O ciclo 1 do Roteiro de Teste (UC11, cenário 07) mostrou que dois pedidos simultâneos passavam juntos pela verificação e gravavam dois rateios do mesmo mês (issue #82). O banco passou a aceitar um só fechamento por mês e ano, e o segundo pedido recebe a recusa (PR #45 do código). No ciclo 2, o cenário ficou conforme o esperado.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `FechamentoMensalServiceTest.fecharSetembroGravaResponsavelHorarioETotalGeral` |
| 02 | Atendido | `FechamentoMensalServiceTest.rateioGravaUmItemPorApartamento` |
| 03 | Atendido: a recusa lista a vaga, o apartamento e o início de cada sessão aberta | `FechamentoMensalServiceTest.sessaoAbertaNoMesImpedeOFechamento` |
| 04 | Atendido: só fecha mês que já terminou, e a sessão sempre começa no horário atual | `FechamentoMensalServiceTest.mesQueAindaNaoTerminouERecusado` |
| 05 | Atendido: o resultado sai no `GET /fechamentos/{id}` e `fechamento.html` o mostra e exporta em CSV | `FechamentoMensalControllerTest.buscarFechamentoDevolveOsItens` |
| 06 | Atendido | `FechamentoMensalServiceTest.fecharSetembroGravaResponsavelHorarioETotalGeral` |
| 07 | Atendido: a recusa vem do banco, que aceita um só fechamento por mês | `FechamentoMensalServiceTest.fechamentoSimultaneoDoMesmoMesERecusadoPeloBanco`; Roteiro de Teste, UC11 cenário 07, ciclo 2 (10 rodadas com o banco) |

---

## HU-12 — Consultar Histórico de Utilização

| | |
|---|---|
| **Caso de uso** | UC12 — Consultar Histórico de Utilização |
| **Número da história** | HU-12 |
| **Estimativa** | *a definir no Planning Poker* |
| **Ator** | Síndico |

**Descrição da história**

Como **síndico**, eu quero **consultar como as vagas foram utilizadas e quantas vezes faltou
vaga**, de modo que **eu possa levar dados à assembleia ao propor a ampliação da estrutura**.

**Testes de aceitação**

*Pré-condição:* síndico autenticado; existem sessões no período.

| Nr. | Funcionalidade / Comportamento | Entradas | Resultado esperado |
|---|---|---|---|
| 01 | Ocupação por vaga | Setembro | Horas de ocupação de cada vaga, com o percentual do período |
| 02 | Faixa de maior demanda | Setembro | Faixa horária de pico identificada |
| 03 | Consumo por apartamento | Setembro | Apto 17 com 81,0 kWh; apto 42 com 76,0 kWh |
| 04 | Demanda reprimida | Setembro, com 7 recusas registradas em HU-03 | 7 tentativas recusadas por vaga ocupada |
| 05 | Recusas cruzadas com a faixa horária | Setembro | Recusas distribuídas por faixa de horário |
| 06 | Período sem utilização | Julho | Informa ausência de registros |

**Tem protótipo?** Não.

**Situação da implementação (17/11/2026)**

O UC12 foi implementado na API, com a tela `consultarhistorico/historico.html`: `GET /historico?de=&ate=`, só para o síndico, com filtros opcionais por vaga e
por apartamento. Devolve as horas de ocupação de cada vaga com o percentual do período, a faixa horária de pico, o consumo por
apartamento e as recusas por vaga e por faixa horária. O período vai até o momento atual, para o percentual não ser diluído por
dias que ainda não aconteceram. O consumo é o das sessões encerradas no período, como no fechamento do mês. As consultas ao
banco, que só tinham sido conferidas sem ele, foram conferidas com a API no ar e o MySQL, já com sessões encerradas.

`mvn test` em `carregaja-api`: 287 testes, sem falha (v-4.0.0, 28/11/2026).

| Nr. | Situação | Evidência |
|---|---|---|
| 01 | Atendido | `HistoricoServiceTest.ocupacaoPorVagaDaAsHorasEOPercentualDoPeriodo`; com o MySQL, 6,5 h na G-02 e 7,0 h na G-01 |
| 02 | Atendido | `HistoricoServiceTest.faixaDePicoEAHoraComMaisOcupacao` |
| 03 | Atendido | `HistoricoServiceTest.consumoPorApartamentoSomaAEnergiaApurada`; com o MySQL, 41,2 kWh no 17 e 48,0 kWh no 42 |
| 04 | Atendido | `HistoricoServiceTest.demandaReprimidaContaAsRecusasPorVaga`; com o MySQL, as duas recusas na G-02 |
| 05 | Atendido | `HistoricoServiceTest.recusasSaoDistribuidasPorFaixaHoraria` |
| 06 | Atendido | `HistoricoServiceTest.periodoSemUtilizacaoInformaAusenciaDeRegistros`, `HistoricoControllerTest.periodoSemRegistrosDevolve200ComAMensagem` |

---

## Rastreabilidade

| História | Caso de uso | Necessidade no Visão v4.1 | Requisitos no Documento de Requisitos |
|---|---|---|---|
| HU-01 Autenticar Usuário | UC01 | RE-08 (uso identificado) | RF-01 |
| HU-02 Consultar Painel de Vagas | UC02 | §2.2, §2.3 | RF-02, RF-03, RF-08 |
| HU-03 Manter Sessão de Recarga | UC03 | §2.1, §2.2, §2.3 | RF-04 a RF-08 |
| HU-04 Apurar Energia da Sessão | UC04 | §2.1 | RF-09 |
| HU-05 Manter Veículo | UC05 | §2.2 | RF-10 |
| HU-06 Consultar Consumo do Mês | UC06 | §2.1 | RF-11 |
| HU-07 Manter Vagas com Carregador | UC07 | §2.2 | RF-12 |
| HU-08 Definir Tarifa de Energia | UC08 | §2.1 | RF-13 |
| HU-09 Manter Moradores | UC09 | §2.1, RE-08 | RF-14 |
| HU-10 Encerrar Sessão Órfã | UC10 | §2.3 | RF-15 |
| HU-11 Fechar Mês e Gerar Rateio | UC11 | §2.1 | RF-16 |
| HU-12 Consultar Histórico de Utilização | UC12 | §2.4 | RF-17 |
