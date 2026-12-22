<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L24     389B  Contrato de licença de uso — Revit-CLI -->
<!--   L32     494B  1. Objeto -->
<!--   L40     639B  2. Propriedade -->
<!--   L49     604B  3. Restrições -->
<!--   L61     801B  4. Terceiros -->
<!--   L71     1.6K  5. Responsabilidade técnica -->
<!--   L92     612B  6. Garantia e limitação de responsabilidade -->
<!--   L100     13B  7. Dados -->
<!--   L102    434B  7.1 Licença definitiva: uma ativação, depois nenhuma conexão -->
<!--   L109    1.2K  7.2 Ativação: uma única requisição -->
<!--   L124    1.7K  7.3 Dados do cadastro de avaliação -->
<!--   L148    943B  7.4 Dados da compra -->
<!--   L159    488B  7.5 Operadores e tratamento fora do Brasil -->
<!--   L166    338B  7.6 O que nunca sai da máquina do Licenciado -->
<!--   L172    436B  7.7 Direitos do titular -->
<!--   L179    702B  7.8 Relatório de atrito (opcional) -->
<!--   L188    495B  8. Suporte e atualizações -->
<!--   L195    196B  9. Rescisão -->
<!--   L200    108B  10. Foro -->
<!-- ======================= END NAV INDEX ======================= -->

# Contrato de licença de uso — Revit-CLI

**Versão 2026-12.4.** Esta é a versão deste contrato que o Licenciado aceita no momento da compra.

**Licenciante:** START Automação Industrial Ltda, CNPJ 67.756.261/0001-07, Rua Francisco Hilário Rebelo, 52,
Ponte Grande, Lages/SC, CEP 88523-474.
**Licenciado:** a pessoa ou empresa indicada no campo `customer` do arquivo `revit.lic`.

## 1. Objeto

O Licenciante concede ao Licenciado uma licença de uso do software Revit-CLI (o "Software"): não exclusiva,
intransferível e sem direito de sublicenciar. A licença vale somente para as máquinas identificadas no arquivo
`revit.lic` (ou vinculadas a ele conforme este contrato) e até a data de validade indicada nele, quando houver.
A licença definitiva (R$ 850 por máquina) não expira; a licença de avaliação gratuita vale por 14 dias corridos a
partir da ativação.

## 2. Propriedade

O Software é integralmente proprietário. Todos os direitos sobre o Software — incluindo executáveis e
bibliotecas compiladas (`rvt.exe`, `Rvt.Core.dll`, `Rvt.Plugin.dll`), scripts, documentação comercial, base de
conhecimento técnica (`docs/kb/`) e modelos de especificação — pertencem exclusivamente ao Licenciante e são
protegidos pela Lei 9.609/1998 (Lei do Software) e pela Lei 9.610/1998 (direitos autorais). Este contrato
licencia apenas o uso nos termos aqui previstos e não transfere nenhuma propriedade intelectual, nem concede
qualquer licença de software livre sobre qualquer parte do pacote.

## 3. Restrições

É proibido ao Licenciado:

- copiar, distribuir, publicar, revender, alugar, ceder ou emprestar o Software ou o arquivo `revit.lic`;
- descompilar, desmontar ou fazer engenharia reversa do Software, exceto na medida em que a lei aplicável
  permitir expressamente;
- alterar, contornar, remover ou desativar a verificação de licença, o mecanismo de ativação ou a guarda de
  sandbox (`SandboxGuard`);
- instalar ou usar a mesma licença de máquina única simultaneamente em mais de uma máquina;
- usar o Software para treinar modelos públicos ou criar produto concorrente.

## 4. Terceiros

O Software é um produto independente e não tem afiliação, autorização ou endosso da Autodesk, Inc. O Software
não inclui nem redistribui nenhum binário, biblioteca (`RevitAPI.dll`, `RevitAPIUI.dll`, `AdWindows.dll`),
componente ou serviço em nuvem da Autodesk: o Ring 0 lê cabeçalhos de arquivos `.rvt`/`.rfa`/`.rte` e arquivos
`.ifc` de forma independente, sem abrir o Revit; os modos Ring 1B (`--file`/`--headless`) e Ring 1C comunicam-se
por pipe local com o add-in `Rvt.Plugin.dll` carregado na instalação local de Autodesk Revit 2027 já licenciada
pelo próprio Licenciado. O Licenciado é responsável por manter suas próprias licenças de Autodesk Revit 2027 e do
agente de IA que escolher utilizar, bem como por cumprir os termos dos respectivos fornecedores.

## 5. Responsabilidade técnica

O Software lê, audita, cria, modifica, exporta e compila modelos BIM, famílias, parâmetros, pranchas, tabelas de
quantitativos e arquivos `.rvt`/`.rfa`/`.rte`/`.ifc`/`.pdf`/`.dwg` que podem ser usados em projetos de
arquitetura, estrutura, instalações MEP, compatibilização, quantificação e execução de obras com impacto direto em
segurança construtiva, conformidade normativa e custos. O Licenciado é o único responsável por:

- revisar e validar integralmente toda geometria, níveis, famílias, parâmetros, vínculos (*links*), *worksets*,
  pranchas, quantitativos e arquivos exportados antes de qualquer emissão para obra, orçamento ou aprovação;
- manter cópias de segurança atualizadas e controle de versão de todos os seus modelos originais e modelos
  centrais (*workshared*);
- utilizar o Software preferencialmente em cópias de teste dentro de `workspace/` e **nunca** executar `--apply`
  ou `--confirm` diretamente sobre modelos de produção ou modelos centrais sem cópia de segurança prévia.

Todo verbo de escrita do Software opera por padrão em modo simulação (*dry-run* via `Transaction` revertida),
sem gravar alterações; a gravação exige a opção explícita `--apply`. Operações de gravação fora de `workspace/`
exigem `--confirm` pela guarda `SandboxGuard`, e operações em modelos compartilhados (`SynchronizeWithCentral` e
`RelinquishOwnership`) são bloqueadas sem `--confirm` explícito. Todos os elementos são endereçados por
`UniqueId`. Ao passar `--apply` ou `--confirm`, o Licenciado assume integralmente a alteração executada e os
deveres desta seção.

## 6. Garantia e limitação de responsabilidade

O Software é fornecido no estado em que se encontra, sem garantia de adequação a uma finalidade específica, nem
garantia de ausência de falhas de modelagem ou de compatibilidade com futuras alterações unilaterais da API do
Autodesk Revit. Nos limites da lei, a responsabilidade total do Licenciante fica limitada ao valor efetivamente
pago pela licença. O Licenciante não responde por lucros cessantes, erros de projeto ou execução em obra, perda
de dados em modelos compartilhados, parada de equipe ou produção, nem por quaisquer danos indiretos.

## 7. Dados

### 7.1 Licença definitiva: uma ativação, depois nenhuma conexão

A licença definitiva é ativada **uma única vez** pela internet, conforme a seção 7.2, e depois não envia dado
algum ao Licenciante. A validação passa a ser feita na máquina do Licenciado, por conferência de assinaturas
digitais, sem requisição de rede. Licença `revit.lic` emitida para um `machineId` informado pelo Licenciado
dispensa a ativação.

### 7.2 Ativação: uma única requisição

A licença de avaliação e a licença definitiva não emitida para um `machineId` precisam de **uma ativação pela
internet**, feita na instalação ou na primeira execução. A requisição envia seis campos: a versão do protocolo (`v`),
o identificador da máquina (`machineId`, valor derivado por hash, que não identifica pessoa), um hash do
identificador da placa-mãe (`board`), o número de série da licença (`serial`), o tipo da licença (`kind`: avaliação
ou definitiva) e um número aleatório de uso único (`nonce`). A ativação de licença definitiva envia também o
conteúdo assinado do arquivo `revit.lic` (`lic`), que o servidor verifica antes de vincular a máquina; nenhum outro
campo é enviado. Não são enviados nomes de arquivos ou modelos BIM, caminhos, nome de usuário, nome da máquina nem
qualquer dado de projeto. Ativado, o
Software funciona sem internet. Nova requisição só ocorre se o registro local da ativação
(`%LOCALAPPDATA%\revit-cli\activation.json`) for perdido ou, na avaliação, se o registro de relógio
(`%LOCALAPPDATA%\revit-cli\lastseen` / `HKEY_CURRENT_USER\Software\revit-cli`) for perdido. Sem a ativação o
Software não funciona.

### 7.3 Dados do cadastro de avaliação

Para receber uma licença de avaliação gratuita de 14 dias, o interessado informa um endereço de e-mail
corporativo. O Licenciante registra, desse cadastro:

| dado | para quê |
|---|---|
| endereço de e-mail e o domínio dele | identificar o cadastro e recusar endereços descartáveis |
| `machineId` | impedir que a mesma máquina abra um segundo período gratuito |
| número de série da licença de avaliação | ligar o cadastro à licença entregue |
| data e hora do cadastro e da ativação | delimitar o período gratuito de 14 dias |
| endereço IP de origem | conter abuso automatizado do cadastro |
| idioma da página do cadastro | enviar as mensagens de acompanhamento no idioma usado no pedido |
| resposta e comentário sobre o teste (quando enviados) | dar suporte e melhorar o Software |

A finalidade é impedir o uso repetido do período gratuito, conter abuso e acompanhar a avaliação (base legal: legítimo
interesse, art. 7º, IX, da Lei 13.709/2018 — LGPD). Para acompanhar a avaliação, o Licenciante pode enviar ao e-mail
cadastrado até duas mensagens por avaliação: uma de ajuda com a instalação e uma perto do fim do teste, com pedido de
opinião e o endereço de compra. Toda mensagem traz um link para não receber mais, e as respostas são usadas apenas para
dar suporte e melhorar o Software. Esta regra vale para os cadastros feitos a partir desta versão. Fora isso, esses
dados não são usados para publicidade nem compartilhados com terceiros fora dos operadores da seção 7.5. **O endereço
IP é apagado automaticamente após 90 dias**, por rotina diária do próprio sistema. Os demais dados são mantidos enquanto
durar a finalidade acima.

### 7.4 Dados da compra

Na compra de uma licença, o Licenciante registra o identificador do pedido, o endereço de e-mail do comprador, o
valor e a moeda, o identificador do pagamento devolvido pelo provedor, a versão desta EULA aceita no momento da
compra, a data e o endereço IP dessa aceitação, e a situação do pedido. Nenhum identificador de máquina é pedido
nem registrado na compra online: a licença definitiva se vincula sozinha à primeira máquina em que for executada.
O e-mail serve para entregar a licença e dar suporte; o registro da aceitação comprova qual versão desta EULA foi
aceita (base legal: execução do contrato, art. 7º, V, e cumprimento de obrigação legal, art. 7º, II, da LGPD).
Esses dados são mantidos pelos prazos legais aplicáveis. O Licenciante não recebe nem armazena dados de cartão: o
pagamento é processado pelo provedor contratado, que atua como operador dos dados da transação.

### 7.5 Operadores e tratamento fora do Brasil

O Licenciante utiliza três fornecedores, cada um restrito à função indicada: hospedagem do site e dos registros
de licenciamento, envio dos e-mails de cadastro e entrega da licença, e processamento de pagamentos. Esses
fornecedores podem tratar os dados administrativos acima fora do território nacional, nos termos do art. 33 da
Lei 13.709/2018. Nenhum dado de engenharia ou modelo BIM do Licenciado é enviado a qualquer um deles.

### 7.6 O que nunca sai da máquina do Licenciado

Modelos `.rvt`, famílias `.rfa`, templates `.rte`, arquivos `.ifc`, parâmetros, pranchas, quantitativos, imagens
de visualização, nomes de projetos, caminhos de arquivo, nome de usuário e nome da máquina nunca são transmitidos
em nenhuma das situações descritas nesta seção.

### 7.7 Direitos do titular

O titular pode pedir confirmação do tratamento, acesso, correção e exclusão dos dados pelo endereço
`carlos@startautomation.com.br`. Na exclusão de um cadastro de avaliação, o `machineId`, o número de série e a
data são mantidos de forma desvinculada do e-mail, por serem necessários para impedir a reabertura do período
gratuito; essa retenção residual não permite identificar o titular.

### 7.8 Relatório de atrito (opcional)

O comando `revit feedback --apply` envia ao Licenciante um único arquivo Markdown escrito pelo próprio Licenciado,
junto com o arquivo `revit.lic` que comprova a licença. O envio é sempre voluntário: sem `--apply` o comando
apenas mostra o texto exato que sairia da máquina, já com caminhos de usuário, e-mails e chaves removidos. O
conteúdo é de responsabilidade de quem envia; não inclua dados de clientes nem de projetos confidenciais. O
Licenciante guarda o relatório para corrigir e melhorar o Software e o exclui a pedido, pela seção 7.7. Esta seção
é a única exceção à seção 7.6, e só ocorre por ação explícita do Licenciado.

## 8. Suporte e atualizações

Durante a validade da licença, o Licenciado recebe sem custo adicional as atualizações corretivas e evolutivas
publicadas pelo Licenciante para o Software, entregues como novo pacote ou via `revit update --apply` (`pwsh scripts/revit-update.ps1`). O
arquivo `revit.lic` continua válido na mesma máquina. Suporte técnico dedicado, prazos de resposta e eventuais
serviços adicionais seguem a proposta comercial ou o plano de suporte contratado em separado.

## 9. Rescisão

Qualquer violação deste contrato encerra a licença automaticamente. Nesse caso, o Licenciado deve cessar o uso e
apagar todas as cópias do Software e do arquivo `revit.lic`.

## 10. Foro

Fica eleito o foro da comarca de Lages/SC para resolver qualquer questão sobre este contrato.
