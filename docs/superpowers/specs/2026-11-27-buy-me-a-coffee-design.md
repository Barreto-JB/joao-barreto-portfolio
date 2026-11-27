# Integração Buy Me a Coffee

## Intenção

Dar aos visitantes uma forma clara de apoiar o trabalho de João sem quebrar a identidade técnica e sóbria do portefólio.

## Proposta aprovada para desenvolvimento

- Adicionar um CTA bilingue no grupo de ações do hero, logo no início.
- Repetir a ação no painel de contacto, no fim da página.
- Apontar ambos para `https://buymeacoffee.com/barretomendes`, abrindo numa nova aba com `noopener noreferrer`.
- Usar os componentes, tipografia e espaçamento já existentes, mas destacar ambos os CTAs com o amarelo oficial `#FFDD00`, texto escuro e o ícone de café. O amarelo fica restrito às ações de apoio.
- Preservar responsividade, foco visível, navegação por teclado e suporte a movimento reduzido.

## Abordagens consideradas

1. **Integração visual nativa.** Foi a primeira versão, mas o contraste relativo com as outras ações tornou o apoio difícil de localizar.
2. **Marca oficial amarela — escolhida após validação visual.** O preenchimento `#FFDD00` e texto escuro dão reconhecimento e destaque imediato; o uso fica limitado aos dois CTAs para preservar a paleta do portefólio.

## Fora do escopo

- Incorporar checkout, scripts externos ou chaves Stripe.
- Adicionar widget flutuante.
- Alterar o conteúdo ou a estrutura das restantes secções.

## Verificação

Build de produção, testes existentes e verificação visual responsiva das duas posições e dos textos PT/EN.
