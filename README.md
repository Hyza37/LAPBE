# LAPBE — Liga Acadêmica de Psicologia Baseada em Evidências

Site público da LAPBE, com apresentação da liga, comissão, eventos e inscrições.

- Instagram: [@lapbe.unifeb](https://www.instagram.com/lapbe.unifeb/)
- Inscrições: direto no site, na aba **Inscrições** (o Google Forms ficou só como reserva)

## Como abrir

Abra o arquivo `index.html` no navegador. É uma página única, sem etapa de build.

## Identidade visual

- Azul escuro: `#1F4E79`
- Fundo claro: `#F5F7FA`
- Dourado: `#C9A227`
- Azul claro: `#A9C5D3`

## Área do aluno, comissão e banco de dados

Inscrição por aula direto no site, área do aluno com login por RA e senha
criada pelo aluno e área da comissão com login próprio. O banco de dados é
o **Supabase** (Postgres + Auth + Edge Function `lapbe-api`); a planilha
Google foi aposentada como banco.

No topo do script do `index.html` ficam duas constantes para preencher
após criar o projeto Supabase: `SUPABASE_URL` (Project URL) e
`SUPABASE_PUBLISHABLE_KEY` (publishable key, que pode ficar no site).
Nunca coloque no site nem neste repositório a secret/service_role key do
Supabase ou o token do Mercado Pago: eles vivem só nos Secrets da Edge
Function.

O pagamento Pix automático via Mercado Pago está preparado atrás de
configuração: sem o `MP_ACCESS_TOKEN` nos Secrets, vale o Pix manual e a
comissão marca pagamento verificado/inscrição confirmada na área da
comissão.
