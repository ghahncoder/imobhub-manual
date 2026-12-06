# Nota fiscal (NFS-e) pelo nfsender — Guia imobHUB

> Fonte: `Nota fiscal (NFS-e) pelo nfsender — Guia imobHUB.pdf` (guia oficial imobHUB)

GUIA DO ADMINISTRADOR

Locação · Notas Fiscais

Nota fiscal
pelo nfsender.
Emita a NFS-e da taxa de administração, da
intermediação de locação e da comissão de
venda em nome do CNPJ da sua imobiliária
— sem sair do imobHUB.

Onde fica:

Locação › Notas Fiscais

e

Configurações › Nota fiscal (NFS-e)

1 vez

1 nota

Fila

cadastro no nfsender

por proprietário/mês

você confere e emite

NOTA FISCAL · NFSENDER

COMO FUNCIONA

Duas partes: o nfsender e o
imobHUB.
O nfsender é o emissor de NFS-e. A imobiliária tem a conta dela lá, com o CNPJ
e o certificado A1. O imobHUB usa a chave de API dessa conta para emitir as
notas a partir dos repasses e das comissões.

No nfsender — uma vez

Criar a conta, cadastrar a empresa (CNPJ),
enviar o certificado A1, assinar o plano
Emissor + API e criar a chave de API.

▸

A nota é da imobiliária

▸

O certificado A1 fica no nfsender

▸

Custo: a assinatura do nfsender

▸

Nada sai sozinho

No imobHUB — todo mês

Colar a chave e criar os serviços (uma vez);
depois conferir a fila de Locação › Notas

Fiscais e clicar Emitir.

Sai com o CNPJ e o certificado da imobiliária. A responsabilidade fiscal é dela, como em qualquer emissor.

Guardado cifrado lá. O imobHUB nunca recebe o arquivo nem a senha — só a chave de API, também
guardada cifrada.

Cobrada pelo nfsender, por CNPJ, e paga pela imobiliária. Para integrar com o imobHUB é preciso o plano
Emissor + API: R$ 59,90/mês por CNPJ (preço da página do nfsender e da tela de assinatura em 30/11/2026
— confira lá o valor vigente).

A fila monta as notas; uma pessoa confere e emite. Nota emitida só se desfaz cancelando.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO NFSENDER

Crie a conta.
Em nfsender.com.br, clique em Criar conta. A conta é de uma pessoa (o
responsável na imobiliária); a empresa entra no passo seguinte.
nfsender.com.br/cadastro

Preencha seus dados
Nome, seu CPF (não o da empresa), email e senha.

Confirme o e-mail
Chega um link de confirmação, válido
por 48 horas. Sem confirmar, não dá
para entrar.

Entre
Na primeira entrada o nfsender já
pede o cadastro da empresa.

i

Contador

Depois você pode convidar o contador para ver as
notas da empresa, sem dar a sua senha.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO NFSENDER

Cadastre a empresa e o
certificado A1.
Digite o CNPJ: razão social, município e regime vêm da Receita Federal. Confira,
informe a inscrição municipal se tiver e envie o certificado A1 com a senha.
nfsender.com.br — Cadastre sua
empresa

✓

Regime tributário

Confira com o contador. Divergir do cadastro
oficial faz a nota ser recusada. Optante ME/EPP
informa também o regime de apuração.

🔒 Certificado A1
Arquivo .pfx ou .p12 da empresa, com a senha.
Fica guardado cifrado no nfsender; é ele que
assina cada nota.

!

Validade

Quando o A1 vencer, nenhuma nota sai até trocar
— em Empresa › Certificado › Substituir.

nfsender.com.br/empresa?aba=certificado

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO NFSENDER

Assine o plano Emissor + API.
Em Empresa › Assinatura, clique em Assinar API e conclua o pagamento. A
assinatura é do CNPJ e paga pela imobiliária, direto ao nfsender.
nfsender.com.br/empresa?aba=assinatura

$

Por que o plano API

✓

Várias empresas?

Só ele libera a chave de API, que é o que o

Cada CNPJ tem a sua assinatura. Filial com

imobHUB usa para emitir. O plano Emissor

CNPJ próprio que emite nota precisa da dela.

serve para quem emite só pelo site do
nfsender.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO NFSENDER

Crie a chave de API.
Em Integrações › Chaves de API: rótulo imobHUB, destino PRODUÇÃO e os
três escopos marcados — Leitura, Emissão e Cadastro.
nfsender.com.br/chaves

Sem o escopo Cadastro, o botão “Criar os serviços” do imobHUB não funciona — os serviços teriam de ser cadastrados no
nfsender.

nfsender.com.br/chaves

A chave aparece uma vez só. Copie e cole no imobHUB (próximo passo). Neste guia o segredo está mascarado.

!

Trate a chave como senha

Não mande por e-mail nem WhatsApp. Perdeu ou vazou? Revogue no nfsender e crie outra.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO IMOBHUB

Cole a chave no imobHUB.
Em Configurações › Nota fiscal (NFS-e), cole a chave no card do CNPJ e
clique Conferir e salvar.
suaimobiliaria.imobhub.app/sistema/configuracoes-gerais?tab=nfse

suaimobiliaria.imobhub.app/sistema/configuracoes-gerais?tab=nfse

▸

O imobHUB confere a chave

▸

Fica guardada cifrada

Ela precisa ser da empresa com o mesmo CNPJ cadastrado na imobiliária. Chave de outra empresa é
recusada.

Depois de salva, a chave não volta para a tela — aparecem só os quatro últimos caracteres.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO IMOBHUB

Crie os serviços.
Clique em Criar os serviços no nfsender. Marque os tipos de nota que a
imobiliária emite e confira a atividade e a NBS de cada um.
Criar os serviços no nfsender
A

Taxa de administração ·
17.12

A nota mensal do proprietário
pela administração do imóvel.

I

Intermediação de locação ·
10.05

A taxa do primeiro repasse (ou
aluguel retido como
intermediação).

C

Comissão de venda · 10.05

A parte da imobiliária em cada
parcela de comissão paga pela
pagadoria.

!

Confira com o contador

A atividade vem do cadastro da
prefeitura para o seu CNPJ; a
NBS, do catálogo oficial. É o que

vai em toda nota. O catálogo não
tem NBS específica de
intermediação de locação — a
tela sugere a mais próxima.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

NO IMOBHUB

Alíquota do Simples e opções.
Ainda em Configurações › Nota fiscal, termine a configuração e clique Salvar.
suaimobiliaria.imobhub.app/sistema/configuracoes-gerais?tab=nfse

Alíquota efetiva do Simples (ME/EPP)

NF da comissão de venda (pagadoria)

Enviar o DANFSe por e-mail

O percentual total do DAS do mês, que muda com o faturamento dos últimos 12 meses. Peça ao contador.
Vale a partir do mês informado até a próxima linha. Sem ela, nenhuma nota sai.

Uma nota por parcela paga, no valor da parte da imobiliária; tomador é o comprador. Só pagamentos a partir
do dia em que for ligada. Pode emitir automaticamente quando o pagamento for identificado.

Quando a nota sai, o PDF vai ao tomador (proprietário ou comprador) que tiver e-mail cadastrado.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

TODO MÊS

Confira a fila e emita.
Em Locação › Notas Fiscais, escolha o mês. O imobHUB monta uma nota por
proprietário e por serviço com os repasses pagos naquele mês.
suaimobiliaria.imobhub.app/locacao/notas-fiscais

Nota com pendência (ex.: proprietário PJ sem endereço) fica bloqueada até corrigir o cadastro — o motivo aparece na linha.

Emitir N notas

Confira
Valor, contratos e tomador de
cada nota.

Guia do administrador — Nota fiscal pelo nfsender

Emita
Emitir na linha, ou Emitir N notas
para todas sem pendência.

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

DEPOIS DE EMITIR

PDF, e-mail e cancelamento.
Nota emitida mostra o número e os botões de PDF (DANFSe), XML, reenviar por
e-mail e cancelar na prefeitura.
suaimobiliaria.imobhub.app/locacao/notas-fiscais

Cancelar a nota

!

Cancelar não se desfaz

Escolha o motivo e descreva (vai para a
prefeitura). Os repasses da nota voltam para a
fila do mês, para emitir a correta.

?

“Sem resposta”

Se a internet cair no meio, a nota fica “Sem
resposta”. Use Consultar — nunca emita de
novo: ela pode ter saído.

suaimobiliaria.imobhub.app/proprietarios › Extrato › Notas fiscais emitidas

As notas emitidas também aparecem na ficha do proprietário, na aba Extrato.
Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise

NOTA FISCAL · NFSENDER

PA R A T I R A R D E L E T R A

Dicas e dúvidas comuns.
📅

Competência

É o mês em que o repasse foi pago (fuso de
Brasília) — o mesmo mês que a DIMOB usa para

➕

Repasse pago depois

Repasse do mês pago depois da nota sair gera
uma nota complementar na fila.

a comissão.

👥

Imóvel com 2 donos

Cada proprietário recebe a nota da parte dele,

🔐

Quem pode emitir

Permissão própria nfse (ver, emitir, cancelar,

pela partilha do repasse.

configurar). Libere em Acessos.

💳

🧾

Assinatura em atraso

O nfsender trava a emissão daquele CNPJ; ver,
baixar e cancelar continuam liberados.

Configurou uma vez, emite todo
mês.

Recusada

A prefeitura recusou: o motivo aparece na linha.
Corrija o cadastro e clique Emitir de novo.

📚 Central de Ajuda

Todos os guias do imobHUB na Central de Ajuda.

Guia do administrador — Nota fiscal pelo nfsender

imobHUB · by Terprise
