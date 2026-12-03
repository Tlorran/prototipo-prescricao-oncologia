# Protótipo — Fluxo de prescrição em oncologia

Página estática de arquivo único (`index.html`). Não há build, dependências nem backend.

## Aviso
- Protótipo com **dados fictícios**. Não usar com dados reais de pacientes.
- O perfil "Chefia médica" é uma simulação de tela. Não há login nem controle de acesso real.
- Os protocolos de exemplo não são referências clínicas.

## Publicar na Vercel

### Opção A: pelo painel (sem CLI)
1. Acesse https://vercel.com/drop e arraste o arquivo `index.html`.
2. Confirme no painel se a proteção por senha está disponível no seu plano antes de compartilhar o endereço.

### Opção B: conectando este repositório ao GitHub
1. Envie esta pasta para um repositório no GitHub.
2. Na Vercel, crie um projeto importando esse repositório. Não é necessário configurar build: é um site estático.
3. Cada alteração enviada à branch principal gera uma nova publicação.

### Opção C: pela CLI
```sh
npm install --global vercel@latest
vercel login
vercel deploy
```

## Atualizar
Edite `index.html`, faça commit e publique novamente (automático na opção B, manual nas demais).
