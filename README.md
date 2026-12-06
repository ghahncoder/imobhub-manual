# Manual do imobHUB (skill para OpenMausBot)

Skill de conhecimento com o manual oficial do imobHUB (CRM imobiliário), convertida
dos guias oficiais em PDF e dos artigos da central de ajuda.

- `SKILL.md` — índice por área + regra de ouro (dado vem do MCP, procedimento vem daqui)
- `references/` — 32 capítulos: leads e funil, propostas, imóveis e portais, financeiro,
  administração, IA no imobHUB

## Como usar no OpenMausBot

No bot, em **Habilidades → Habilidades aprendidas**, importe:

```
owner/imobhub-manual
```

ou a URL do repositório. A skill é lida sob demanda: o bot abre o capítulo certo
antes de responder "como faço X".
