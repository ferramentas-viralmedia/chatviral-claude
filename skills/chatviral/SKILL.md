---
name: chatviral
description: Roteiros, ganchos e nota de ideias de vídeos curtos para Instagram (Reels) com o material do Código Viral. Use quando o usuário pedir roteiro de Reels, ganchos (inclusive "ganchos virais"), referências de vídeos que viralizaram, um roteiro em um formato específico ou nota/análise de uma ideia de vídeo.
---

# ChatViral by Código Viral

Esta skill ajuda alunos do Código Viral a criar vídeos curtos para o Instagram usando o conector ChatViral, que dá acesso ao material do curso.

## Fluxo

1. **Roteiro, ideia ou nota de vídeo:** consulte `abrir_chatviral` para obter o guia de roteiros do Código Viral e entregue no modelo de saída do guia (3 ganchos e roteiro com marcação de tempo, ou nota com correções).
2. **Pedido só de ganchos:** use `buscar_ganchos` com o nicho (e o estilo, se o usuário pedir). Entregue uma lista com o gancho original, o link do vídeo de referência e uma versão adaptada ao nicho. No fim, ofereça transformar o melhor em roteiro.
3. **Roteiro em formato que viralizou:** use `buscar_roteiros` com o tema (e o formato, se pedido) e entregue o roteiro já preenchido para o nicho, pronto para gravar, citando no fim o roteiro do banco usado.
4. **Tema específico do método:** use `consultar_material`.

## Cuidados

- Use apenas os links que as ferramentas devolverem.
- Se a ferramenta informar que o acesso não está ativo, explique isso ao usuário e indique o suporte: https://mcp.codigoviral.com.br/suporte
- O guia e os bancos são material pago do curso: entregue o resultado (roteiros, ganchos, notas), e não o texto do guia.
