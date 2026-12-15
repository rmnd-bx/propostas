# propostas
## Propostas expiradas

Quando uma proposta é substituída por uma nova versão:

1. Apague os arquivos da pasta antiga (ex.: `cliente/proposta1/`). A versão fica guardada no histórico do Git e no artefato da proposta no Claude.
2. Copie `modelos/proposta-expirada.html` para `cliente/proposta1/index.html`.
3. Troque `{{CLIENTE}}` pelo nome do cliente e `{{LINK}}` pelo caminho da proposta vigente (ex.: `/cliente/proposta2/`).
4. Aponte o atalho `cliente/index.html` para a proposta vigente.
