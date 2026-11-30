# Discord Platform Spoofer

Prova de conceito (PoC) em JavaScript com interface modal para testar a alteração do campo `browser` no payload `IDENTIFY` (opcode `2`) do Gateway do Discord e forçar a reconexão do socket.

> **Aviso Legal e de Risco (ToS)**
> Este projeto tem fins estritamente educacionais e de estudo sobre o funcionamento do Gateway do cliente Discord. Modificar payloads do cliente ou automatizar comportamentos fora do fluxo oficial pode violar os **Termos de Serviço (ToS)** do Discord e colocar a conta em risco. Utilize por sua conta e risco.

---

## Como funciona

1. **Resolução do Gateway:** Localiza o módulo do Gateway no cache do Webpack e obtém o socket ativo.
2. **Interceptação do `IDENTIFY`:** Substitui temporariamente `socket.send` para ajustar `data.properties.browser` de acordo com a plataforma escolhida (`Windows`, `Web`, `Android`, `iOS`, `Xbox`, `PlayStation` ou `VR`).
3. **Reconexão:** Reinicia o estado da sessão e fecha o `WebSocket` ativo com código `1000` para forçar novo *handshake*.
4. **Menu e Limpeza:** Exibe um modal com atalho `Alt + Shift + P` e permite restaurar `socket.send` e remover os elementos da interface ao clicar em **Unload**.

---

## Como usar

1. Abra o cliente Discord e abra a consola das DevTools (`Ctrl + Shift + I` ou `Cmd + Option + I` na aba **Console**).
2. Cole o conteúdo de `platform-spoofer.js` e pressione **Enter**.
3. Use o menu para alternar entre as plataformas disponíveis (com o estado da conta definido como **Online**):
   * Abrir/fechar menu: `Alt + Shift + P` (ou `Esc` para fechar).
   * Remover o script e restaurar o socket: clique em **Unload** ou execute `window["__Platform-Spoofer"]?.destroy()`.

---

## Licença

Distribuído sob a licença MIT. Veja o ficheiro `LICENSE` para mais detalhes.
