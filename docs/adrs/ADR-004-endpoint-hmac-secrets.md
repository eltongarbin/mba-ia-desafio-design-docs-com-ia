# ADR-004: HMAC-SHA256 com secret por endpoint

- **Status:** Aceita na reunião; mecânica do wire format pendente
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

O OMS envia notificações a endpoints controlados por clientes. O destinatário precisa poder verificar que o corpo foi assinado pelo emissor e que a configuração de uma integração não compartilha credenciais com outra.

## Decisão

Assinar as entregas com HMAC-SHA256 usando um secret próprio por endpoint. Durante a rotação, aceitar o secret antigo por 24 horas. A plataforma gera o secret no cadastro e o devolve na resposta de criação; o contrato HTTP proposto está em [FDD](../FDD.md).

## Alternativas consideradas

As alternativas abaixo ajudam a explicitar trade-offs para revisão; não há evidência de que tenham sido discutidas ou rejeitadas pela equipe na reunião, portanto não são atribuídas como decisões dela:

1. **Um secret compartilhado por todos os endpoints.** Simplificaria a gestão de chaves, mas ampliaria o impacto de um vazamento; a decisão efetivamente registrada foi usar um secret por endpoint.
2. **Autenticação por token bearer sem assinatura do corpo.** Teria um contrato mais simples, mas não ofereceria a mesma verificação de integridade; a decisão registrada foi HMAC-SHA256.
3. **Invalidar o secret antigo imediatamente na rotação.** Simplificaria a janela de chaves, mas poderia interromper clientes que ainda não atualizaram; a decisão registrada mantém o antigo válido por 24 horas.

## Consequências

### Positivas

- Cada integração tem uma credencial independente.
- O destinatário pode validar a assinatura do conteúdo recebido.
- A janela de 24 horas permite uma transição sem corte imediato.

### Negativas

- Gestão e armazenamento seguro de múltiplos secrets são responsabilidades operacionais adicionais.
- O contrato não define ainda codificação, cabeçalho, bytes assinados, nem janela de tolerância temporal.
- Rotação sobreposta exige uma estratégia do consumidor para conhecer e trocar as chaves.

## Questões em aberto

Definir o nome e formato do cabeçalho de assinatura, a codificação do digest, exatamente quais bytes são assinados, como o secret é armazenado e como o cliente conclui a rotação durante a janela de 24 horas.

## Rastreabilidade

- Reunião: [T-02](../TRACKER.md#t-02), [T-06](../TRACKER.md#t-06), [T-28](../TRACKER.md#t-28), [T-29](../TRACKER.md#t-29), [T-37](../TRACKER.md#t-37)
- Erros de domínio com códigos customizáveis podem seguir o padrão `AppError` em `src/shared/errors/app-error.ts:1-16`.
