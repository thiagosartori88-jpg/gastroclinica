# Como publicar no Vercel (passo a passo)

## Opção A — Sem Git, pelo Vercel CLI (rápido)
1) Crie uma conta em https://vercel.com (Google/Email).
2) Instale o Vercel CLI:
   - macOS: `brew install vercel` (ou `npm i -g vercel`)
   - Windows: `npm i -g vercel` (precisa do Node.js)
3) Extraia este zip para uma pasta local (ex.: `site-gastro`).
4) No Terminal/PowerShell, entre na pasta:
   ```bash
   cd site-gastro-based
   ```
5) Faça o primeiro deploy (vai pedir login e confirmar o projeto):
   ```bash
   vercel
   ```
   - Responda **Yes** quando perguntar se é um projeto estático.
   - Quando perguntar a pasta a publicar, deixe `.` (ponto).
6) Para publicar como produção (URL final estável):
   ```bash
   vercel --prod
   ```
Pronto! O CLI vai mostrar a URL pública.

## Opção B — Via GitHub (recomendado para manter versões)
1) Crie um repositório no GitHub (público ou privado).
2) Faça upload de todos os arquivos desta pasta.
3) Vá em https://vercel.com/import e conecte o repositório.
4) Selecione o repo, framework “Other” (ou “Static Site”) e confirme o deploy.
5) A cada mudança que você subir no GitHub, a Vercel atualiza sozinho.

## Dicas
- **Domínio**: em *Settings → Domains* adicione seu domínio (ex.: `gastroclinicadecuiaba.com.br`).
- **Preview vs Prod**: `vercel` cria uma URL de preview. `vercel --prod` publica na URL principal.
- **Mapa**: já está inserido via iframe; ajuste endereço se necessário no `index.html`.
- **WhatsApp/Instagram**: prontos no rodapé; se mudar número ou @handle, edite o HTML.
