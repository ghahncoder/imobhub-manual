---
name: imobhub-manual
description: "Manual oficial do imobHUB: como fazer cada tarefa nas telas (leads, funil, propostas, unidades, comissões, portais, NFS-e, acessos). Use quando a pergunta for 'como faço X no imobHUB'."
---

# Manual do imobHUB

Este é o manual oficial do imobHUB (CRM da imobiliária), convertido dos guias oficiais. Serve para responder **como se faz** dentro do sistema: onde fica o menu, qual botão usar, qual é a regra de negócio.

## Regra de ouro: manual × dados

- **Dado** (quantos leads, qual VGV, quem não assinou) → vem do **MCP imobhub**. Nunca do manual.
- **Procedimento** ("como faço para reservar uma unidade", "onde mudo a fase do funil", "quem pode aprovar proposta") → vem **daqui**.
- Se a pergunta misturar os dois, responda o procedimento e consulte o dado pelo MCP.

## Como usar

1. Identifique o tema na lista abaixo e **leia o arquivo** `references/<tema>.md` antes de responder. Não responda de memória sobre telas do sistema.
2. Responda com o **caminho de menu exato** (ex.: `Vendas › Reserva de Unidades › Lançamentos`) e os passos numerados.
3. Cite a permissão necessária quando o guia mencionar ("só quem pode criar proposta vê o botão Nova proposta").
4. Se o manual não cobrir a pergunta, diga que o guia oficial não trata daquele ponto e ofereça o que o MCP consegue mostrar — nunca invente caminho de tela.

## Índice de temas

### Leads, funil e distribuição

- **Negócios: criar e movimentar leads** — abrir negócio, mudar fase, responsável → `references/neg-cios-criar-e-movimentar-leads-guia-imobhub.md`
- **Fases do funil e motivos de perda** — configurar etapas e motivos → `references/fases-do-funil-e-motivos-de-perda-guia-imobhub.md`
- **Fila de distribuição** — distribuir leads entre corretores → `references/fila-de-distribui-o-guia-imobhub.md`
- **Fila de redistribuição** — redistribuir leads parados → `references/fila-de-redistribui-o-guia-imobhub.md`
- **Tarefas** — agenda e atividades → `references/tarefas-guia-imobhub.md`
- **Dashboard** — painéis e indicadores → `references/dashboard-guia-imobhub.md`

### Propostas e vendas

- **Reserva de unidades → proposta** — reservar e gerar proposta → `references/reserva-de-unidades-proposta-guia-imobhub.md`
- **Gerir uma proposta** — editar, aprovar, cancelar proposta → `references/gerir-uma-proposta-guia-imobhub.md`
- **Artigo: criar proposta** — passo a passo → `references/artigo-criar-proposta.md`
- **Artigo: gerenciar proposta** — passo a passo → `references/artigo-gerenciar-proposta.md`
- **Artigo: detalhes da proposta** — campos e abas → `references/artigo-detalhes-da-proposta.md`
- **Artigo: status e ações da proposta** — o que cada status permite → `references/artigo-status-e-acoes-da-proposta.md`
- **Artigo: simulador de propostas** — simular financiamento/parcelas → `references/artigo-simulador-de-propostas.md`
- **Artigo: boletos da pagadoria** — gerar e acompanhar boletos → `references/artigo-boletos-da-pagadoria.md`
- **Proponentes** — dados dos compradores na proposta → `references/proponentes-guia-imobhub.md`
- **Artigo: cadastrar proponente** — passo a passo → `references/artigo-cadastrar-proponente.md`

### Imóveis e portais

- **Cadastro de unidades** — criar unidade de lançamento/revenda → `references/cadastro-de-unidades-guia-imobhub.md`
- **Empreendimentos e plantas** — cadastro de empreendimento, plantas, tipologias → `references/empreendimentos-e-plantas-guia-imobhub.md`
- **Minha carteira** — imóveis do corretor → `references/minha-carteira-guia-imobhub.md`
- **Meus portais** — publicação em portais → `references/meus-portais-guia-imobhub.md`
- **Publicar no Canal Pro e Chaves na Mão** — exportar imóvel para portais → `references/publicar-no-canal-pro-e-chaves-na-m-o-guia-imobhub.md`

### Financeiro

- **Comissões** — regras, cálculo e pagamento de comissão → `references/comiss-es-guia-imobhub.md`
- **Nota fiscal (NFS-e)** — emissão pelo nfsender → `references/nota-fiscal-nfs-e-pelo-nfsender-guia-imobhub.md`
- **Certidões com IA** — emitir/analisar certidões → `references/certid-es-com-ia-guia-imobhub.md`

### Administração e ajustes

- **Acessos e permissões** — perfis, cargos, quem vê o quê → `references/acessos-guia-imobhub.md`
- **Equipes** — montar equipe, gerente e corretores → `references/equipes-guia-imobhub.md`
- **Configurações gerais** — parâmetros da imobiliária → `references/configura-es-gerais-guia-imobhub.md`
- **Perfil e notificações** — dados do usuário e alertas → `references/perfil-e-notifica-es-guia-imobhub.md`
- **Relatórios** — relatórios disponíveis e filtros → `references/relat-rios-guia-imobhub.md`

### IA no imobHUB

- **Conectar IA (MCP)** — como a IA se conecta ao CRM → `references/conectar-ia-mcp-guia-imobhub.md`
- **Agente de IA no WhatsApp** — guia rápido do atendimento por IA → `references/guia-r-pido-agente-de-ia-no-whatsapp-imobhub.md`
- **Guia geral (visão inicial)** — visão geral do sistema → `references/imobhub.md`

## Dicas de resposta

- Ricardo é **gerente de equipe**: priorize o que o perfil de gestor vê (equipe, redistribuição, relatórios, comissões) e diga quando algo é exclusivo de administrador.
- Prefira passos curtos e numerados; no fim, uma linha dizendo onde ele confere o resultado.
- Se o guia citar nomes de campo, use os nomes exatos — ele vai procurar na tela por eles.
