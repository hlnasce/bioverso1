# Correção pontual — aviso de realidade aumentada BIOVERSO

## Arquivos
Substitua no repositório os arquivos `assets/ar-controller.js` e `tests/ar-integration.test.mjs` pelos arquivos correspondentes deste pacote.

## Comportamento corrigido
- Ao encontrar uma superfície real, a mensagem de busca é substituída por um aviso curto e desaparece após alguns segundos.
- Depois que a célula é posicionada, aparece “Célula posicionada.” por um breve momento e o aviso sai da tela.
- O estado estável do rastreamento não volta a exibir mensagens longas sobre o modelo.
- Avisos relevantes, como perda de rastreamento e erros, continuam visíveis.

## Validação
A suíte automatizada existente passou: interpretação e síntese de voz, lógica de gestos, compatibilidade/posicionamento AR e 11 verificações de integração. A sintaxe do controlador também foi verificada. Isso não substitui um novo teste de AR em aparelho físico; o Samsung FE21 é o aparelho recomendado para confirmar a correção.

## Atualização do site público
Este pacote não altera o repositório nem publica no GitHub. Depois de substituir os dois arquivos, envie o commit pelo GitHub para que a alteração apareça no site público.
