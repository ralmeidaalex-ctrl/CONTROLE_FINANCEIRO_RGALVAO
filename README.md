# Controle Financeiro — R Galvão

App de controle financeiro doméstico em um único arquivo (`index.html`): despesas, rendas, parcelas, histórico, backups, relatórios em PDF e Excel.

## Como usar
- Abra o `index.html` no navegador (funciona offline, dados salvos no `localStorage`).
- Para publicar no GitHub Pages: envie esta pasta ao repositório, vá em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.

## Observações
- A versão publicada no Claude usa banco de dados compartilhado e login da conta Claude; fora dele, o app usa o armazenamento local do navegador.
- PDF e Excel dependem de bibliotecas carregadas por CDN (jsPDF, ExcelJS); é preciso internet para gerá-los.
- `logo.png`: logo circular da R Galvão (ícone do app).
