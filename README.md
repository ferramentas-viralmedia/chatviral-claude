# ChatViral by Código Viral

![ChatViral](assets/icon.png)

O ChatViral leva o material do Código Viral para dentro do Claude. Ele ajuda alunos do Código Viral a criar roteiros de vídeos curtos para o Instagram (Reels) prontos para gravar, a encontrar ganchos reais de vídeos que viralizaram (cada um com o link do vídeo original) e a dar nota para ideias de vídeo.

É exclusivo para alunos do Código Viral com acesso ativo.

## O que vem neste plugin

- **Skill `chatviral`:** orienta o Claude sobre quando e como usar as ferramentas do conector ChatViral.
- **Conector ChatViral** (servidor MCP remoto em `https://mcp.codigoviral.com.br/mcp`), com quatro ferramentas, todas só de leitura:
  - `abrir_chatviral`: guia de roteiros do Código Viral (modelo de roteiro, 3 ganchos, estrutura, formatos e critérios de nota);
  - `consultar_material`: um tema específico do método;
  - `buscar_ganchos`: busca no banco de mais de 1.700 ganchos reais, por nicho e estilo, com o link do vídeo original;
  - `buscar_roteiros`: busca no banco de quase 200 roteiros que viralizaram, em 7 formatos.

## Como usar

1. Instale o plugin e conecte o ChatViral.
2. Na primeira vez, entre com o e-mail da sua compra do Código Viral e o código de 6 dígitos que chega por e-mail.
3. Peça, por exemplo: "Me mostre ganchos virais para confeitaria" ou "Crie um roteiro de Reels no formato Passo a Passo para nutricionista".

Guia completo: https://mcp.codigoviral.com.br/claude

## Dados e privacidade

O plugin não roda código no seu computador. Ele só se conecta ao servidor `mcp.codigoviral.com.br`, do Código Viral. O login é por OAuth: você confirma o e-mail da compra com um código de 6 dígitos. A cada uso, o servidor confere na base de alunos se o acesso está ativo e registra o uso (e-mail, ferramenta, data e o tema pedido). O Claude envia ao servidor apenas os parâmetros das ferramentas (por exemplo, o nicho ou o tema do vídeo), nunca o histórico da conversa. Nada é enviado a outros serviços.

- Política de privacidade: https://mcp.codigoviral.com.br/privacidade
- Termos de uso: https://mcp.codigoviral.com.br/termos
- Suporte: https://mcp.codigoviral.com.br/suporte · suporte@viralmedia.com.br

## Licença

Os arquivos deste repositório estão sob a licença MIT. O conteúdo entregue pelo servidor (guia, bancos de ganchos e roteiros) é propriedade da Viral Media Digital LTDA e é licenciado apenas para alunos com acesso ativo.
